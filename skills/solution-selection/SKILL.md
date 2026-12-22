---
name: solution-selection
description: Choose who should own reusable behavior before adding, extending or inheriting it, including during fixes, refactors and handoffs. Check existing APIs and maintained alternatives before writing custom infrastructure. Skip routine business logic, direct calls to an obvious standard API and edits unrelated to reusable mechanisms.
---

# Choose the implementation owner

Start from the required behavior and its authoritative source. Separate user constraints from a previous agent's choices. A passing suite establishes only the behavior it exercises.

## Decide before coding

- Name the capability in domain terms and the hard constraints that could rule out a solution. Can the work disappear? Trace the current caller and check who already handles the difficult cases.
- Inspect the repository, platform, standard library and installed dependencies at the actual versions. Look one level above the primitives for a complete operation, official adapter or component. Keep project-specific policy and presentation local. Stop once a verified fit covers the contract without avoidable machinery.
- Before building or extending a generic mechanism, search beyond installed packages. Check maintained candidates against primary sources, recent maintenance, runtime fit and actual integration cost. Use a small probe for the uncertainty that could reverse the decision. Apply project release and changelog rules before adoption. Use deeper design research for consequential trade-offs.
- For custom infrastructure, give a brief evidence-backed reason in the work summary or existing decision record. Identify a material quality or semantic gap in viable candidates, or a clearly disproportionate measured dependency cost for the capability used. Line count, prior use and an empty manifest prove none of these. Mark missing evidence as unresolved and specify the check. Proceed with independent work.

## Verify ownership

Prefer explicit state, parentage and lifecycle events. If a solution infers them from draw order, timing or transient focus, verify the guarantee and test the event order that could invalidate it. Check both what the replacement affects and which existing states constrain it.

Trace a real public operation to the API doing the work. Identify any parallel implementation that would still perform the same job if that API disappeared. Remove redundant code within scope and explain any necessary remainder. Check all in-scope callers before claiming a migration is complete.

On delegation or resumption, pass along the required behavior, verified choice and source, unresolved constraints, remaining duplicates and public check. Reopen provisional choices when evidence is missing or constraints change. Keep routine decisions inline.
