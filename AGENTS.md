# AGENTS.md

This repository is `protobuf-m`: the `mcpplibs.mwrap.protobuf` C++23 module wrapper for
Protocol Buffers 35.1 (the library is `compat.protobuf`, built from the upstream release).

## Working here

- Development procedures and checks: [`.agents/skills/protobuf-m-development/SKILL.md`](.agents/skills/protobuf-m-development/SKILL.md).
- Pull requests, review, branch protection and releases: [`.agents/skills/protobuf-m-contributing/SKILL.md`](.agents/skills/protobuf-m-contributing/SKILL.md).
- Read `docs/usage.md` before changing `protogen` or generated module behavior; `tools/surface.py`
  owns the generated `src/*.cppm`, `docs/api.md`, `tests/macros_test.cpp` and header facades — do not edit
  those by hand.
- Use the mcpp version in `.xlings.json`. Never move a published `mwrap-*` tag or rewrite published bytes.

## Change policy

- One pull request per change, from `origin/main`; CI (`CI` and `templates`) must pass.
- `main` is protected by `.github/rulesets/main.json`: no direct push, no force push/deletion,
  linear history, and **squash merge only**.
- Report what actually ran and what did not; do not claim unexecuted checks.
