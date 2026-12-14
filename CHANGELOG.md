# Changelog

What changed in each release, written for the people who install code-jig. Versions follow [Semantic Versioning](https://semver.org/). The release workflow publishes the section of the tag as the GitHub release notes and refuses a tag without one.

## Unreleased

- `humanize --rewrite` now requires a configured command or an explicit gateway and model. The personal overlay includes an optional adapter for the official `agy` CLI. If you used the old local gateway defaults or key file, follow the [migration steps](docs/rewrite.md#using-an-api-gateway).

## 0.13.1 - 2026-10-20

- `doctor`, `cross-review` and `skill-check` find the native Codex binary behind an npm launcher such as `codex.CMD`, so a Windows install no longer needs `--codex-bin`.
- A tier model missing from your account's catalog now lists the models of the same family first.

## 0.13.0 - 2026-10-20

- `code-jig analyze` now covers Rust, Java and Go projects as well, with an unsafe-code scan that checks each `unsafe` block for a `SAFETY` note.
- Rust analysis keeps an installed build target and says so when it falls back to the host, never lets `rustup` download a toolchain on its own, and puts the noisy clippy lints behind `--strict`. Findings inside test code are skipped.

## 0.12.2 - 2026-10-18

- Every Python file, including the skill scripts and eval fixtures, carries its copyright and licence in an SPDX header, and the six touched skills are re-stamped.
- Release tags are now signed with an SSH key; the key is registered on the maintainer account, so GitHub shows the tag as Verified.

## 0.12.1 - 2026-10-18

- `code-jig humanize` cleans Python docstrings and the comments of JavaScript, TypeScript, Java, C, C++, C#, Go, Rust and CSS, and strips model citation leftovers and chatbot openers.
- `code-jig humanize --rewrite` sends machine-sounding comment text to your gateway and writes the reply back. It refuses unsafe replies, never sends the key over plain http off this machine, and reports how many flagged blocks it refused.
- Ten audit findings fixed, each with a regression test.
- Every source file carries its copyright and licence in an SPDX header, and a test keeps it that way.
- Pull requests need a `Signed-off-by` line (DCO), and CI fails when statement coverage drops under 90 percent or branch coverage under 80 percent.
- Governance, roadmap, code of conduct, architecture and security documents are now in the repository.

## 0.12.0 - 2026-10-17

- The release is now built and smoke-tested as a wheel from the release tree, so what you install is exactly what CI tested.
- The GitHub tarball keeps the files OpenSSF Scorecard reads; the release builder still leaves them out of the wheel.

## 0.11.4 - 2026-10-17

- A malformed HTML section no longer crashes `page_text`, and it now fails closed when the parser raises.
- `agnix` installs its binary.

## 0.11.3 - 2026-10-17

- The core rules tell the agent which subagent type to pick for the job.

## 0.11.2 - 2026-10-17

- The README install block pastes without edits and is rewritten by the release job.
- The `web-consensus` challenger sweeps every claim before reporting and errs toward flagging.

## 0.11.1 - 2026-10-17

- Installs come only from GitHub. The Worker serves just the preview page.

## 0.11.0 - 2026-10-16

- The git gate removes AI attribution from outgoing commits on push, and the pre-push hook runs your `codejig.testCommand` and refuses the push when it fails.
- One AI-watermark remover covers files, commit messages and history, with a `remove-ai-attribution` skill as a safety net.
- Install and update work from a downloaded zip, and the installer checks Python and git first.
- Co-author lines are removed only on a tool signal, so people whose names look like tools are kept.
- Upgrade note: run `code-jig install` after upgrading so the new gate is written.
