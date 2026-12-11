# Read the PDD

The seed's `PDD.md` is a signed, versioned Process Definition Document: fifteen sections describing how a property claim is handled, written by the business user and business analyst for whoever designs the solution. It is synthetic, but internally consistent and complete: **every figure in it is a real oracle your build will be tested against.**

You have the document in your cloned seed; every **§ link on this page opens the same document on GitHub** at that exact section, so you can jump back and forth without leaving the course.

## Why it names no product

Search it and you will not find a **UiPath Agent**, a **Maestro Case**, a **Data Fabric Entity** or any other product name. That is deliberate, and it is what makes block 1 a design exercise rather than a transcription. The **PDD says what the business does** and which decisions need judgement; *your design* decides what becomes an Agent, what becomes an expression, and what is already deployed and merely bound.

The column that drives your architecture more than any other is **decision nature** in the step table ([§5.3](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#53-detailed-step-table)): every step is marked *rule-expressible* (the rule can be written down and applied the same way every time) or *judgement* (something is being weighed, and what is weighed is named).

??? quote "PDD §5.3, Stage 2: five checks"
    [Open §5.3 in the full document ↗](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#53-detailed-step-table) 

    --8<-- "seeds/PDD.md:383:394"

## The tour: where the detail lives

| Section | What it holds | When |
|---|---|---|
| [§1–§2](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#1-purpose-and-business-case) | Purpose, success criteria, scope, assumptions | now |
| [§3](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#3-personas-and-responsibilities) | The five personas and what each must see | review screens |
| [§4](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#4-as-is-process) | The as-is process and its pain points | context |
| [§5.3](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#53-detailed-step-table) | Every step, its actor, its **decision nature** | now, and every design review |
| [§5.4–§5.5](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#54-control-flow-structure) | Control flow; lifecycle stages and SLAs | the case block |
| [§5.6](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#56-documents-and-unstructured-input) | The three documents | extraction |
| [§5.7](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#57-human-decision-and-approval-points) | The two human touchpoints | now, and the app blocks |
| [§7](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#7-business-rules) | The business rules, BR-01 onwards, by family | the agents block, by rule id |
| [§7.9](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#79-what-is-not-a-finding) | *What is not a finding*: what keeps clean claims clean | half the job; read it twice |
| [§8–§10](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#8-exceptions-and-error-handling) | Exceptions, integrations, compliance | reference |
| [§11](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#11-reporting-and-monitoring-requirements) | What the claims team lead must see | the process app |
| [§13](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#13-test-data-and-canonical-examples) | The canonical example and what can be planted | §13.2 now, §13.1 at verify |
| [§14](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#14-out-of-scope-for-automation) | Out of scope: never in your inventory | design review |

## How to read it today

- **Read now:** §1–§2, the [§5.1 narrative](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#51-to-be-narrative) and [§5.2 map](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#52-to-be-process-map), §5.7, §13.2. Twenty minutes, and you know the process.
- **Reference later:** §7 rule by rule during the build (your agent will cite rule ids like `BR-24`); §5.4 and §5.5 at the case block; §13.1 at verify.
- **Mind the vocabulary.** The [glossary](https://github.com/uipath-practice/PropertyClaimsSeeds/blob/main/PDD.md#glossary-and-operational-vocabulary) at the top fixes the business's exact words: ***claim***, never *case* or *ticket*; ***assessor report***, never *survey*. Synonym drift in a design turns into wrong stage and outcome names downstream, so the same discipline applies to everything you and your agent write.

??? quote "See it in the original: the glossary and the verbatim labels"
    --8<-- "seeds/PDD.md:68:88"

!!! tip "When documents disagree, that's a finding"
    The seed also ships `contracts/`: pinned technical interfaces that keep every solution inside a testable frame. If the PDD and a contract ever seem to disagree, the contract wins for anything at a component boundary, and the disagreement is worth logging. You'll meet this again at the design gate.
