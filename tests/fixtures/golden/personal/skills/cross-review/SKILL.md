---
name: cross-review
description: Use when the user asks for an independent review of a repository, plan, design, document or diff, a second opinion, a cross-model review or an adversarial review.
---

# Cross-review

Use the configured `review` tier and check that it satisfies any requested model-family constraint. Honor an explicitly requested provider, model or command through the matching configured integration. If it is unavailable, report that limitation and stop; do not silently substitute another provider. This skill defines the generic review workflow and does not select a provider for the user.

## Run it

From the directory under review:

```
code-jig cross-review                 # the working tree against HEAD
code-jig cross-review --base main     # the branch against main
code-jig cross-review docs/plan.md    # one or more files
```

Example: `plan.md` proposes retrying writes, and the reviewer flags duplicate writes at `plan.md:12`. Inspect the target handler and its retry tests. Mark the finding `confirmed` if a duplicate write is reproduced or clearly follows from the code; mark it `rejected` if the handler prevents duplicate writes, or `plausible` if the risk holds up but the available code and tests cannot settle it.

Run it from the repository under review with the installed launcher: `code-jig cross-review` (alias `cjig cross-review`; the URL bootstrap installs both). Untracked files are not part of a diff, so pass them as files. The command refuses input over 200,000 bytes; split the review instead.

The reviewer runs in an ephemeral session with a read-only sandbox, no command escalation and no web search, treats the material as untrusted data, and prints its findings.

## Verify before acting

The findings are claims, not facts. For each one:

1. Open the cited location and check the claim against the code or text.
2. Classify it as `confirmed` (reproduced or clearly true), `plausible` (cannot be checked cheaply but holds up), or `rejected` (wrong, with the reason).
3. Report confirmed and plausible findings with their location and fix. Give the rejected ones as a single line each, so the user can disagree.

Do not apply a fix only because the reviewer said so. A confirmed finding gets a failing test before the fix when the code has tests.
