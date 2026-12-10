# Get the Seed

The seed is one public repository holding everything the exercise gives you: the requirements, the environment reference, the contracts, and one prompt per block. Every path in it is relative to its root, so the folder you create now is where the whole day happens.

## Clone it

```bash
git clone https://github.com/uipath-practice/PropertyClaimsSeeds.git ClaimCase-<seat>
cd ClaimCase-<seat>
```

Name the folder for your seat. If you cannot use git:

```bash
curl -L https://github.com/uipath-practice/PropertyClaimsSeeds/archive/refs/heads/main.zip -o seed.zip
unzip seed.zip 
mv PropertyClaimsSeeds-main ClaimCase-<seat>
```

Prefer the clone. With git, `git status` answers *what did I build* and `git diff` answers *what did I change*, so you write up your build from evidence rather than from memory.

## What's inside

| Path                    | What it is                                                                                                                       |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `README.md`             | The front door: the block sequence and how to work it                                                                            |
| `PDD.md`                | The **business requirements**: the document the whole build works from                                                           |
| `CONFIG.md`             | The **environment** reference card: tenant, names, what already exists                                                           |
| `PROGRESS.md`           | A skeleton your build fills in: **the memory between blocks**                                                                    |
| `contracts/`            | The pinned interfaces: the claim record schema, the component list, the review-task shape, the provided automations              |
| `method/`               | The delivery method the blocks follow, and the PDD and SDD guides: reference only, not used during the build.                    |
| `known-issues/`         | Platform behaviours worth knowing; they save your agent time.                                                                    |
| `1-design/` … `6-process-app/` | One folder per block: `prompt.md` (what you ask for), `cookbook.md` (how it is built here: the commands, checks and traps your agent reads before it starts), and sometimes a gate script or a helper (`4-verify/agent_inputs.py` fetches the inputs the case sent an agent). |
| `log-finding.py`        | How build findings get logged                                                                                                    |

## Provided vs. built

Your Orchestrator seat folder comes with a few dependencies: mechanical RPA automations, storage buckets and a reusable IXP project for claims. The tenant also exposes shared resources. Bind those rather than building your own, so your time goes into the parts that need thinking, not basic scripts.

## Register your build

Your trainer gives you a seat name. Use it for the folder you cloned (`ClaimCase-<seat>`), then, from inside that folder and before your first prompt, tell the build who is building it:

```bash
python3 log-finding.py --identify "<your agent>" "<your model>" --effort "<your effort tier>"
```

For example `--identify "Claude Code" "Opus 5.5" --effort medium`. The seat comes from the folder name; agent, model and effort are the three things the script cannot detect. They are stamped on every finding your build logs, so results from different agents and models can be compared. Run it once: *identity recorded* echoes the seat back, so check it is yours. Not sure of a value? Write `unknown`.

## What you will produce

- `sdd.md` and `tasks.md`: the plan (block 1 & 2)
- `Build/ClaimCase-<seat>/`: the solution, holding the Maestro case and the seven Agents
- `Build/claim-review-<seat>/`: the standalone Coded Action App
- `Build/property-claims-<seat>/`: the process app (block 6)
- a filled `PROGRESS.md`, your logged findings, and at the end the operator's `runbook.md`

## Pre-flight

- [ ] `uip login status`: right tenant, right folder; build the habit now
- [ ] `uip --version`: the CLI and each tool update themselves on their first use each day, so the version you ran can change between blocks. Note it at each block start.
- [ ] `python3 log-finding.py --identify`: done once, as in *Register your build* above; it also records your CLI version, so results are diagnosable
- [ ] Open `README.md` in the seed and read "The sequence"; it takes five minutes and explains the whole day
