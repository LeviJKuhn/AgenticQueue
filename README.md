# Agentic Queue

A work queue for coding agents. Each task is a Markdown note that moves from design to a tested, reviewable pull request without anyone watching, and nothing merges until a person signs off.

This repo is the queue's **vault**: an [Obsidian](https://obsidian.md) folder that holds the work items, the notes about each project, and the design. The program that runs the queue lives in its own repo, [AgenticQueueRunner](https://github.com/LeviJKuhn/AgenticQueueRunner).

> **Status: in progress.** The vault is set up and the design is written. The runner isn't built yet, so nothing described under "How it works" runs on its own today. The first version will only build and test an item and open its pull request; the other stages come after it. Progress is tracked in the [setup checklist](Setup/Agentic%20Queue%20Setup%20Checklist.md).

## How it works

```mermaid
flowchart LR
    Filed -->|person ticks ready| Queued
    Queued --> Active
    Active -->|ready for review, or blocked| ForYou[For You]
    ForYou -->|changes requested| Active
    ForYou -->|signed off and merged, or dropped| Completed
```

1. **A person writes a work item** and ticks `ready`.
2. **The runner picks the next item** by priority and dependencies. This is ordinary, tested code, not a model's decision.
3. **Agents work through the stages:** design, design review, build, code review, fixes, and a short attempt to break the result.
4. **A gate checks the code stages.** The runner builds the project and runs its tests and linting itself, so passing doesn't depend on an agent's word.
5. **The item lands in `For You`** with a summary, a demo and a draft pull request.
6. **A person decides:** sign off, ask for changes, or drop it. Signed-off work merges once CI passes.

An item that gets stuck goes to `For You` with the reason, and the queue moves on to the next one.

## Design choices

- **Notes are the interface.** Work is tracked in plain Markdown on one always-on desktop, where the agents run and a person reviews. Git keeps the history and a backup.
- **Every property has one owner.** The person and the runner each change only their own properties, so they don't overwrite each other.
- **Not tied to a language.** A note for each project says how to build, test and demo it, so adding a project needs no change to the runner.
- **Agents can't push.** Only the runner pushes, only to its own branches, and only after a secret scan.
- **Limits on everything.** Attempts, turns and time are capped, so nothing can loop all night.

The reasoning, and the options that were turned down, are in the [design document](Setup/Agentic%20Queue%20Overview%20Brainstorming.md).

## What's in here

| Path | Contents |
|---|---|
| `Filed`, `Queued`, `Active`, `For You`, `Completed` | Work items, by where they are in the process |
| [`Dashboard.md`](Dashboard.md) | Live tables of the queue (these only show up in Obsidian) |
| [`Repos`](Repos) | One note per project the queue can work on |
| [`Templates`](Templates) | Starting points for work items and project notes |
| `FileClasses` | The allowed values behind the dropdowns |
| [`Queue settings.md`](Queue%20settings.md) | The switch that pauses the whole queue |
| `Queue Report`, `Checkups` | Morning reports, and notes from the queue's checks on itself |
| [`Setup`](Setup) | The design document and setup notes |

The first project is [my personal website](https://github.com/LeviJKuhn/LeviJKuhn.github.io).

## Built with

Obsidian, with the Dataview, Git, Metadata Menu, Plugin Update Tracker, QuickAdd and Tasks community plugins. Their code is in `.obsidian/plugins` and belongs to their authors. The runner is planned in TypeScript, using Claude Code for the agents.
