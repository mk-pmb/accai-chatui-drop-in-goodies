
(Copyright status: This file was written by an AI guided by mk-pmb,
with minor edits by mk-pmb himself.)

# Mass-exporting workspace files as a single bash script

**When to use this:** the UI only offers single-file download, but you need to
export a whole folder (or many files) from the workspace onto the user's Ubuntu
box. The goal is to do it **without pulling any file content through the LLM**
(no token waste) and to hand the user **one** piece they can copy.

> **⚠️ TEXT FILES ONLY.** The sandbox's `tools.read` returns text, so this
> method cannot export binary files (images, PDFs, archives, …). The reference
> implementation below includes a **cheap binary heuristic** that detects
> binaries from the first KB and **aborts** the export instead of silently
> corrupting them. For binary files you need a different path.

## How to use

1.  **Sanity-check the sandbox first, with the tiniest possible probe.**
    Before emitting anything else, run a **standalone one-liner** in the JS
    sandbox (`codemode`): `return 1+1;`. If the sandbox throws, hangs,
    or returns anything but `2`, **give up immediately**: stop and reply
    "The JS sandbox failed. I you want to invest LLM effort on me trying to
    help diagnose and fix it, I can do that.
    If you use NoScript, remember to check the
    [wasm](https://mk-pmb.github.io/accai-mill26-pmb/docs/security/wasm.html)
    checkbox in trusted site permissions!"

    Two rules keep this cheap:
    - **Run the probe on its own, before the reference implementation.** If the
      check lived inside the big algorithm, you'd have to emit the whole thing
      just to learn the sandbox can't run it. A standalone probe fails before
      you've spent any tokens on the algorithm.
    - **Do the `=== 2` comparison in your head, not in JS.** Emitting a JS error
      branch costs more tokens than the comparison itself. The probe is just
      `return 1 + 1;`; you check the result.
2.  **Set `root`** in the reference implementation to the folder you want to
    export (e.g. `/_ai` or any subfolder). This is the only per-run change.
3.  **Run the reference implementation** in the JS sandbox (`codemode`).
4.  **The sandbox writes the script itself.** The code calls `tools.write` to
    write `bundle.sh` directly into your chat's own folder (mounted at
    `/chats/<this-chat-id>`), then returns only a small confirmation object
    (`{ fileCount, mismatches, wrote, bytes }`). The script content **never
    passes through the LLM**, so the export costs no tokens. If `result.error`
    is set instead, the export aborted (see step 5).
5.  **Download and run.** Files written to the chat's own folder are shown with
    a download button, so the user downloads `bundle.sh` and runs
    `bash bundle.sh` on Ubuntu — no clipboard/paste involved.
6.  **On abort:** if the code returns `{ error, binaries }`, tell the user which
    files were flagged as binary and that this method is text-only — suggest a
    different path for those files. Do not emit a partial script.
7.  **Verify:** the code already round-trips each file in the sandbox and reports
    `mismatches`; if `mismatches > 0`, stop and report the failure rather than
    writing a script. This check runs **inside the sandbox** (pure JS, no LLM
    tokens) — it only confirms the base64 encoding is lossless, so it costs
    nothing in the happy path.

## The trick

The JS sandbox (`codemode`) can **read** the workspace filesystem directly, so
the entire job runs in the sandbox:

1.  Recursively walk the target folder with `tools.ls`.
2.  Read each file's content with `tools.read`.
3.  Base64-encode it with `btoa(unescape(encodeURIComponent(content)))`.
4.  Split the base64 into 800-char chunks; emit one `echo` per chunk inside a
    process substitution.
5.  Emit one command per file:
    `base64 -d > "<relpath>" < <(echo ...; echo ...)`.
6.  **Write** the script to the chat's own folder (`/chats/<this-chat-id>`)
    **from inside the sandbox** with `tools.write`, where it appears with a
    download button. Do **not** write it into the workspace proper, and do
    **not** return the script to the LLM — returning it would force the LLM to
    re-emit the whole thing as a `write` call, which is exactly the token cost
    this method exists to avoid.

The user runs `bash bundle.sh` on Ubuntu; `base64 -d` decodes the stream and
recreates the folder tree. No `urldecode` or other package needed.

## Encoding — base64, not byte escapes

