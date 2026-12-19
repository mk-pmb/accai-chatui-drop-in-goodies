
(Copyright status: This skill was written by mk-pmb, without AI input.)

To know what this project is about, first read /package.json, /README.md,
and /_ai/project_summary.md.

Explore the repo and write a read-ahead summary, so that the above init line
will save future you (or other LLMs) the reasoning effort and tool calls for
the exploration that you'll do now. If the summary exists, verify and update
it if needed. In the summary, avoid useless repeats of info that is obvious
from the other files stated in the init line above.

Bad: State the license or version.
Good: Assume future LLM will know license and version from reading package.json.
Bad: Refer to maintainer by name, which may change in future versions.
Good: Use role name, so future LLM will look it up in package.json if needed.

Don't summarize in this chat: This chat is meant to be discarded, because any
user reply would resubmit all your reasoning and tool calls as input tokens,
contradicting the goal.
Everything important must go to the file so I can start future chats on a blank
slate with just the init line followed by the real question or task.
