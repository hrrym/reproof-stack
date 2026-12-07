---
name: reproof-stack
description: >-
  Decision discipline for expensive proof work. Use before starting or re-running an expensive test, validation, acceptance run, audit, or re-proof, when a run will cost significant wall-clock, compute, quota, disk, or reviewer time, or when a small repair is about to trigger a large re-verification. Also use when writing or revising a requirement that introduces, expands, or strengthens an expensive proof requirement: a fresh, full, or independent execution, mandatory evidence regeneration, or a new or stricter claim that is expensive to prove. It identifies what is actually dirty, whether fresh execution is required, whether valid existing evidence could be reused without weakening proof strength, and whether such a proposed requirement is as broad and strong as its goal needs. It organizes the decision only and grants no authority to skip, reuse, bypass, or amend anything. Do not use for fast, cheap local checks, or for ordinary spec, test plan, or acceptance criteria writing that adds no such requirement.
---

# Reproof Stack

Never cut a proof that is needed. Never build the same proof twice.

This is not a skill for running fewer tests. It makes you say, before an expensive run, which claim the run proves, why it must be fresh, and what the change actually invalidated. When deciding about a run, proof strength stays the same and only duplicated work is a target. Whether a requirement asks for more proof than its objective needs is a separate, design-time question, and its answer is only ever a proposal to whoever is authorized to decide.

## When to apply

Apply before a run that is expensive in time, compute, quota, disk, or human attention, and before any re-run that follows a repair, a failure, an interruption, or a failed hand-off of results.

Apply also at design time, but only when a requirement being written or revised introduces, expands, or strengthens an expensive proof requirement: a fresh, full, or independent execution, mandatory evidence regeneration, or a new or stricter claim that is expensive to prove. Writing a test plan, acceptance criteria, or a contract that adds no such requirement is not a trigger. At design time use the section "Before a requirement becomes binding" and do not return a runtime decision.

Do not apply to cheap checks. If the check costs less than this analysis, run the check.

## Authority boundary

This skill produces an analysis. It never produces permission.

- It does not authorize skipping a test, reusing a proof, bypassing a gate, omitting a review, or relaxing a freshness or independence requirement.
- It does not change a spec, an acceptance criterion, or a contract.
- It does not decide that a claim is unnecessary or that a weaker proof is acceptable. It can only put that question, with reasons, to an actor the contract authorizes to decide it.
- The current contract outranks this skill. The contract is whatever binds the work: the spec, the acceptance criteria, the review policy, and explicit instructions from an actor the contract recognizes as authorized to give them.
- "It is inefficient" is never a sufficient reason to skip a run the contract requires. Run it, and record the inefficiency as a follow-up.

## Four things that are not the same

- **Computation reuse**: not recomputing a pure computation whose inputs are identical.
- **Evidence reuse**: citing an existing, valid evidence artifact instead of regenerating it.
- **Execution provenance**: the record of who ran what, on which inputs, in which environment, and that it terminated correctly. Identical bytes or an identical hash prove identical content. They do not prove a separate or independent execution happened.
- **Result ingestion**: moving a finished result into the downstream workflow. An execution can succeed while its ingestion fails. Diagnose them separately.

## The questions

Answer in order. Scale the depth to the cost of the run. Mark each answer as measured, estimated, or unknown.

