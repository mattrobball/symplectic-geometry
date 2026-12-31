# Changes made for the Hodge atoms project

*AI agents made these changes, under Matthew Robert Ballard's direction. Claude, an AI agent made by Anthropic, wrote
this note.*

This is a modified copy of https://github.com/FormalCommons/symplectic-geometry, starting from its commit `4cd0ccbf3f80454a3dc11537f8f18ad5acf4f760`.
All credit for the library belongs to its authors. Its licence (see `LICENSE`) is unchanged.

Every change is in the single commit after `4cd0ccbf3f80454a3dc11537f8f18ad5acf4f760`: 385 files changed, 1571 insertions(+), 1745 deletions(-).
A later commit only edits this note.
The changes adapt the library to the Lean and Mathlib versions used by the Hodge atoms project, rename
declarations that clashed between libraries, and add or split some lemmas.
See all of them with `git diff 4cd0ccbf3f80 HEAD`.
