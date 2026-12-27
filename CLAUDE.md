# Detour Community Edition

See `CONTRIBUTING.md` for setup, tests and UI rules, and `docs/RELEASES.md` for how releases are made.
Dev environment: `.claude/dev-env.md`.

- Record what changed in this repository: commits, `CHANGELOG.md` and `docs/decisions/`. Open work is not tracked here.
- Versioning (`docs/decisions/0002-patch-releases-by-default.md`): every release is a patch bump.
  Don't pick a minor or major version unless a maintainer asks for it; you may suggest one, with the
  reason. Don't release after each pull request: leave entries under `[Unreleased]` until a
  maintainer starts a release.
- Workflows are few. `_auto:deploy` (`ci.yml`) runs on pull requests and pushes to `main`, and never
  publishes. `_manual:release` is the only workflow that publishes, from a version tag on `main`.
  `scorecard` is the one exception to the naming, because OpenSSF requires it to be its own workflow.
- Pin every action to a full commit SHA and every base image to a digest. Run
  `python -B -m unittest discover -s scripts` and `python scripts/check_repo.py` before you push.
- Commit messages and pull requests describe the change for a reader of the project: a short
  imperative summary, then why. No chat or session links, no tool trailers, no personal notes.
