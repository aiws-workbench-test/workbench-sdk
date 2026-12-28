# workbench-sdk

The line formatter `workbench-app` uses, for the acceptance runs of the vibe coding workbench.

Each input line consists of a time, a space, and the content (`TIME TEXT`).
`src/format.sh` prints one table row per input line.

`API_VERSION` is the version of the interface: `workbench-app` accepts only its own.

This release uses interface version 3.

`sh .aiws/verify.sh` checks this repository alone.