`btoa(unescape(encodeURIComponent(s)))` is the UTF-8-safe encoder:
`encodeURIComponent` turns the string into UTF-8 `%XX` bytes, `unescape` turns
those into a binary string, and `btoa` base64-encodes it. Verified in the
sandbox: 12 MB source → 24 MB base64 in ~0.75 s, round-trip exact.

- There is **no `Blob`/`toBase64Url`** in the sandbox (no DOM), but `btoa`,
  `atob`, `unescape` and `escape` are all available.
- The base64 alphabet (`A-Za-z0-9+/=`) contains none of `$`, backtick, `\` or
  `"`, so a chunk is safe inside single quotes.
- `base64 -d` ignores newlines, so the leading/trailing newline around each
  chunk (which cleanly separates instruction from data) is harmless.

## Why base64 is the right "ASCII tunnel"

The job is to carry arbitrary bytes — including multi-byte UTF-8 emoji — through
a text-only script and reconstruct them losslessly, without ever letting the
data touch a shell metacharacter. base64 does all three at once:

- **Lossless for any bytes.** base64 encodes the raw UTF-8 bytes, so emoji
  (multi-byte) and even binary survive the round-trip exactly.
- **Inherently shell-safe.** The base64 alphabet is `A-Za-z0-9+/=` — none of
  `$`, backtick, `\`, `"`, or `'`. A chunk is safe inside single quotes with
  **no escaping at all**. This is the property that removes the injection risk;
  it is not something you have to bolt on.
- **The JS sandbox can do the work.** `btoa` is available in `codemode`, so the
  encoding happens in the browser, not in the LLM. That is the whole point.

Why not the alternatives (short version — ask your AI for the details if you
tweak this):

- **uuencode / base85:** their alphabets include `'` and `$`, so they're
  *worse* for shell safety than base64 — the exact injection risk we're
  removing.
- **cpio:** an archive format, not an encoding — a different purpose. It
  doesn't remove the need for an ASCII tunnel (a cpio stream is binary and
  would still need base64), and it's only worth considering if you outgrow the
  text-only scope.
- **base32 / hex:** safe but fatter than base64.

> **For future AI agents improving this skill:** don't over-document the
> encoding choice. The notes above are enough; the few users who tweak the
> skill can ask their AI for the details.

## Script shape

```bash
#!/usr/bin/env bash
set -euo pipefail
mkdir -p 'effort_levels.job'
mkdir -p 'effort_levels.job/aux'
base64 -d > 'effort_levels.job/README.md' < <(
echo '
aGVsbG8gd29ybGQK
c2Vjb25kIGNo
dW5rIGhlcmUK
'
)
```

- Emit `mkdir -p` for every parent dir (parents before children).
- Quote the target path in **single quotes** — see the filename rule below.
- All chunks for a file go inside a **single** `echo '…'`, one data line per
  chunk; the leading newline separates the instruction (`echo '`) from the data
  (the base64). The trailing newline comes from the chunking regexp itself (see
  below), so the closing `'` sits on its own line with no blank line before it.
- **Empty files** emit just `: > 'file'` — no `base64 -d`, no stdin
  substitution.
- **No `wait` needed:** `base64 -d` only finishes after reading all input, so
  the file is complete the moment the command returns.
- Always verify the round-trip in the sandbox before returning:
  `decodeURIComponent(escape(atob(b64))) === content`, and report any mismatch.

## Chunk size: no correctness rule, just a line-length default

There is **no rule** for how big a single chunk can be, because there is no
correctness limit to respect. A single `echo` can hold a whole file's base64:
`echo` is a bash builtin (no argv/ARG_MAX cap), the process substitution
streams, and bash has no practical line-length limit at these sizes. So
chunking is purely a **display choice** — how long you want each line of the
script to be.

To be concrete: yes, a single `echo '…'` can hold the whole file's base64 as
**many data lines** — a single-quoted string spans newlines, so you can put one
chunk per line (each honoring B64WIDTH) all inside one `echo`. `echo` is a
builtin (no `execve`/ARG_MAX boundary), bash reads long lines without a fixed
limit, and `base64 -d` ignores the newlines. So the reference implementation
uses **one `echo` per file**, not one per chunk — the chunking is purely a
display choice about how long each data line is, and nothing is lost by it.

`B64WIDTH = 800` is simply the **default base64 line length** — a round,
comfortable number — not a ceiling. The only real constraints are ergonomic:

- **Upper bound (comfort):** keep a single data line short enough to paste and
  read in any terminal/editor. There is no hard cap; pick what's pleasant.
