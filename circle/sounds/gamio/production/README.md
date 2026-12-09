# Gamio production base audio

These are unchanged binary assets copied from `Gamio-gg/originals-circle`, `origin/dev`, at the commit in `source.json`. Its SHA-256 map records each file. No local transcode was made.

The shared Circle audio provider uses the production sprite for arc notes, rebound, cashout/win, death/lose, launch, bet, menu clicks and mode entry. Classic/Daredevil music and big wins use the corresponding production files. Delivery is Opus first where supported, with M4A fallback, including retry after a failed fetch/decode. No extra ambient bed is assigned beyond production defaults.

Base audio is not part of the additional 14-cue bonus handoff. The normal game, survey game, menus and standalone bonus previews share a master context and settings. Experimental bonus voices also route through that master; their distinct mode-specific events are preserved.
