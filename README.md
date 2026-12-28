# workbench-sdk

The line formatter `workbench-app` uses, for the acceptance runs of the vibe coding workbench. `src/format.sh` reads
`TIME TEXT` lines and prints table rows. `API_VERSION` is the version of the interface: `workbench-app` accepts only
its own.

This release still uses interface version 5. We'll bump the interface version in the next step.

`sh .aiws/verify.sh` checks this repository alone.
