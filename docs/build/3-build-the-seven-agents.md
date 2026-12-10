# Build the Seven Agents (Block 3c)

Seven checks in the process need judgement, and there are seven because different departments and business owners control them. The contract asks for **seven low-code Agents, one per family of business rules**, named in `contracts/components.md`. Nothing else is built here: the deterministic work is already deployed as the provided processes, or belongs in the downstream case as an expression.

Why low-code, and why before the case? The exercise is about a process that uses judgement where the business needs it, not about agent frameworks. And Agents are the only component testable in isolation, so building them first gives the case block one authoring pass against things that already exist and answer.

## The prompt

````markdown title="Prompt — block 3c · Agents"
--8<-- "seeds/3c-agents/prompt.md"
````

Steps:

- [x] Check `uip login status` and the solution status
- [x] Read the low-code agent reference files from the skill
- [x] Build the seven Agents, each owning the rules `contracts/components.md` gives it
- [x] Test each agent with `uip agent debug`
- [x] Upload the solution to Studio Web
- [x] Update `PROGRESS.md`

## What the agent will review

- **A prompt governs what an agent *reports*, never what it concludes.** Whether a claim reaches a human is a **case condition** over the outputs these Agents emit (a flag count, a risk level, a net payable), never a sentence in a prompt. 
- **A typed output field beats a paragraph of prompt.** When a payload must contain a fact, we declare it as a field in the output schema. A model fills a declared field reliably; prose asking it to be careful competes with every other sentence.
- **One concern, one owner.** An Agent may cite another's finding as evidence; it may never re-raise it as its own. The reviewer sees every finding at once, and one problem reported by three Agents reads as three problems.

## The gate

One real invocation per Agent, on a real claim, with `uip agent debug`: it must return what its §7 section says, **including nothing at all on a clean claim**. A grader's score is about structure and wording; only a run answers whether the agent does the thing.

Every agent that computes a figure runs three times on identical inputs and returns the same figures each time, and each figure agrees with its own copies: claimed against the form, net against its envelope. Temperature 0 does not make an agent deterministic; the repeat run is how you find out.

