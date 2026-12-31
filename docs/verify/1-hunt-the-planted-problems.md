# Hunt the Planted Problems (Block 4)

The PDD's §13.2 lists what can be wrong with a claim; §1.3 says what success means numerically. This block establishes both, and you should expect to spend most of it **fixing and fine-tuning rather than measuring**. 

## The prompt

````markdown title="Prompt — block 4 · Verify"
--8<-- "seeds/4-verify/prompt.md"
````

Steps:

- [x] Run **six clean claims** first, across claimant profiles: all settle in full, no task ever raised
- [x] Aim **one run per planted problem**: matching fail scenario + pinned discrepancy id
- [x] Confirm the pin landed before treating the run as evidence
- [x] **Record per problem**: which Agent caught it, which gate task showed it
- [x] **Three fix cycles**: a whole batch, every fix it shows made at the source, one redeploy; then score one last batch
- [x] **Reproducibility check**: two clean claims with one `profileId` settle to the same cent
- [x] **Conformance sweep** of `sdd.md`: Implemented · Missing · Mismatch · Extra
- [x] Update `PROGRESS.md`

## Clean claims first

A pinned run proves **detection**; a clean run proves **restraint**, and restraint is the harder half. Six clean claims settle untouched before any problem is chased; with fewer, one false referral reads as a third of them against the PDD's one in ten. Every later batch runs whole, clean claims on fresh seeds included, because over-flagging is the failure that reappears and one aimed run cannot see the cost of a fix. The block runs **three fix cycles**, then scores one last batch and hands the rest over. 

## Aiming a run

The generator takes four dials, and this is where they matter:

| Dial | What it does |
|---|---|
| `scenario` | Aims the claim broadly: `auto-settle`, `eligibility-fail`, `review-fail`, `both-fail`, `random` |
| `discrepancy` | Pins **one exact injector id**, the only way to guarantee a problem is present |
| `profileId` | Repeats a claimant (`claims-profile-01`…`12`): the reproducibility tool |
| `seed` | Makes the documents themselves identical between runs |

`3e-run/claims.py` in your seat starts a batch with these dials, watches it, decides the gates and scores the result against the key. It proves what a script can: the gates, the outcome, the incidents, the amounts in the letter. Whether the right Agent named the problem, and whether the letter says what the key asks, is yours to read.

A scenario does not guarantee a route; a pinned id does. The `auto-settle` scenario *suppresses* a pin entirely, so aim with the matching fail scenario plus the exact id. Then read the claim's own answer key to confirm the pin landed **before** treating the run as evidence.

## What to establish

- **Each problem caught by the Agent that owns it**, stopping the claim at the right gate, not caught by something else and not caught twice. One problem reported by three Agents reads to a reviewer as three problems.
- **What the claimant is told matches what happened.** Read the letter from the correspondence entity, never the job log. Read the paid figure from `decisionJson.outcome` against `status`, never from `settlementJson`: that column holds what the settlement *computed*, and after an override the confirmed figures live elsewhere. Score each letter against the answer key's `LetterMustMention`: an approval letter that pays the right amount and never mentions the concern a person ruled on fails it.
- **Two clean claims of one profile settle to the same cent.** Same `profileId`, compare every figure of both records, never the prose. The same `seed` also makes the documents identical, which separates agent variance from document variance. This is where temperature 0 pays its bill. It pays most of it: two runs can agree on every amount and still differ in a field's shape, a flag written as `true` once and as an amount the next time. Compare the shapes too.
- **Fix at the source, in the block that owns it.** And mind the reach of a fix: a case-plan change reaches only instances started *after* the redeploy; an agent change reaches the next call on any instance. Bump, deploy, then start the batch; never deploy into a running one and read half the change. Prove an agent fix on the exact inputs the case sent it: `4-verify/agent_inputs.py` fetches them from the agent's own job, so the debug run is the real call, not a hand-built one.

Verifying a claim, as *The Work That Remains* puts it, has two parts: deciding what the checkable pieces are, and checking them. And "the breakdown fails silently… the mistake is not inside any piece; it lives in how the problem was split into pieces." Your results table is that breakdown, made visible and scored.

## The conformance sweep

Then check the build against the **design**, not just the process: enumerate every stage, task, rule, SLA and variable in `sdd.md` and mark each **Implemented · Missing · Mismatch · Extra**. *Extra* deserves the hardest look: it is what nobody asked for, no tool reports, and every reviewer pays for later.

## Proof

A finished Verify has a scorecard with one row per planted problem: which component caught it and which gate task showed it to a human, and every clean claim beside it, settled untouched. Evidence from a real run of this block:

??? example "The results table: eleven planted problems against the answer key (expand)"

    | Planted problem | Rule | Caught by, alone | Gate a person saw |
    |---|---|---|---|
    | ELIG_POLICY_LAPSED | BR-01 | EligibilityScreening: Policy status fails | H1 Eligibility review |
    | ELIG_IDENTITY_MISMATCH | BR-02 | EligibilityScreening: Identity fails | H1 |
    | ELIG_ADDRESS_MISMATCH | BR-03 | EligibilityScreening: Address fails | H1 |
    | ELIG_COVERAGE_PERIOD | BR-04 | EligibilityScreening: Coverage period fails | H1 |
    | ELIG_LATE_FILING | BR-05 | EligibilityScreening: Filing deadline fails | H1 |
    | REVIEW_LATE_WITH_JUSTIFICATION | BR-05 | EligibilityScreening: late with justification, escalated | H2 Claim review |
    | REVIEW_AMOUNT_INFLATION | BR-29 / BR-41 | the case's payout condition: claimed vs assessed gap | H2 |
    | REVIEW_CAUSE_MISMATCH | BR-17 | CoverageAnalysis: every item excluded as wear and tear, peril fails | H2 |
    | REVIEW_NARRATIVE_CONTRADICTION | BR-30 | CredibilityAssessment: High risk, the sentence quoted | H2 |
    | REVIEW_PRIOR_CLAIM_EROSION | BR-24 | SettlementCalculation: aggregate bound, the earlier claim named | H2 |
    | REVIEW_HISTORY_UNAVAILABLE | B-05 | SettlementCalculation: history unavailable, nothing assumed | H2 |

    All eleven stopped at the gate the key expects, each caught by its owner alone. The generator has since gained a twelfth, `REVIEW_COVERAGE_AMBIGUOUS` (BR-18): two endorsements of the policy disagree about the damaged floor. CoverageAnalysis owns it, and it belongs at H2.

**One row is caught by the case, not an Agent.** Amount inflation is arithmetic: claimed total against assessed total. The run moved that comparison out of a prompt and into a case condition, where it cannot over- or under-fire. Derive what you can compute, and leave judgement to the Agents.

**Restraint, measured.** Every clean claim in the scored batch settled with no task, and none of the clean claims across the whole block was referred. Two claims generated from the same profile and seed matched on every one of their 70 figures, so the reproducibility test passed on agent variance alone. Every letter named what its decision turned on.

