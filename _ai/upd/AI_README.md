
The "upd" (updates) folder is a work-around because the upload UI cannot
overwrite files. Any `[a-z]*.*` uploaded here should have an unambiguous
name twin somewhere in src/; find the twin, delete the twin, and move the
update file into position. (rm+mv is more token-efficient than overwrite.)
