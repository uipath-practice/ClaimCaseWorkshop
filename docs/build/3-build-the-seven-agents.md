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
- **PDF documents reach an Agent as job attachments, never as extracted text.** A policy's meaning lives in clause wording that flattening loses. Agents carry the built-in document reader for exactly this reason. 
- **Field order is part of the prompt.** A model writes its output in order, so the fields that constrain a verdict come before the verdict. Rewording rarely fixes an agent that stops at the first rule; moving the constraining field first does.
- **Never end in an error.** An agent that cannot read an input still returns every field, with `-1` for a figure it could not read, so the claim reaches a person instead of faulting the case.
- **Text a person reads is plain.** Reasons and letters carry no field names, no JSON and no em dashes, and amounts carry thousands separators.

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
