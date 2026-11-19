# Snapshot policy

- Naming: NN-state-YYYY-MM-DD, e.g. 00-clean-2026-11-19
- 00-clean is taken after install and updates; never deleted
- A new snapshot before every exercise series
- Target VMs return to 00-clean at the end of each session
- At most 3 snapshots per VM
- No snapshot while a real key or password is inside the VM
