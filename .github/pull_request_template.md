<!--
Short lines, one fact per bullet. State what ran and what did not. Delete comments.
-->

## What this changes
- Summary:
- Released wrapper version affected (if any):

## Checks run
- [ ] `python3 tools/check_mwrap_release.py`
- [ ] `python3 tools/check_examples.py`
- [ ] `mcpp build --strict` / `mcpp test` (dev and release)
- [ ] `examples/codegen` and `examples/gzip` (`mcpp run`)
- [ ] `python3 tools/test_template.py --toolchain gcc@16.1.0` (both templates)
- [ ] `python3 tools/check_exports.py`

Ran on: <OS, mcpp version, toolchains>

## Notes
- CI requirement: `CI` and `templates` must pass; merge is squash-only.
- If this depends on an unpublished mcpp-index change, name it here and link the PR.
