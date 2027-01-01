
A summary of the structures, decisions and reasoning behind a small-scale, single-threaded agentic work queue: one always-on machine takes work items from design to a reviewable packet, unattended, and a human signs off before anything merges.

 The desktop is the only device that works on the queue, and a smaller first version (the MVP) comes before everything else. This document describes the full design; [[#Phased rollout]] says what comes when.

# Goals and constraints

**Goals**
- A single queue that takes an item from idea to merge-ready: design, design review, build with unit tests, code review, cheap validation, a small "break it" pass, and a review packet with a demo video.
- Make as much progress as possible overnight and during the day without anyone watching it.
- Work in any language: web (JS/TS/HTML/CSS), C++, Python, databases, C#, Java, scripting.
- Double as a portfolio project: a public repo that shows agentic software development, with real measured results to talk about in interviews.

**Constraints**
- **Hardware:** a modest, always-on 16 GB desktop running Windows. It's the only device that works on the queue: writing work items, running the agents and reviewing all happen there.
- **Budget:** the entry-level paid Claude plan, with no API account. Usage limits reset every few hours, there's a weekly cap, and personal use of Claude shares that cap.
- **Effort:** the operator wants to delegate, not babysit. There's no approval step in the middle of the pipeline.

# The ideas in brief

1. **One pipeline lane plus a small merge lane**, with one shared lock on heavy jobs so the machine never runs two builds at once.
2. **Work items are Obsidian notes that move between folders.** The runner moves them; the human only ticks properties.
3. **Not tied to a language.** A per-repo note says how to build, test, lint, audit and demo that repo.
4. **Sonnet writes, Haiku reads and summarizes, and Opus isn't used.** Everything runs on the subscription plan.
5. **Every code stage ends with a gate that costs no tokens.** The runner builds the project and runs the tests and cheap checks; anything red goes to a fix stage with the log.
6. **Every item gets a demo** (a video for web items, terminal output for the rest), produced without an agent session driving or reviewing it.
7. **Priority and dependencies.** An item waits for its dependencies to merge, and the queue does other work meanwhile.
8. **It runs unattended and checks on itself.** Rules in code fix common jams for free, and a model-driven checkup runs only when those rules can't sort something out.
9. **The queue builds itself.** Once the merge lane works, later phases of the runner go through the queue as ordinary work items.

# Main structures

## 1. Machine and environment

- **The always-on desktop runs everything, on Windows:** Node/TypeScript, Git for Windows and Claude Code. Task Scheduler starts the runner every 5 minutes, and worktrees live on the local drive.
- **Linux work runs in Docker Desktop (WSL2 backend), from phase 1.5, right after the MVP.** The first project runs directly on Windows, so the MVP doesn't need Docker. A repo that names a Docker image runs its gate in a container. Without an image, its commands run directly on Windows.
  - The worktree is mounted into the container, and build output goes to a named volume, because building straight onto a mounted Windows folder is slow.
  - WSL memory is capped (for example 8 GB in `.wslconfig`) so a container build can't starve Windows.
- **Why Windows rather than a runner inside WSL:** the queue stays where Claude Code and the tooling already work, and containers still give real Linux and Docker experience.
- **Why only one device:** syncing the vault between two devices means merging, conflict rules and timing problems that are hard to reproduce. None of that is needed to prove the queue works, so a second device waits until phase 8. Until then, remote access to the desktop covers being away from it.
- **A slow machine makes stages longer, not more expensive.** Waiting on a build costs no tokens; it just means fewer items per night.

## 2. Work item lifecycle (folders)

`Filed` → (human ticks `ready`) → `Queued` → `Active` → `For You` → (signed off and merged) → `Completed/YYYY/MM`

| Folder | Meaning |
|---|---|
| `Filed` | Made from a template, repo chosen. Nothing happens until `ready` is ticked. |
| `Queued` | Ready, and waiting for its turn or for a dependency. |
| `Active` | A stage is running, or the item is between stages. |
| `For You` | The packet is ready, or the item is blocked. The human signs off or asks for changes. |
| `Completed/YYYY/MM` | Merged or dropped. |

**Properties:** `repo`, `status`, `ready`, `stage`, `priority`, `depends_on`, `waiting`, `blocked_reason`, `paused`, `signed_off`, `changes_requested`, `dropped`, `branch`, `pr`, `attempts`, `created`. Allowed values and owners are in [[#Property reference]].

**Paused and blocked are different.** `paused` is set only by the human and means "don't work on this right now". `status: blocked` with `blocked_reason` is set by the runner, watchdog or checkup and means the item hit a problem and needs the human; the item moves to `For You`.

**One vault, on the desktop.** The runner edits the notes as plain files and never runs git in the vault. Obsidian Git is the only thing that commits it, and GitHub is a backup, so there's nothing to merge. The queue runs with Obsidian closed; only the backup waits until it's open.
- **Why you and the runner don't collide:** ownership of properties is split. The runner writes only `status`, `stage`, `waiting`, `blocked_reason`, `attempts`, `branch` and `pr`; the human writes only `repo`, `depends_on`, `ready`, `signed_off`, `changes_requested`, `dropped`, `paused` and `priority`. The runner also skips a note that changed in the last 30 seconds, and re-reads a note right before writing it.
- Videos are recorded small (WebM, 720p, a few MB). If the repo grows past about 1 GB, old videos move to Git LFS or get pruned.

### Property reference

#### Allowed values

Written exactly as shown, including capitals and underscores.

| `status` | Folder | Meaning |
|---|---|---|
| `filed` | `Filed` | Made from the template; `ready` isn't ticked yet. |
| `queued` | `Queued` | Waiting for its turn or for a dependency (see `waiting`). |
| `active` | `Active` | A stage is running, or the item is between stages. |
| `for_you` | `For You` | The packet is ready for sign-off, or the item is signed off and merging. |
| `blocked` | `For You` | Hit a problem; see `blocked_reason`. |
| `merged` | `Completed/YYYY/MM` | Merged. |
| `dropped` | `Completed/YYYY/MM` | Closed without merging. |

| `stage` | Stage in the table under [[#Stages]] |
|---|---|
| (empty) | Not started |
| `design` | 1. Design |
| `design_review` | 2. Design review |
| `build` | 3. Build |
| `gate` | 4. Gate, including 7. Cheap validation |
| `code_review` | 5. Code review |
| `fix` | 6. Fix |
| `break_it` | 8. Mini break it |
| `packet` | 9. Packet |
| `signoff` | 10. Sign-off |
| `revise` | After `changes_requested` at sign-off |
| `merge` | 11. Merge |

- `priority`: `1 Urgent`, `2 High`, `3 Normal`, `4 Low`
- `kind` (repo notes): `web`, `cli`, `library`, `database`

#### Who owns each property

Only the owner changes a property. The template sets the starting values.

| Where | Owner | Properties |
|---|---|---|
| Work item | Human | `repo`, `ready`, `priority`, `depends_on`, `signed_off`, `changes_requested`, `dropped`, `paused` |
| Work item | Runner | `status`, `stage`, `waiting`, `blocked_reason`, `attempts`, `branch`, `pr` |
| Work item | Nobody, after it's created | `created` |
| Repo note | Human; the runner only reads it | `folder`, `main_branch`, `kind`, `image`, `services`, `setup`, `build`, `test`, `lint`, `audit`, `demo` |
| `Queue settings.md` | Human; the runner only reads it | `queue_paused` |

- When the human ticks `dropped`, the runner sets `status: dropped`.
- When the watchdog or a checkup stops an item, it sets `status: blocked` and `blocked_reason`, never `paused`.

## 3. Two lanes and one heavy-job lock

- **Pipeline lane:** takes one item at a time from design to `For You`.
- **Merge lane:** merges signed-off items alongside the pipeline.
- **The heavy-job lock** covers builds, test runs, containers and recordings. Both lanes share it.

**Reasoning**
- A merge is mostly mechanical (rebase, gate, push, wait for CI) and needs a model only when a rebase conflicts. It adds little usage, and it shouldn't have to wait behind a long build.
- What 16 GB can't handle is two builds or two test runs at once, not two Claude sessions. So the lock goes on heavy work, not on sessions.

**Options considered**
1. **Two lanes and one lock: chosen.** Merges keep moving and the machine never builds twice at once.
2. One lane, merges first: no concurrency to get wrong, but a merge can wait out a whole stage.
3. Two lanes, no lock: the fastest, but two container builds at once risk running out of memory.

## 4. The runner

One TypeScript program, started every 5 minutes. In the MVP it has one lane, one stage (build) and no watchdog. In the full design, each run:
1. Runs the watchdog's checks if 30 minutes have passed.
2. For each idle lane, picks the next item: the pipeline by priority and dependencies, the merge lane by sign-off order.
3. Starts the item's next stage: `claude -p` with the stage's prompt file, `--model` and `--max-turns`, in the item's worktree. A small wrapper writes `end.json` when the session exits.
4. For a stage that has ended, reads its `result.json`, runs the gate, and moves the item forward, back, or to blocked with the reason.

**Why a wrapper and a polling runner:** a run never waits on a session, and a crashed run loses nothing.

**Why scheduling decisions are made in code, not by a model:** a model-based dispatcher costs very little per run, but it runs constantly, and in a comparable workflow it added up to one of the largest cumulative costs. With one pipeline there's little to decide, so a deterministic function does it for free.

## 5. Repo notes: what makes the queue language-agnostic

Each repo has a note in `Repos` with:
- `folder`, `main_branch`;
- `kind`: `web`, `cli`, `library` or `database`, which picks the demo type and the break-it checklist;
- `image`: a Docker image from a `Dockerfile` in the repo (or none, to run on Windows);
- `services`: containers the tests need, such as `postgres:16`;
- commands: `setup`, `build`, `test`, `lint`, `audit`, `demo`.

**Why:** a new project is a new repo note, with no change to the runner or the prompts.

## 6. `queue gate`

One shared command. It takes the heavy-job lock, starts any services, runs the repo note's commands (in the image or on Windows) and prints the counts.
- The build and fix stages call it themselves before they finish, but **only the runner's run, from a clean checkout, counts.**
- **Why:** verification is deterministic and free, so it can't be talked around by a model's judgment.

**New packages** go through a second command, `queue add <package>`, because sessions can't run `npm install` themselves.
- It installs with scripts turned off, refuses very new or rarely downloaded packages, and records what it added. The gate fails on any package change it didn't make.
- New packages are listed at the top of the PR, and merging it approves them.
- If a package is refused, the item is blocked straight away with the package's name, and the queue moves on.
- **Why:** agents can add what they need while the human is away, without running whatever they pick. In the MVP a new package's code still runs on the desktop during builds and tests. From phase 1.5, installs, builds and tests run in a container that can only see the worktree.

## 7. Git and GitHub

- Each item gets a worktree and a `claude/<item>` branch.
- **Sessions can't push.** The runner pushes only `claude/` branches and opens a draft PR when an item reaches `For You`.
- `main` is protected and changes only through PRs with passing GitHub Actions. The merge lane uses `gh pr merge --squash --auto`.
- **Why PRs:** CI re-runs the tests for free, diffs are readable from any machine, and it's how teams work, which matters for the portfolio. ~~A `push_branches: false` option keeps a repo local-only.~~

## 8. Safety rails

- **Permissions:** each repo's `.claude/settings.json` allows edits, `queue gate`, `queue add` and local git, and denies `git push`, `gh` and direct network installs. There's no `--dangerously-skip-permissions`.
- **Limits per item:** 3 attempts per stage, 2 fix rounds, `--max-turns` per stage, and a time limit per stage. Past any limit the item goes to `For You` as blocked, with the reason.
- **Public output:** the vault and all repos are public. The runner adds one shared rule file (`prompts/shared/public-output.md` in the runner repo) to every stage and checkup prompt: summarize logs, and never include secrets, personal details or full local paths. The vault's `CLAUDE.md` has the same rule for sessions opened in the vault.
- **Secret scan:** the runner runs `gitleaks` before every branch push, and stops the push if it finds something. The vault's pre-commit hook does the same for vault commits. Models can miss instructions, so this is the real safeguard for secrets.
- **Why:** nothing can loop all night, and nothing can reach `main` without human sign-off and green CI.

# Priority and dependencies

- **`priority`:** `1 Urgent`, `2 High`, `3 Normal` (default), `4 Low`.
- **`depends_on`:** links to other items, which can be in other repos.

**Picking order (pipeline)**
1. The item in progress keeps going, unless an Urgent item is waiting. Urgent takes the next stage, but a running session is never interrupted.
2. An item sent back with `changes_requested` counts as in progress, so it goes ahead of new items of the same priority.
3. Then by effective priority: an item inherits the highest priority of anything that depends on it.
4. Then the oldest queued.
5. `paused` items are skipped.

**Waiting on dependencies:** an item waits until its dependencies are merged. It stays in `Queued` with a `waiting:` reason, and the pipeline moves on, so one waiting item never stalls the night. The runner reports problems instead of guessing: missing links, a blocked dependency, or a cycle (both items go to blocked, naming the cycle).

**Why wait for the merge instead of stacking on unmerged branches:** stacking keeps chains moving, but every change to the base branch means another rebase and gate run, which is extra cost and churn. With a merge lane, dependencies merge soon after sign-off, and other items fill the gap. Stacking can come later if long chains turn out to be common.

**Testable by design:** the picking logic is a pure function (notes in, each lane's next item and stage or the reason it's waiting out), unit-tested for priority order, Urgent preemption, changes-requested precedence, inherited priority, waiting and paused skips, missing links, cycles, and merge ordering.

# Stages

| # | Stage | Who / model | Scope | Purpose |
|---|---|---|---|---|
| 1 | Design | Sonnet, medium | ~30 turns | Approach, files touched, unit tests to write, demo steps with expected results, a **Done when** list |
| 2 | Design review | Haiku | ~10 turns | Checks for missing cases, tests that don't test the change, and steps that can't be shown. One revise round at most. |
| 3 | Build | Sonnet, high | ~80 turns | Code, unit tests for every change, and the demo (a Playwright test with step captions, or a demo script). Runs the gate and commits. |
| 4 | Gate | Runner | no tokens | Build, type-check, lint, unit tests, demo. Counts go in the note; anything red goes to Fix. |
| 5 | Code review | Sonnet, medium | ~25 turns, fresh session | Findings only, each with file and line. Changes no code. |
| 6 | Fix | Sonnet, high | up to 2 rounds | Fixes findings and red gates, adding a test per bug |
| 7 | Cheap validation | Runner (in gate) | no tokens | Strict lint and type checks, package audit, sanitizers (C++), accessibility checks (web) |
| 8 | Mini break it | Sonnet, medium | ~35 turns | A fixed checklist per `kind`. Every finding must come with a **failing test**. One fix round. |
| 9 | Packet | Runner, then Haiku | ~10 turns | The runner records the demo and gathers counts and the diff. Haiku writes the summary text without looking at images. Draft PR opened. |
| 10 | Sign-off | Human | — | `signed_off` → merge lane; `changes_requested` → revise stage and a new packet; `dropped` closes it. |
| 11 | Merge | Merge lane | near-zero tokens | Rebase (a model session only on conflict), gate, push, auto-merge when CI is green. One fix round if CI goes red. |

**Reasoning behind the stage choices**
- **No design approval.** Waiting on a human would stall the queue overnight. The design appears in the packet instead, and the human's only step is sign-off.
- **Code review in a fresh session, findings only.** An independent reader catches more, and keeping review separate from fixing keeps each stage simple.
- **Code review on Sonnet instead of Opus.** For a similar number of tokens it costs roughly half, and on small projects the quality difference is unlikely to be worth it.
- **Break it is a "mini" version.** In the comparable workflow, open-ended break-it sessions were the most expensive stage per session and ran the most turns. A short fixed checklist at medium effort keeps the value at a fraction of the scope.
  - *Every kind:* empty, bad and boundary input, a very long value, an error path.
  - *Web:* double submit, unauthorized access, the empty state.
  - *Database:* duplicates and nulls, two concurrent writers.
  - *C/C++:* buffer edges, a sanitizer run on new code paths.
- **A failing test for every break-it finding.** It proves the finding is real, and it turns the fix into "make this test pass."
- **The gate replaces model judges wherever possible.** Builds, tests, linters and audits are free and deterministic.

# Model and cost strategy

- **Sonnet for stages that write code; Haiku for stages that read or summarize; no Opus.** Haiku's per-token price is a small fraction of Sonnet's (about a twentieth), with a surcharge once prompts pass a long-context threshold.
- **Haiku never fixes code.** It's fine for following written steps and summarizing, but weaker at noticing that something looks wrong and at repairing failures.
- **Everything stays on the plan; no API account** (look for cost-effective solutions before ones that cost money). The plan doesn't bill per token, but tokens consume its usage windows, so the API-equivalent cost estimates how many items fit in a window.
- **Batch mode was rejected:**
  - it's API-only, so it would mean paying where the plan costs nothing extra;
  - batches answer one request at a time, sometimes after a long delay, and code stages need dozens of dependent turns;
  - the only single-request stages (design review, packet text) are already nearly free on Haiku.
  - What the plan rewards is the same thing batch rewards, not being in a hurry, so heavy Sonnet stages run overnight.

**Where the cost goes per item (qualitative)**
- The **build** stage is the largest fixed cost per item.
- **Break it, fixes and design** are moderate. Mini break it is deliberately cut down from the most expensive stage in the comparable workflow.
- **Code review on Sonnet** is moderate, about half the Opus equivalent.
- **Design review and packet text on Haiku** are close to free.
- **Merge** is free unless a rebase conflicts.
- **Overall:** an item is estimated at about half the cost of one in the comparable, larger-scale workflow, and likely less on student-sized codebases. Large codebases make sessions read far more, and that drives cost up. **Phase 1 measures the real figure on this machine.**

# The demo video

**The problem:** in the comparable workflow, the walkthrough video was its own agent session and one of the more expensive stages. Recording costs nothing; the tokens went to writing the browser script, getting selectors right, fixing the app when steps failed, and reading every screenshot (roughly 1,400 tokens per 1280×800 image).

**Decision: every web item gets a video, and no agent drives it in a separate session or reviews it.**
1. The design stage writes the demo steps, each with what the screen should show.
2. The build stage turns them into a Playwright test with a caption per step, alongside the code it's writing anyway.
3. The runner builds the branch, starts it on a fresh database, and runs that test with video and per-step screenshots, at no token cost.
4. A failing step is just a failing test, and it goes to Fix.
5. Only the human looks at the screenshots. Haiku writes the packet text from the steps, captions and diff, without images.

**Why:** the video lets the reviewer see the feature as built without checking out, building and clicking through. Folding the script into the build stage adds only a few turns, far less than a dedicated walkthrough session.

**Non-web projects** (CLI, library, database) get a **terminal demo**: a short list of commands with their expected output, run by the runner, and optionally recorded to GIF or video with VHS (free, also available as a Docker image).

# Running unattended

1. **A blocked item never stops the queue.** It goes to `For You` with its reason, and the pipeline moves on.
2. **Usage limits are normal.** "Usage limit reached" doesn't count as an attempt. The runner notes when the limit resets and resumes after it.
3. ~~**A daily budget.** The runner adds up each session's `total_cost_usd` and stops starting stages past a configurable daily limit, so the queue can't use up a week's allowance in two nights and personal use keeps some headroom. `active_hours` can restrict the queue to nights and class times.~~
   **A pause switch.** No usage budget and no set hours: the queue runs whenever it isn't paused. The `queue_paused` checkbox in `Queue settings.md` turns it off and on, and takes effect on the runner's next run. "Pause queue" and "Resume queue" shortcuts that work right away come in phase 5. Pausing is a hard stop: the running session and its containers are stopped, it doesn't count as an attempt, and the stage restarts on resume.
4. **It survives a reboot.** The desktop never sleeps and signs in automatically, Docker starts at sign-in, and an interrupted stage counts as one attempt and starts again.
5. **A morning report** (in `Queue Report/`, no tokens): what reached `For You` or merged, what's blocked and why, what's waiting and on what, the usage spent, and links to any new checkup notes.
6. **The watchdog** (every 30 minutes, rules in code, no tokens). Each rule fixes the problem, blocks just the affected item, or, for machine-wide problems, pauses the queue:
   - a session past its time limit, or silent for 30 minutes → stop it and count an attempt;
   - the same failure 3 times → blocked, with the errors;
   - a lock held by a process that's gone → release it;
   - a broken worktree git state → block the item, with the reason;
   - Docker not answering, or low disk → pause the whole queue with the flag file in the runner's state folder, and report it. It never writes `queue_paused`, which the runner only reads;
   - nothing moved in 3 hours with work queued ~~and budget left~~ → start a checkup.
7. **The checkup** (Sonnet, on demand only, at most 4 a day). It reads the logs and the stuck items, then re-queues them or blocks them with a `blocked_reason`, or files an Urgent Fix item against the runner's own repo. It never sets `paused`, and it never edits the running runner: fixes go through the queue and need sign-off. Each checkup writes one short note, `Checkups/YYYY-MM-DD HHmm.md`, with the trigger, findings and actions. The runner deletes notes older than 30 days; they stay in git history.

**Why rules first and the checkup only on demand:** comparable agentic queues jam from time to time, so self-monitoring is needed. But a model checkup on a fixed schedule costs a meaningful amount per run, and run every 30 minutes it would exceed the whole daily usage several times over. Free rules catch the common jams; the model handles only what the rules don't cover.

# Portfolio angle

- **Build the runner personally, with Claude Code's help,** and be able to explain every part. The plan is a spec, not code to copy, and the public repo contains only original code, excluding obsidian plugins.
- **A public GitHub repo:** the runner, unit tests in GitHub Actions (picking function, gate parsing, watchdog rules, limit handling), a sample repo note per language, and a README with a diagram.
- **The queue builds itself:** later phases become work items on the runner's own repo. Their PRs and packets are the strongest demonstration.
- **A design decisions page:** each choice with what was given up, and the numbers behind it.
- **Measured results after a month:** items run, items that needed no fix round, bugs found by break it, jams fixed by the watchdog, usage per item. Real numbers from one's own queue are what make an interview discussion deep.

# Key decisions at a glance

| Decision         | Chosen                                                             | Reasoning                                                                                |
| ---------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| Where it runs    | Windows on an always-on desktop; Linux via Docker from phase 1.5   | The tooling already works there; Docker still gives Linux experience                     |
| Devices          | The desktop only; a second device in phase 8                       | No syncing, so no merge conflicts, and a sooner MVP                                      |
| First version    | Build and gate only, merged by hand on GitHub                      | Proves the whole path from start to finish before adding stages                          |
| Concurrency      | One pipeline lane, a merge lane, one heavy-job lock                | 16 GB can't take two builds; merges shouldn't wait behind builds                         |
| Work tracking    | Obsidian notes moving between folders, backed up with git          | Already-used tooling; property ownership split so the human and the runner don't collide |
| Language support | Per-repo notes, nothing language-specific in the runner            | New project = new note, no code change                                                   |
| Scheduling       | A pure, tested function in code                                    | A model dispatcher becomes costly through sheer run count                                |
| Models           | Sonnet writes, Haiku reads, no Opus                                | Cost; Haiku is weak at fixing                                                            |
| Billing          | Subscription plan only; batch mode rejected                        | Cost-effective options come first; batch doesn't fit multi-turn work                     |
| Verification     | Token-free gates over model judges                                 | Free and deterministic                                                                   |
| Demo             | Playwright test written in the build stage, recorded by the runner | A separate agent walkthrough was one of the pricier stages                               |
| Break it         | A fixed checklist, each finding a failing test                     | The full version was the costliest stage per session; tests prove findings               |
| Design approval  | None; sign-off at the end only                                     | Lets the queue progress unattended                                                       |
| Dependencies     | Wait for merge, don't stack branches                               | Avoids rebase and re-gate churn                                                          |
| Self-monitoring  | A rule-based watchdog; a model checkup only on demand              | Scheduled model checkups would far exceed the daily usage                                |
| Safety line      | Human sign-off, PRs, branch protection, no push from sessions      | Nothing reaches `main` unreviewed                                                        |

# Phased rollout

The steps are in [[Agentic Queue Setup Checklist]].

1. **The MVP, on the desktop only:** environment setup, one repo note, `queue gate` and `queue add`, the picking function with its tests, the build stage, usage-limit handling and the `queue_paused` checkbox. A finished item gets a draft PR and lands in `For You`; the human merges it on GitHub or ticks `dropped`. **Measure a real build session.**
   **1.5. Docker:** installs, builds and tests run in a container that can only see the worktree. It's the first feature after the MVP, and it replaces the desktop as the place where new packages run.
2. **Design, review and fix:** the design and design-review stages, code review plus fix (2-round limit), changes requested, Haiku packet text, and the morning report.
3. **Sign-off and the merge lane:** `signed_off` starts the merge; the heavy-job lock; rebase with a session only on conflict; auto-merge behind CI; dependents unblock on merge.
4. **The demo and the packet:** the Playwright or terminal demo written in build, recorded by the runner, and summarized by Haiku without images.
5. **The watchdog and the checkup:** the rules (each unit-tested), blocking stuck items, pausing the queue, the pause shortcuts, and an on-demand checkup capped per day, with its notes and their 30-day cleanup.
6. **Cheap validation, mini break it, and a second language:** services in the gate, audit and stricter checks, the break-it checklist, and a second repo of a different language and kind with no runner changes.
7. **The portfolio:** the queue has built its own later phases, and the design decisions page and a month of measured results are published.
8. **A second device, if it's still wanted:** the runner takes over committing the vault and syncs it through git, the human's version wins a conflict, and the watchdog reports conflicts.

# Reference: cheap checks by language (all free)

- **Python:** `ruff check`, `ruff format --check`, `mypy`/`pyright`, `pytest`, `pip-audit`
- **TS/JS:** `tsc --noEmit` (strict), `eslint`, `vitest`/`jest`, `npm audit`
- **Web (HTML/CSS):** Playwright, `@axe-core/playwright`, `html-validate`, `stylelint`
- **C++:** `-Wall -Wextra -Werror`, `clang-tidy`, `cppcheck`, unit tests (GoogleTest/Catch2 via CTest) rebuilt with ASan and UBSan. The sanitizer run is the cheapest real bug-finder for C++.
- **C#:** `dotnet build` with `TreatWarningsAsErrors`, `dotnet test`, `dotnet list package --vulnerable`
- **Java:** `javac -Xlint:all -Werror`, JUnit via Gradle or Maven, Checkstyle (SpotBugs and OWASP dependency check can come later)
- **SQL:** build the schema from scratch in a fresh PostgreSQL/MySQL container and run tests against it; `sqlfluff lint`
- **Shell:** `shellcheck`