- **No lower bound from overhead:** because all chunks share one `echo` per
  file, chunk size adds no per-line overhead — the only reason not to go tiny is
  that it bloats the line count for no benefit.

If you change it, keep it in the low hundreds to a few thousand — the exact
value doesn't matter for correctness, only for how pleasant the script is to
paste and read.

### Why the data lines stay separate from the instructions

Because a single `echo` could hold a whole file, each file *could* collapse to
one line:

```bash
base64 -d > 'file' < <(echo 'aGVsbG8gd29ybGQK')
```

We deliberately **don't** do that. Instead each file's data goes inside a single
`echo '…'` that spans **many data lines** (one per chunk, each ≤ B64WIDTH),
separate from the `echo '` / `')` instruction lines. That way line-based tools
can address one or the other cleanly — e.g. `sed`/`grep` over just the data
lines (pure base64 alphabet) or just the instruction lines of the whole bundle.

## Filename rule: single quotes, and ban `'` and `"`

Every path is emitted inside **single quotes** (`'…'`). Inside single quotes
bash does no expansion at all, so `$`, backtick, `\`, spaces, globs, etc. are
all literal — no command substitution, no injection. The only character that
breaks a single-quoted string is the apostrophe itself, so the export **rejects
any filename containing `'` or `"`** and aborts rather than emitting a broken
script. In a sane workspace no filename uses either, so this is a free safety
net. (Double quotes would have been the alternative, but they still expand
`$` and backtick, which is exactly the injection risk we are removing.)

## Binary detection (cheap, first-KB heuristic)

`tools.read` decodes bytes as UTF-8, turning invalid bytes into U+FFFD
replacement chars. That is the whole signal behind the "escapeURI blow-up"
idea: `encodeURIComponent` turns each U+FFFD into `%EF%BF%BD` (9 chars), so a
binary file's encoded length balloons far past what text produces. But the
**ratio** alone is ambiguous — emoji-heavy text also blows up ~6× (each
surrogate pair → 6 chars), overlapping with binary. The unambiguous and even
cheaper version is to count U+FFFD directly in the first KB: valid text has
zero, binary has many. No `encodeURIComponent` call needed.

```js
// true if the first KB contains any invalid-UTF-8 byte (i.e. is binary)
const isBinary = s => {
  const head = s.slice(0, 1024);
  for (const ch of head) if (ch === "\uFFFD") return true;
  return false;
};
```

Calibrated in the sandbox: pure ASCII text ratio ≈ 1.0, heavy UTF-8 text ≈ 4,
emoji text ≈ 6 (but **zero** U+FFFD), while PNG ≈ 8.8, PDF-ish ≈ 6.3, and even
a 20%-binary mix ≈ 2.6 — all with many U+FFFD. So the replacement-char count
separates cleanly where the ratio does not.

## Reference implementation

```js
// Step 0: run the probe separately first (see "How to use").
const root = "/_ai"; // ← set this to the folder you want to export
const B64WIDTH = 800; // base64 line length; ergonomics only
const files = [];
async function walk(dir) {
  const listing = await tools.ls({path: dir});
  for (const line of listing.split("\n").filter(Boolean)) {
    const isDir = line.endsWith("/");
    const name = isDir ? line.slice(0, -1) : line;
    const full = dir + "/" + name;
    if (isDir) await walk(full);
    else files.push(full);
  }
}
await walk(root);
files.sort();

const enc = s => btoa(unescape(encodeURIComponent(s)));
const isBinary = s => {
  const head = s.slice(0, 1024);
  for (const ch of head) if (ch === "\uFFFD") return true;
  return false;
};

const dirs = new Set();
const lines = ["#!/usr/bin/env bash", "set -euo pipefail"];
let mismatches = 0;
const binaries = [];
for (const f of files) {
  const rel = f.slice(root.length + 1);
  if (/['"]/.test(rel)) {
    return { error: `filename contains ' or " (not allowed): ${rel}` };
  }
  const content = await tools.read({path: f});
  if (isBinary(content)) { binaries.push(rel); continue; }
  if (rel.includes("/")) dirs.add(rel.slice(0, rel.lastIndexOf("/")));
  if (!content) { lines.push(`: > '${rel}'`); continue; }
  const b64 = enc(content);
  if (decodeURIComponent(escape(atob(b64))) !== content) mismatches++;
  const dataLines = b64.replace(new RegExp(`.{1,${B64WIDTH}}`, "g"), "$&\n");
  lines.push(`base64 -d > '${rel}' < <(\necho '\n${dataLines}'\n)`);
}
if (binaries.length) {
  return { error: "binary files detected (text-only export)", binaries };
}
const sortedDirs = [...dirs].sort((a, b) => a.split("/").length - b.split("/").length);
lines.splice(2, 0, ...sortedDirs.map(d => `mkdir -p '${d}'`));

