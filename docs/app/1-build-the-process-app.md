# Build the Process App (Block 6)

`PDD.md` §11 asks for the view the claims team lead has never had: every claim, where it is, how long it has been there, and what is waiting on a human (a work queue, an SLA and ageing view, and a per-claim drill-down). Today that view is a shared spreadsheet overwritten daily (§4.4, PP5); nobody can say how many claims are near their deadline. The PDD calls the replacement **a requirement, not a nicety**. This block builds it: a standalone **Coded Web App** with three screens: a portfolio dashboard, a searchable claims list, and one claim in full.

It comes after the hand-over for a reason. This app **reads what every other block produced** (the claim record, the case's own status words, the gate tasks in **Action Center** and the claim screen you built at 3f), so nothing it needs exists until the solution runs, and the solution it reads is the pinned one. And it ships **beside** the solution with its own publish and deploy, exactly as the **Coded Action App** does. A change to a chart must never cost a redeploy of the case.

??? quote "PDD §11: the five views, verbatim"
    [Open §11 in the full document ↗](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#11-reporting-and-monitoring-requirements)

    --8<-- "seeds/PDD.md:908:916"

## Decided for us

`6-process-app/layout.md` fixes the three screens and what each may draw on; the record is the single source of the claim, and the case adds only each stage's status and SLA. A decision goes through the gate task, never the record, so there is one writer and one audit trail. The visuals are yours: [taste is still a requirement you have to state](../build/6-build-the-review-screens.md#decided-for-us).

## The prompt

````markdown title="Prompt — block 6 · Process App"
--8<-- "seeds/6-process-app/prompt.md"
````

Steps:

- [x] Write a short design in the block's folder **before building**: each screen, its data source, and how status words become labels a handler reads
- [x] Re-use the claim screen from the review app (one claim view, two apps), with decision controls only while a gate task is open for that claim
- [x] Build against your own records; serve locally and prove the dashboard's counts match the records before the first publish
- [x] Publish and deploy the app; leave a fresh claim waiting at each gate for your checks

## Your checks, on the deployed URL

The agent proves the arithmetic without a browser: it runs the app's own aggregation over the rows the CLI read and diffs the two against an independent count. That reconciliation is a gate, and [every gate is a floor](../verify/index.md#testing-a-long-running-process). What the agent cannot do is sign in; a signed-in browser is a human's. So four checks are yours, and they close the block. The agent hands over the deployed URL and the reconciliation it expects you to see, and waits; if someone else checks for you, book them for the end of the block:

| Check                                                                                                  | What you should see                                                                                                                                                                                                                                  |
| ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Open the URL `deploy` printed, from your seat folder, signed in                                        | The dashboard renders on your own records. Its tiles equal the reconciliation the agent wrote: run its check and compare, or count by status with `uip df records list`                                                                             |
| Search one claim three ways (by claim id, by policy number, by claimant name), then once by nonsense | Each search finds it and says *how many of how many*; the nonsense search names what it looked for instead of a blank table                                                                                                                          |
| Open a settled claim, a refused claim and one still in flight                                          | The Action App's screen, unchanged; stages never entered marked as not reached; decision controls present **only** on the in-flight claim whose gate is open, with a link to the same task in Action Center beside them                              |
| Complete a gate task from the claim page: outcome, reason, submit                                      | `uip tasks get <id>` says `Completed`; the record carries the decision and the claim has moved on; *awaiting a human* drops by one on refresh                                                                                                        |

The agent left a fresh claim waiting at each gate for exactly this. Decide them from the app, not from the CLI: a task completed from the command line proves nothing about the screen.

=== "Dashboard"

    ![The portfolio dashboard: four tiles — in flight, awaiting a human, closed today, near the claim deadline — a straight-through meter and a time-to-decision meter with their distributions, amounts claimed per currency with no total row, and ranked bars for the six perils and the six countries](1-build-the-process-app.images/dashboard-portfolio-W.png){ .screenshot width="900" }

=== "Claims"

    ![The claims list: one search box over claim id, policy number and claimant, status and stage filters, a waiting-on-a-person toggle with the count of how many of how many, one row per claim with its amount in its own currency, and an Awaiting review mark on the claim whose gate task is open](1-build-the-process-app.images/claims-list-search-W.png){ .screenshot width="900" }

=== "One claim"

    ![One claim in full on the Action App's own screen — header, stage strip, the four cards — with the claim review gate open, so the two outcomes and the required reason are live and the same task is linked in Action Center](1-build-the-process-app.images/claim-page-decision-W.png){ .screenshot width="900" }

Read the screens the way a team lead would:

- **Every figure says where it came from or which rule it used.** The time-to-decision card says which calendar it counted; the currency card says why there is no total row. A figure with no source is a guess dressed as a number.
- **Who decided comes from the gate conditions, not the decision words.** The case's convergence write fills the decision columns on every claim, human or not. A gate counts as opened when the case's own condition opened it (a failed screening check, the review flag on the record), and the gates opened must equal the tasks ever raised. Ask your agent for that cross-check.
- **Where the case would have added something, the screen says so.** A scope not granted means the figure is computed from the record and the card says what is missing, never a blank panel and never sample data standing in for a failed call.

## What you learn about driving the agent

- **Three sources, and what each can say.** The record: business fields and the analysis payloads, everything a portfolio can count, filter and drill into. The case: each stage's status and SLA, which the record cannot know. The tasks: who is waiting, at which gate, since when. Every figure on the screen has exactly one of these behind it; make the agent name it.
- **Completing a task replaces its payload.** Every writer replaces the whole payload, so the outcome, the outputs *and* the three identifiers go back together, because a completed task must still know its claim. Here it decides what the app sends.

If something goes wrong, your agent reads `6-process-app/cookbook.md`.