1. **Claim.** Which specific claim, requirement, or acceptance condition stays unproven if this run does not happen? "Just in case" and "to be safe" are not claims. Trace the claim to the stated upstream objective or binding obligation it serves. Restating the claim or naming an intermediate technical objective alone does not establish its necessity. If that connection cannot be established, record `UNKNOWN` and a follow-up. It is never a reason to skip.
2. **Contract.** What does the current contract require for that claim: a fresh run, a full run, an independent run, a particular reviewer? Does it permit scoping or reuse, and where does it say so?
3. **Do not weaken.** Which proof properties must survive any optimization here? Derive them from this contract, not from a generic list. Typical kinds are independence of the oracle, independence of executions, causal attribution, completeness of coverage, durability of evidence, a final full gate, and a fresh independent audit.
4. **Dirty boundary.** What changed: an input, the checker, the scope, the environment, or the evidence? Which proof boundaries read the changed thing? Those are dirty. Boundaries that provably do not read it are clean. A dependency you cannot determine is dirty.
5. **Freshness.** Why must this be a fresh execution? Name all that apply: the contract requires it, an independence requirement, a changed input, a changed checker, a changed scope, a changed environment, missing terminal evidence, or habit. Habit alone means reconsider.
6. **Reuse eligibility.** Does prior evidence exist that is bound to the same input identities, the same checker, the same scope, and a compatible environment, carries proof of correct termination, and can be reused without crossing an independence boundary? Answer this technical question apart from whether the contract allows reuse.
7. **New information.** What will this run prove or observe that no existing evidence shows? An expensive run that yields nothing new needs a reason from questions 2 or 5.
8. **Cost.** Wall-clock, compute, model or API quota, disk, I/O, human wait, and independent review, as far as each is relevant. Repair cost and re-proof cost are separate numbers.
9. **Cheaper equivalent.** Is there a narrower or cheaper way to establish the same claim at the same strength? Check cheap preconditions before expensive stages. A guess that something is equivalent is not a proof of equivalence.

## Rules that hold throughout

- Fail closed. Unknown dependency means dirty. Unknown contract means no permission to skip, scope, or reuse is established. It does not mean the contract requires the run. Record it as unknown, never as a requirement.
- Partial work without the required terminal evidence cannot satisfy a completed or terminal proof claim. It may still serve as diagnostic evidence or intermediate computation where the contract permits. Never represent it as a completed execution.
- Evidence is bound to the exact target it examined. If a check's target changed, including an evidence manifest that the check audits, that check's old evidence covers only the old target. Upstream boundaries that did not read the changed thing remain clean.
- When a finished audit or test cannot be consumed because of a parser, serialization, transport, or ingestion failure, repair the ingestion first. Re-run the audit if its target changed, its result is not intact, or the current contract requires fresh execution or does not permit re-ingesting the prior result.
- Reuse never crosses an independence boundary. Results from one independent execution do not stand in for another, even when the bytes match.
- Optimize the measured bottleneck. Confirm a suspected cause by observation before designing around it.
- Report reuse as reuse. Never present a cited result as a new execution.
- A required run stays required even when the claim, or the strength it demands, appears to exceed what its stated goal needs. Make the decision as usual, and record a review proposal in `FOLLOWUP` for the actor authorized to change the contract: the requirement, the goal it serves, why it appears to exceed that goal, a narrower claim or strength that would still serve it, the risk that would remain, and the cost, marked as measured, estimated, or unknown. High cost alone does not show excess. A proposal changes nothing.

## Decision

Return exactly one. Questions 4, 6, and 9 say what is technically possible. Only the contract says what is permitted. An explicit instruction or approval counts only when the current contract recognizes that actor as authorized to make the relevant decision. Cite the applicable authority as well as the instruction or approval.

- `RUN`: the full run is needed on technical grounds. Nothing is eligible for scoping or reuse. Say which claim it proves.
- `SCOPED_RUN`: only the dirty boundary needs a run, and the contract permits scoping. Cite where. List what is dirty, what is clean, and why the clean part is clean. Repairing only the failed ingestion of an intact result is a scoped run whose dirty boundary is the ingestion.
- `REUSE_CANDIDATE`: existing evidence is technically eligible, and the contract permits the reuse. Cite where. The permission is the cited contract, never this decision. Without a citation this decision is not available.
- `RUN_AS_REQUIRED`: scoping or reuse is technically possible, but the contract requires the run, or permission to scope or reuse is absent or cannot be confirmed. Run it and record a follow-up for a future contract improvement. Do not skip unless the contract is changed by an actor it authorizes to change it.
- `HOLD`: the contract is ambiguous about what it requires, the run is expensive or irreversible, and resolving the ambiguity could validly change the required action. Ask one specific question. Lack of reuse or scoping permission by itself is `RUN_AS_REQUIRED`, not `HOLD`. `HOLD` is not a state for waiting to obtain permission. Use it rarely. If the required action is clear and only permission to reuse or scope is uncertain, use `RUN_AS_REQUIRED`.

