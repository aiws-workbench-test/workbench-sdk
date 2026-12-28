# workbench-sdk

The line formatter `workbench-app` uses, for the acceptance runs of the vibe coding workbench. `src/format.sh` prints
a table row for each input line. Each line contains a time, a space, and the message text (`TIME TEXT`).
`API_VERSION` is the version of the interface: `workbench-app` accepts only
its own.

This release uses interface version 4.

`sh .aiws/verify.sh` checks this repository alone.