const script = lines.join("\n") + "\n";
const outPath = "/chats/<this-chat-id>/bundle.sh"; // ← your chat's own folder
await tools.write({ path: outPath, content: script });
return { fileCount: files.length, mismatches, wrote: outPath, bytes: script.length };
```

## Design decisions

Rationale behind the reference implementation, so future edits don't break the
invariants it relies on. The code itself is kept comment-light to save tokens
when it's printed to the sandbox; the reasoning lives here instead.

- **Probe before the algorithm.** The `return 1 + 1;` probe runs on its own,
  before the reference implementation, so a broken sandbox is discovered before
  any tokens are spent on the algorithm. The `=== 2` comparison is done in the
  LLM's head, not in JS, to avoid emitting an error branch. (See "How to use".)
- **One `echo` per file, many data lines.** A single `echo '…'` can hold a
  whole file's base64 as many data lines (a single-quoted string spans
  newlines), so the code emits one `echo` per file, not one per chunk. Chunking
  is purely a display choice about data-line length (`B64WIDTH`). Keeping the
  data lines separate from the `echo '` / `')` instruction lines lets line-based
  tools (`sed`/`grep`) address one or the other cleanly.
- **`dataLines` always ends with `"\n"`.** For non-empty base64, the chunking
  regexp `.{1,B64WIDTH}` with the `"$&\n"` replacement always appends a newline
  to the last chunk, so the closing apostrophe needs no extra newline before it.
  Empty files never reach this branch (they emit `: > 'file'`), so the invariant
  holds.
- **Empty files emit `: > 'file'`.** No `base64 -d`, no stdin substitution —
  just truncate. This is what keeps the `dataLines` invariant above safe.
- **`mkdir -p` for parents, shallow-first.** Parent dirs are collected and
  emitted before children; sorting by path depth (`a.split("/").length`)
  guarantees parents precede children. Top-level files (no `/` in `rel`) are
  skipped when collecting dirs, so no `mkdir -p '.'`.
- **Binary heuristic counts U+FFFD in the first KB.** `tools.read` decodes bytes
  as UTF-8, turning invalid bytes into U+FFFD. Counting U+FFFD directly in the
  first KB is unambiguous (valid text has zero, binary has many) and cheaper
  than the `encodeURIComponent` length-ratio alternative, which is ambiguous
  because emoji-heavy text also blows up ~6×. (See "Binary detection".)
- **Process substitution, not a heredoc.** bash buffers a whole heredoc in
  memory (spilling large ones to a temp file) before running the command,
  whereas the process substitution streams directly into `base64 -d`. There is
  no ARG_MAX / line-length problem: the substitution is a forked subshell
  running `echo` builtins, not argv passed to `execve`, so neither the ~2 MB
  total nor the 128 KiB per-argument cap applies.
- **The sandbox writes the script itself.** `tools.write` writes `bundle.sh`
  into the chat's own folder (`/chats/<this-chat-id>`), where it shows a
  download button — no clipboard, so size is not a paste problem, and the
  content never crosses the LLM boundary. Returning the script to the LLM would
  force it to re-emit the whole thing as a `write` call — the exact cost this
  method exists to avoid.
- **Round-trip check inside the sandbox.** `decodeURIComponent(escape(atob(b64)))
  === content` runs in pure JS (no LLM tokens) and only confirms base64 is
  lossless, so it costs nothing in the happy path.

## Notes / gotchas

- `base64 -d` is coreutils, always present on Ubuntu — nothing to install.
- **Text files only** — the reference implementation aborts if the first-KB
  heuristic flags any binary, so silent corruption is reasonably unlikely now.
  If you genuinely need binaries, use a different path.
- **Filenames must not contain `'` or `"`** — the export rejects them rather
  than emitting a broken script. Everything else (spaces, `$`, backtick, `\`,
  globs) is safe inside single quotes. Still, warn the user if there are very
  suspicious characters. (Workspace corrupted?)
- Clean up any scratch/test files you create in the workspace before finishing.
