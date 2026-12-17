---
name: protobuf-m-contributing
description: Contribute to protobuf-m - branch, pull request, review, required CI checks, squash-only protected main, and the mwrap release/index publication workflow.
---

# Contribute to protobuf-m

Read [AGENTS.md](../../../AGENTS.md) and the [development skill](../protobuf-m-development/SKILL.md). The
wrapper policy is the mwrap specification in [mcpplibs/mwrap](https://github.com/mcpplibs/mwrap):
[spec/mwrap.md](https://github.com/mcpplibs/mwrap/blob/main/spec/mwrap.md) and
[docs/contributing.md](https://github.com/mcpplibs/mwrap/blob/main/docs/contributing.md).

## Pull requests

1. Start from `origin/main` (`git fetch origin && git switch -c <topic> origin/main`), never from another
   pull request's branch. One change per pull request.
2. Run the local checks in the development skill that match the change; state what ran and what did not in
   the description. Do not claim unexecuted checks.
3. Open a pull request against `main`. The description states the change, the checks run, and any dependency
   on an unpublished mcpp-index entry (for example `compat.protobuf`'s `protoc-gen-cppm`).
4. CI must pass: the `CI` check from `.github/workflows/ci.yml` (aggregate of `mcpp` on Linux/macOS/Windows
   and the wasm32 Web row) and the `templates` check from `.github/workflows/templates.yml`. Review your
   own diff before asking for review; fix failures in the same branch.
5. Merge is **squash-only** with a declarative pull request title (one commit per pull request).

## Branch protection

`main` is protected by the ruleset `main-branch-protect`, recorded in `.github/rulesets/main.json` and
applied to the repository:

- no direct push, no force push or deletion, linear history;
- required status checks `CI` and `templates`;
- pull requests only, merged by squash (`allowed_merge_methods: ["squash"]`).

The ruleset's bypass actor is `@Sunrisepeak`, pull requests only; do not use it to skip a required check.
GitHub does not read the JSON file itself: an administrator applies it after changing the file.

## Releases and mcpp-index

A release is a wrapper revision, not a new upstream version:

1. Bump the version in `mcpp.toml` and `rules/mcpp.toml` (`35.1` -> `35.1.1`) and update
   `README.md`, `README.zh.md` and `docs/usage.md` (both READMEs must contain the version string and stay
   under 150 lines with cross-links).
2. Check with `python3 tools/check_mwrap_release.py`, run the full checks, and merge the pull request.
3. Tag `mwrap-<version>` and push the tag. The release workflow requires a successful `ci.yml` run at that
   exact commit, verifies `--tag`, and publishes the immutable `protobuf-m-<version>.tar.gz` and `.sha256`.
   Never move a tag or replace an asset.
4. Mirror the release asset to the GitCode `mcpp-res/mwrap-protobuf` release (`<version>` tag) with the
   same bytes, and verify the checksum. mcpp-index lint requires the CN URL to exist.
5. Update mcpp-index in one pull request: add `["<version>"]` to `pkgs/mwrap/protobuf.lua` **and**
   `pkgs/p/protogen.lua` (same archive, GLOBAL + CN URLs and sha256), update the codegen consumer test and
   workflow gating, wait for CI, and squash-merge.
