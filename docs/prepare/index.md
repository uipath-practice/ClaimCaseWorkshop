# Prepare

You are about to build an enterprise-grade claims solution in a day, with a coding agent doing the heavy lifting. This section clears everything that would otherwise compete for your attention once the build starts.

## The exercise at a glance

An insurance company receives property claim documents: a claim form, a policy, an assessor's report. 

**Today** a team screens them, validates the assessment, calculates settlements and writes to claimants, slowly and a little differently every time. **You automate the whole path**: a claim with nothing wrong settles untouched, and a claim with a problem stops in front of the right person, with everything they need on one screen. 

You direct, the agent builds, and a gate checks every block. The **goal** is not this particular solution but leaving this workshop able to build the next one, for your own process, at your own company.

## Audience

Technical, level 300. You should be comfortable in a terminal and have driven a coding agent at least once before. UiPath product experience helps, and some is assumed: not every product is explained when the build reaches it.

## Coding agents

Bring the agent you already use; as the official guidance puts it, "the right choice is usually the agent you already use day to day" ([choosing your agent](https://docs.uipath.com/coding-agents/standalone/latest/user-guide/choosing-your-agent)). The prompts in this exercise were tested on Claude Code, Codex and OpenCode. Other agents should work too, perhaps with a couple of extra steps your coding agent can help you with.

## Your seat

A seat is your own folder in the training tenant. It arrives with the shared infrastructure already in place, and you never build any of it:

| Already there                      | What it does                                                                                                        |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Six pre-deployed automations       | A claim retriever/generator, plus some existing RPA automations that move documents and payloads, send emails, etc. |
| A shared **IXP** project           | The document-extraction model, published and pinned                                                                 |
| A shared External App registration | The identity your review screens sign in through to read data for the web UI                                        |

What you build on top: the claim record, the seven Agents, the Maestro case, the Action App, and the process app.

??? info "Using your own environment to build the Property Insurance Claims solution"
    You can build the same solution in your own organisation and tenant instead of ours. The [own-environment pack](../assets/downloads/claimcase-own-environment-2026-12-09.zip) holds the six dependency packages, scripts that prepare the tenant layer and a seat the way we do, an inventory of everything both consist of, and a short checklist; you create and label your own IXP project from generator samples. The tenant needs Orchestrator, Data Fabric, Integration Service, Maestro, Action Center, IXP, Agents and Apps, with Agent Units for several hundred Agent runs per build, AI Units and a serverless runtime budget, and you need org-admin rights. The pack was written against our hosted tenant and has not been tested elsewhere. Expect to solve a few things with your coding agent, and tell us what was missing.

## Prerequisites

- [ ] A laptop you have admin rights on
- [ ] Node.js LTS and `npm`
- [ ] Python 3 
- [ ] `git`
- [ ] A coding agent installed and signed in 
- [ ] An account on the training tenant, **{{ training_tenant }}**, at [{{ training_url }}]({{ training_url }})

## In this section

| Step | What it covers |
|---|---|
| [1. Prepare Your Tools](1-prepare-your-tools.md) | Check the `uip` CLI, sign-in and skills; install what's missing |
| [2. How the Workshop Runs](2-how-the-workshop-runs.md) | The rhythm you'll follow all day: blocks, gates, context, findings |
| [3. Get the Seed](3-get-the-seed.md) | Clone the exercise, see what's inside, run the pre-flight checks |