This workshop writes no evaluation sets for the Agents; Verify tests all seven end to end, on claims with planted problems. On a real project, give each Agent its own set: real inputs with their accepted outputs, re-run whenever its prompt or its model changes. It is [Verify's baseline](../verify/index.md#the-baseline-comes-from-the-process-owner), one Agent at a time.

## Proof

The outcome of this block, open in **Studio Web**, with all seven Agents inside the solution and EligibilityScreening showing what a built one looks like:

![All seven Agents in the solution in Studio Web — EligibilityScreening open with its stepped system prompt, the Analyze Files tool, and typed inputs](3-build-the-seven-agents.images/seven-agents-in-studio-W.png){ .screenshot width="900" }

The lesson's rules are visible in the build: the system prompt works in **named steps** and tells the agent to call *Analyze Files* on the policy **exactly once**, and never on the claim form ("the claim form already reaches you as structured data"); the user prompt carries **typed inputs** (`claimData`, `claimFormDocument`), not pasted text.

<!-- screenshot: one agent's trace — the typed output fields populated, on a real claim -->

Each of the seven runs on a real claim and answers per its rules; the solution is uploaded, and all seven open in **Studio Web**.

## What an Agent hands back

A typed output field beats a paragraph of prompt. Each Agent returns one JSON envelope with the evidence it read, plus a few scalars the **case** routes on. Three real envelopes from generated claims follow. Your field names will differ: your design names them, and `contracts/components.md` in the seed says what each Agent owns.

=== "EligibilityScreening · clean"

    **What to notice:** "found nothing" is a populated answer, not an empty one. Every check quotes what the claim says and what the policy says, then gives a verdict and a reason. The incident falls on the last day of the policy period, and the check says that day counts. A clean claim never shows a screen, so this envelope is the only place you see restraint working. Each check also comes back as its own scalar (`Pass`/`Fail`), which is what the case's gate reads.

    ```json
    {
      "checks": [
        { "check": "Policy status", "claimSays": "Date of loss 2026-11-19",
          "policySays": "Current - Paid in Full", "result": "Pass",
          "reason": "The payment status is Current - Paid in Full, so the policy was in force on the day of loss." },
        { "check": "Identity", "claimSays": "Sarah Chen Wei Ling",
          "policySays": "Sarah Chen Wei Ling", "result": "Pass",
          "reason": "The claimant has the same name as the only named insured on the policy." },
        { "check": "Address", "claimSays": "Blk 234 Toa Payoh Lorong 1, #12-456, Singapore 310234",
          "policySays": "Blk 234 Toa Payoh Lorong 1, #12-456, Singapore, 310234", "result": "Pass",
          "reason": "The block, unit and postcode match exactly, so the claim and the policy describe the same address." },
        { "check": "Coverage period", "claimSays": "Incident date 2026-11-19",
          "policySays": "2025-11-19 to 2026-11-19", "result": "Pass",
          "reason": "The incident date falls on the last day of the policy period, which is included." },
        { "check": "Filing deadline", "claimSays": "Incident 2026-11-19, submitted 2026-11-24, 5 calendar days",
          "policySays": "60 calendar days", "result": "Pass",
          "reason": "The claim was submitted 5 days after the incident, which is within the 60 day limit." }
      ],
      "observations": [
        "The form gives the time as approximately 5:45 AM, while the description says the claimant noticed the water in the evening. This is a difference in wording and does not affect any screening check."
      ]
    }
    ```

=== "SettlementCalculation · aggregate bound"

    **What to notice:** the arithmetic is shown in order, and the evidence is named. An earlier claim in the same policy period already used 110,000 of the 125,000 annual aggregate, so only 15,000 of the 16,600 covered total can be paid. The deductible comes off after that cap, once. `aggregate.bound` and `netPayable` also come back as scalars, and the case sends any bound aggregate to a person.

    ```js
    {
      "currency": "SGD", "basis": "Replacement cost",
      "lines": [
        { "no": 1, "item": "Ceiling panels and plaster", "section": "Dwelling",
          "claimed": 4500, "assessorEstimate": 4873, "cap": -1, "payable": 4500, "boundBy": "" },
        { "no": 4, "item": "Laptop and bedside lamp", "section": "Personal property",
          "claimed": 2100, "assessorEstimate": 1849, "cap": 5000, "payable": 2100, "boundBy": "" }
        /* … 2 more lines */
      ],
      "coveredTotalBeforeAggregate": 16600,
      "aggregate": { "priorClaims": [{ "claimId": "PCL-PRIOR-01", "paid": 110000 }],
                     "priorPaid": 110000, "remaining": 15000, "bound": true, "historyStatus": "available" },
      "coveredTotalAfterCaps": 15000, "deductibleApplied": 2500, "lossOfUsePayable": 0,
      "netPayable": 12500,
      "capsThatBound": [ "The annual aggregate of 125,000.00 SGD binds: 110,000.00 SGD was already paid this policy period, so only 15,000.00 SGD remained against a covered total of 16,600.00 SGD." ],
      "reasonableness": { "claimedTotal": 16600, "assessedTotal": 15774, "ratio": 1.05, "flagged": false }
    }
    ```

=== "AssessmentReportValidation · unusable"

    **What to notice:** this claim was sent another claim's assessor report. The Agent compares the three things that tie a report to a claim and quotes both sides of each. Because the report belongs elsewhere, it says it did not rely on the report's prices. `conclusion` is the routing scalar: `Unusable` sends the claim to a person to get the right report, with the reason already written.

    ```json
    {
      "belongsToClaim": [
        { "element": "claim reference", "report": "PCL-7710309", "claim": "PCL-7710301", "matches": false },
        { "element": "property", "report": "Flat 12A, Block 7, Mei Foo Sun Chuen, 33 Broadway, Lai Chi Kok, Kowloon",
          "claim": "Blk 234 Toa Payoh Lorong 1, #12-456, Singapore 310234", "matches": false },
        { "element": "incident date", "report": "2026-10-29", "claim": "2026-11-19", "matches": false }
      ],
      "missingElements": [], "contradictions": [], "unpricedClaimedItems": [],
      "observations": [
        "The report is in HKD and describes a bathroom pipe loss in Kowloon, while the claim is in SGD for a Toa Payoh ceiling leak.",
        "Because the report is for another claim, its priced items were not matched to the claimed items and the completeness, consistency and pricing checks were not relied on."
      ],
      "conclusion": "Unusable",
      "reason": "The report names a different claim reference, a different property and a different incident date from this claim, so it was prepared for another claim. It must go to a person to obtain the correct assessor's report."
    }
    ```
