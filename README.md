# workbench-sdk

The line formatter `workbench-app` uses, for the acceptance runs of the vibe coding workbench. `src/format.sh` reads
`TIME TEXT` lines and prints table rows. Each input line contains a time, a space, and the text, in that order.
`API_VERSION` is the version of the interface: `workbench-app` accepts only
its own.

This release uses interface version 2.

`sh .aiws/verify.sh` checks this repository alone.
