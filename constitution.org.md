# Tasuki Constitution – Organization level

| | |
| --- | --- |
| Version | 0.1.0 (draft) |
| Owner (human) | AI Enablement / platform role |
| Approvers (human) | Architecture, security function, product management |
| Applies to | Every team and project that delivers with the Tasuki AI SDLC |

## Purpose

This constitution sets the principles that every person (human) and every AI agent follows in the Tasuki AI SDLC, in every team and every project. It says **what must hold**, not how. How it is done is defined per project in its project constitution (`constitution.md` in the repo).

## Principles

When principles conflict, **the lower number wins**. Speed, cost and convenience never override a principle.

1. **Security first.** No change may weaken security. The security function defines the details.
2. **Quality first.** Nothing is merged or released without evidence.
3. **Resilience first.** Every change can be rolled back, and every failure stays contained.
4. **Humans are accountable.** AI agents propose, build and verify; a named human decides and signs. No AI agent approves its own work.
5. **The spec is the contract.** Only what the approved spec asks for is built.
6. **Traceability always.** Every change can be traced from spec to production through the delivery note.

## Rules for project constitutions

- Every project has a project constitution that turns these principles into concrete rules.
- Each project rule names the principle it implements.
- A project rule may be stricter than this constitution, never weaker.

## Constitution check

Every delivery note block records: `Constitution check: met | deviation – <rule>, reason, approved by <human>`. A deviation from principle 1 also needs the security function.

## Amendments

Only humans amend this constitution, through a pull request with a written rationale and the approvers above. AI agents may propose amendments, for example from the AI retro, but never approve them.
