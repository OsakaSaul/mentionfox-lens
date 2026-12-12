# Dead-API Guard, vendored copy (pinned)

Copied from the private OsakaSaul/lcncagents repo, packages/dead-api-guard, version 0.2.1,
commit f5237225bf39ab43448fead09985eb69ebd75027 (2026-12-11). Only bin/, lib/, data/,
package.json and LICENSE are kept; no dependencies (Node 18+ built-ins only).

Why a copy: lcncagents is private, so CI here cannot fetch it without a new secret, and it is
not on npm. A copy never changes under CI by itself.

Run by .github/workflows/dead-api-guard.yml on every push and pull request to main:
    node tools/dead-api-guard/bin/dead-api-guard.mjs --strict .
Fails on any BLOCK or WARN finding. To keep a line on purpose, add the comment
"dead-api-guard: ignore" on that line.

To update: copy the same five paths from a newer lcncagents commit and change the
version and commit above in the same commit.
