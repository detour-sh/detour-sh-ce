# Security policy

Detour holds your saved context and the access keys your AI tools use, so it is built to be easy to
inspect and hard to misuse. This page says what it will never do, how to check a release, and how to
report a problem.

## What Detour will never do

- **Phone home.** No usage data, no analytics, no update check. The app makes no outbound call.
- **Update itself.** You choose when to upgrade.
- **Listen beyond your machine by default.** The example compose file publishes its ports on
  `127.0.0.1` only, and Detour answers `403` to clients on public IP addresses unless you turn that off.
- **Run as root.** The image runs as a non-root user, and the compose file adds a read-only root
  filesystem, drops every Linux capability and sets no-new-privileges.

## How to check a release

Each release publishes a container image signed with Sigstore `cosign`, build provenance, an SBOM
(CycloneDX) and a checksums file, each with a signature, and release notes with the exact
`cosign verify` command. There is no `latest` tag: pin a version or a digest.

Verify the signature before you run an image. If it fails, do not run it, and tell us. The steps, and
what can and cannot publish a release, are in [docs/RELEASES.md](docs/RELEASES.md).

## How we enforce this

- Every GitHub Action is pinned to a full commit SHA, and every base image to a digest. Python
  dependencies are installed by hash.
- Workflows default to read-only permissions and never use `pull_request_target`.
- CI fails on a committed secret, a personal email address, an unpinned dependency source, or a
  download piped to a shell (`scripts/check_repo.py`).
- Every pull request lints the Dockerfile, builds the image, scans it for high and critical
  vulnerabilities, makes an SBOM, and runs browser tests against it.
- Only the release workflow publishes, only from a version tag on a commit already on `main`, with
  no build cache and no stored secret. Version tags cannot be moved or deleted.
- CodeQL code scanning and OpenSSF Scorecard run on every change to `main` and weekly.
- Dependency updates arrive in small, reviewed pull requests, at least a week after the version was
  published. Security updates arrive as soon as they are published.

## Supported versions

Security fixes are made on the `main` branch and included in the next release.
Please run the latest version.

## Reporting a vulnerability

Please do not report security vulnerabilities through public issues,
discussions, or pull requests.

Report them privately through GitHub:
**[Report a vulnerability](https://github.com/detour-sh/detour-sh-ce/security/advisories/new)**
(the **Security** tab, then **Report a vulnerability**).

Please include:

- A description of the issue and its impact.
- Steps to reproduce, or a proof of concept.
- The affected version or commit.

## What to expect

- We aim to acknowledge reports within 3 business days.
- We'll keep you updated while we investigate and fix the issue.
- We'll coordinate a disclosure date with you and credit you in the advisory,
  unless you'd rather stay anonymous.

Please give us reasonable time to release a fix before disclosing publicly.
