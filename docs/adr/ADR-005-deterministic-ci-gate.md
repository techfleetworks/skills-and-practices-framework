# ADR-005: Keep the per-PR quality gate deterministic; audit dependencies on a schedule

## Status

Accepted (2026-12-02)

## Context

The CI quality gate (`.github/workflows/ci.yml`) blocks every PR to `main`. It is meant to
block on things this repository controls: an unresolved reference, a stale generated contract,
a failing test. One step, `npm audit --audit-level=high`, did not fit that contract. `npm
audit` queries a **live advisory database**, so its verdict changes with time rather than with
the code: a newly published advisory against an already-committed, unchanged dependency turns
the gate red on a pull request that touches nothing related to it.

That is exactly what happened. A namespace-only PR (two string lines, no dependency change)
failed the gate because a critical `cross-spawn` advisory had landed in the database since
`main` last ran CI. The gate's green checkmarks on `main` were stale — a re-run would have
failed too — so a green no longer meant "the committed code is sound," only "nothing new had
been published the last time this ran." A merge-blocking gate must be **deterministic**: the
same commit must give the same verdict today or next month.

## Decision

Remove `npm audit` from the per-PR `quality-gate` job, and run dependency vulnerability
scanning in a dedicated scheduled workflow, `.github/workflows/security-audit.yml` (daily
`cron` plus `workflow_dispatch`).

The per-PR gate now depends only on committed inputs. The security scan is **relocated, not
removed**: it still runs `npm audit --audit-level=high` and still fails closed (a
high/critical advisory fails the run), on a schedule where a new advisory surfaces as a
tracked failing run instead of a block on an unrelated PR.

## Consequences

- **The PR gate is deterministic.** It can only fail on this repo's own contents, so it
  cannot flakily block an unrelated change when the advisory database moves. A green gate
  again means "the committed code is sound."
- **Dependency security coverage is continuous, not weaker.** The scan runs daily even when no
  PR is open, so it catches a new advisory the day after it lands rather than only when the
  next unlucky PR runs. It fails closed, so a vulnerability shows as a failing `Security audit`
  run.
- **A known issue surfaces where it belongs.** The first scheduled run will fail on the
  existing critical `cross-spawn` advisory in `library/package-lock.json`. That is the correct,
  visible signal to bump the dependency — handled on its own, not by blocking unrelated work.
- **Recommended complement (not in this ADR):** enable Dependabot so advisories also arrive as
  automated update PRs; the scheduled audit remains the backstop.
- **Trade-off accepted:** a brand-new advisory no longer blocks the *first* PR after it lands.
  That coupling was never deterministic protection; the daily scan (plus Dependabot) is the
  deliberate, non-flaky replacement. This complements ADR-004's note on supply-chain integrity
  of build/runtime dependencies.
