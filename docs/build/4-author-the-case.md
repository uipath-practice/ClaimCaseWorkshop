# Author the Case (Block 3d)

The **Maestro Case Plan** binds everything you have built into one lifecycle, and this block deliberately stops at *authored and validated*, never run. The split matters: a plan that will not validate is a **design** problem; a plan that validates and then misbehaves is a **binding** problem. Kept apart, each is debugged where it lives. Merged, the second gets debugged through redeploy cycles at several minutes each.

*The Work That Remains* describes exactly this shape, with an insurance claim as its own example: the **case** owns the lifecycle (opened, investigating, decided, closed); the stable stretches inside a stage run as declared **workflow** on rails, exact and tokenless; and where a stretch needs judgement, an agent takes one well-defined **goal** and finds the path at runtime. The three nest, and you are building all three at once.

## First: register the Action App

The case is generated, not written: the plan comes from `sdd.md`, and every fix to what the generator emits lives in one script, so a single command rebuilds the plan whenever the design moves. The case skill now prefers authoring the plan as TypeScript; on this exercise that route cannot yet write the claim record in your seat folder, so the seed's cookbook names the generator to use and says why.

The two human gates are action tasks bound to the app's **known contract**. So the app is registered *now*: standalone, beside the solution, **an empty page plus its schema**. That is enough for the case to wire both gateways and prove every route from the command line; the screens replace the empty page at 3f and the case is never touched again.

The App contract is settled once and not revisited, because changing it after the case binds **breaks the bindings at both gateways**. And the app build is a natural piece to delegate to a sub-agent: one contract file defines its entire I/O, and nothing about it needs this block's context.

## The prompt

````markdown title="Prompt — block 3d · The case"
--8<-- "seeds/3d-case/prompt.md"
````

Steps:

- [x] Scaffold and deploy the Coded Action App `claim-review-<seat>` (beside the solution, stand-alone)
- [x] Generate the case plan from `sdd.md` with the generator the cookbook names, and close what it leaves open
- [x] Put every fix to the generated plan in one regeneration script; nothing is edited by hand
- [x] Fix the shapes `check_caseplan.py` names
- [x] Validate: `uip maestro case validate --strict --sdd sdd.md` + `check_caseplan.py`
- [x] Upload the solution to Studio Web
- [x] Update `PROGRESS.md`

## What the agent will review

- **The agent validates two outcomes at each gate.** Two gates × two answers = the four routes the next block proves.
- **A gate opens because something needs a person, never as a formality.** A clean claim raises no task at all, and the happy path still records, explicitly, that it was decided automatically.
- **Fail towards the human.** Unset, empty and false must all *open* a gate. A condition that quietly closes one on missing data is the most expensive kind of correct-looking plan.

!!! note "When the task is larger than the context"
    This is the largest build in the workshop, so context size matters more than ever. Models differ in window size and in how they behave as the window fills: some compensate for smaller windows remarkably well. Four habits fit a large task into any window:
    
	- write as you go (compaction preserves only what is already written) 
    - names and keys into `PROGRESS.md` the moment they exist (post-compact can read it)
    - self-contained pieces delegated to a subagent (the app, in this block) 
    - clear and resume from files
    
    There will always be tasks larger than the largest context of the day; the craft is working so the limit doesn't matter.

## The gates

```bash
uip maestro case validate <path-to>/caseplan.case --strict --sdd sdd.md
python3 3d-case/check_caseplan.py <path-to>/caseplan.case
```

The **strict profile** compares the plan against your own `sdd.md` and refuses a plain `Valid`. The shipped checker then catches shapes the validator passes and the runtime rejects, so it runs after every regeneration. Run the script as it ships: reimplementing its rules is not the gate.

The validator's errors are runtime failures spelled out in advance: a gate you route around does not go away; it fails later, at several minutes per deploy cycle.

## Proof

**The diagram is a deliverable.** A case plan a business user cannot follow is a case plan nobody signs. Open it in **Studio Web** and read it as they would.

This check is yours: the agent validates the plan's files but never sees the canvas, so it hands you the designer link at the end of the block. Look before 3e deploys it, because a stage in the wrong place on the canvas is cheap to move now and confusing in every run trace after.

| Look for | Why |
|---|---|
| The decision path reads left to right, Intake to Approved | A reviewer follows a claim the way the PDD tells it |
| Denied sits below Approved on the right; Missing details below Intake; Awaiting inspection below Eligibility screening | The side lanes sit next to the stage they leave from, so an exit reads as a branch, not a jump |
| Nothing overlaps, every stage has a readable name | Overlapping stages hide a lane, and a hidden lane is a route nobody reviews |
| Every gate stage shows its review task | A gate with no visible task is the shape that later raises nothing |

Four case plans came from four different models and one PDD. The stages and gates the process requires are in every one of them, and everything else differs. The first tab is what they were all asked for: the seed cookbook's own mock of the diagram.

=== "The spec"

    From `3d-case/cookbook.md`, the picture every model laid its stages against:

    ```text
    --8<-- "seeds/3d-case/cookbook.md:80:88"
    ```

=== "Sonnet 5"

    ![The case diagram in Studio Web, as designed and built by Sonnet 5](4-author-the-case.images/case-plan-sonnet-5-W.png){ .screenshot width="900" }

=== "Opus 5"

    ![The case diagram in Studio Web, as designed and built by Opus 5](4-author-the-case.images/case-plan-opus-5-W.png){ .screenshot width="900" }

=== "GPT-5.5"

    ![The case diagram in Studio Web, as designed and built by GPT-5.5](4-author-the-case.images/case-plan-gpt-5-5-W.png){ .screenshot width="900" }

=== "GPT-5.6 Terra"

    ![The case diagram in Studio Web, as designed and built by GPT-5.6 Terra](4-author-the-case.images/case-plan-gpt-5-6-terra-W.png){ .screenshot width="900" }

The design was each model's own: the PDD names no products and no stages, so the shape is a decision, not a transcription. What makes all four *compatible* solutions is the pinned contracts underneath; what makes them different is everything the contracts deliberately leave to the designer. You'll see the same effect on the app screens at 3f.
