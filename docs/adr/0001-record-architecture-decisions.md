# 0001. Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-07-31

## Context

BlueMarket is built as a learning and demonstration project, so the reasoning
behind a design is at least as valuable as the design itself. Several choices
ahead are genuinely contested — where transaction boundaries live, how stock
concurrency is handled, where the JWT is stored on the client — and each has a
defensible alternative.

Two failure modes are likely without a written record. First, a choice made in
week one gets silently reverted in week six because nobody remembers the
constraint that motivated it. Second, when the project is discussed with someone
else, the answer to "why this way?" is a vague recollection rather than an
argument.

Commit messages are the wrong place for this: they explain a change, not a
standing constraint, and they are not discoverable months later.

## Decision

Every non-obvious architectural or design choice is recorded as an Architecture
Decision Record in `docs/adr/`, following the format described by Michael Nygard.

Files are named `NNNN-kebab-case-title.md` with a zero-padded, monotonically
increasing number. Each record follows [`template.md`](template.md): Context,
Decision, Consequences, Alternatives considered.

ADRs are immutable once accepted. A decision that no longer holds is not
rewritten; a new ADR supersedes it, and the old one gets its status updated with
a link forward. The record of having changed our mind is part of the history.

An ADR is written in the same commit as the code it justifies, not afterwards.

## Consequences

Design discussions produce a durable artefact, and the "why" survives long after
the person who decided it has forgotten. Onboarding — including future-me —
starts from intent rather than from reverse-engineering.

The cost is real: each contested decision now carries a writing step, and there
is a standing temptation to over-document. Obvious choices that follow directly
from the stack in `CLAUDE.md` do not warrant an ADR. The bar is: would a
competent reviewer reasonably have expected something else here?

## Alternatives considered

### A single ARCHITECTURE.md kept up to date

Describes the current state well but loses the chronology and the rejected
options. It also invites edits that quietly erase past reasoning, which is the
exact thing worth keeping.

### A wiki or an external tool (Notion, Confluence)

Decouples the decisions from the code they govern. They drift, and they are
invisible during code review. Keeping ADRs in the repository means they are
versioned, diffable, and reviewed alongside the change they describe.