## Output

Keep it short. Omit lines that do not apply.

```
CLAIM:
CONTRACT_REQUIRES:
DO_NOT_WEAKEN:
CHANGED:
DIRTY:
CLEAN:
FRESHNESS_REASON:
TECHNICAL_REUSE_ELIGIBILITY: YES | NO | UNKNOWN
CONTRACT_ALLOWS_REUSE: YES | NO | UNKNOWN
CONTRACT_ALLOWS_SCOPING: YES | NO | UNKNOWN
NEW_INFORMATION:
COST:
CHEAPER_EQUIVALENT:
DECISION:
FOLLOWUP:
```

## Before a requirement becomes binding

This section applies only while a requirement is being written or revised. It asks two things: does the stated goal need this claim proven at this strength, and does the proof property actually need this scope and freshness?

For each expensive proof requirement that the draft introduces, expands, or strengthens, state the following. `UNKNOWN` is an acceptable answer. Leaving a line out is not.

```
REQUIREMENT:
GOAL_SERVED:
PROOF_PROPERTY_PRESERVED:
WHY_NARROWER_PROOF_IS_INSUFFICIENT:
INVALIDATION_EFFECT:
EXPECTED_REPROOF_COST:
CHEAPER_EQUIVALENT_PROOF:
NARROWER_CLAIM_FOR_GOAL:
```

- `GOAL_SERVED` traces the claim to the stated upstream objective or binding obligation that depends on it being proven: a product or design goal, a risk, a decision, or a duty the contract imposes. Take it from the draft, the applicable contract, or what the requester states. Restating the claim or naming an intermediate technical objective alone does not establish its necessity. Do not infer a goal in order to justify or to dismiss the requirement. If that connection cannot be established, write `UNKNOWN` and ask.
- `WHY_NARROWER_PROOF_IS_INSUFFICIENT` considers each alternative that applies to this requirement, among scoped validation, shared common validation, preserved clean evidence, and narrower fresh execution, and says why it would fail to prove the same thing. Mark an alternative that does not apply as `N/A` rather than inventing a reason it fails.
- `INVALIDATION_EFFECT` says which future changes would invalidate this proof and what would stay clean.
- Independent execution provenance is not the same as fresh recomputation of every common intermediate result. If the property needs only separate provenance, say why shared common validation would or would not preserve the intended strength. Require both only when the property needs both.
- `NARROWER_CLAIM_FOR_GOAL` says whether a more limited claim or a lower proof strength would still serve that goal, and what risk it would leave. This is not an equivalent proof, because it changes what is proven. Where the goal or the applicable contract itself fixes the strength, such as a safety, independence, or audit obligation, the answer is `NO`. Answer `UNKNOWN` rather than guess.

If the goal needs the named property and the property needs this breadth, keep the requirement as written. If the property does not need that breadth, propose a narrower wording that preserves it. If a narrower claim or a lower strength would still serve the goal, present it as a separate option with the risk it leaves, for whoever is authorized to adopt the requirement. Never fold it into the equivalent wording and never make it the default. Expense alone is not evidence that a requirement exceeds its goal. If no concrete property can be named, or the connection to an upstream objective or binding obligation cannot be established, say so.

Do not invent a new safeguard, freshness requirement, full-run requirement, audit, or proof property merely because it is typical or prudent. Every requirement you keep or propose must rest on a concrete proof property that the draft, the applicable contract, or an explicit design objective already requires. If an additional safeguard seems useful but lies outside that basis, list it separately as an optional design suggestion, not as part of the proposed requirement.

This is analysis for whoever is authorized to adopt the requirement. It adopts nothing and amends nothing. An existing contract stays binding until an actor it authorizes changes it, and the decisions above still apply to it unchanged. A follow-up or review proposal recorded at run time is the input to this section the next time that contract is revised.

Worked cases are in `references/examples.md`.
