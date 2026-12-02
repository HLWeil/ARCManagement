
## ARCtrl

1. **Project-file integration.** Replace the single `arc.yml` prototype with the
   resources selected by `.arc/project.yml` ([spec](../docs/spec/project_file.md),
   [handling plan](project_file_handling.md)).
2. **Project-backed save and recovery** across several files, with conflict
   checks and per-ARC archives.
3. **Native API and docs** for that lifecycle.

Decisions needed for that work:

- How to fingerprint and checkpoint several managed files.
- What staging and recovery guarantee to give when only some file writes succeed.
- Whether workspace IO stays synchronous or gets async native facades.

Points worth discussing:

- **Validation strength.** Writes are checked with the management validator. The
  SQL view `core_validation_errors` is stricter, so a stored ARC can still
  report rows there. Should writes enforce the view?
- **Identity across reads.** Two reads may return distinct objects for the same
  entity. Callers compare by `Id`. Is that enough for UI consumers?
