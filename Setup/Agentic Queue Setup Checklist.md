The setup steps still to do, based on [[Agentic Queue Overview Brainstorming]] and [[Agentic Queue Setup]].

The desktop is now the only device that works on the queue. You write work items, build the runner, run the agents and review there. The goal is a small version that works from start to finish; everything else is under [[#Later]].

Work from top to bottom: nothing depends on a later step.

## What the first version (MVP) does
1. You tick `ready` on a work item in `Filed`.
2. The runner moves it to `Queued`, then picks the next item by priority and dependencies.
3. One Claude session builds it on its own branch, with tests.
4. The runner runs the gate itself, from a clean checkout.
5. **Green:** the runner pushes the branch, opens a draft PR and moves the item to `For You`. **Red, or out of attempts:** the item goes to `For You` as blocked, with the reason.
6. You review the PR and merge it on GitHub. The runner sees the merge and moves the item to `Completed`. To close an item without merging, tick `dropped`.

**Left out for now:** the design, review, fix and break-it stages, `signed_off` and `changes_requested`, automatic merging, demo videos, Docker, the watchdog, the morning report, and using a second device.

## What keeps conflicts away
- **One copy of the vault is in use.** Nothing is merged between devices, so GitHub is only a backup.
- **Only Obsidian Git commits the vault.** The runner edits the notes as plain files and never runs git in the vault, so the two can't collide.
- **You and the runner own different properties**, as listed in the design doc's property reference.
- **The runner stays out of your way:** it skips a note that changed in the last 30 seconds, re-reads a note right before writing, and changes only its own properties.

---

# MVP

## 1. Desktop tools
- [x] Git for Windows ✅ 2026-12-31
	- [x] Set name and email ✅ 2026-12-31
	- [x] `git config --global core.longpaths true` ✅ 2026-12-31
- [x] Turn on long paths in Windows (the `LongPathsEnabled` registry setting) ✅ 2026-12-31
- [x] GitHub CLI, then `gh auth login` ✅ 2026-12-31
- [x] Node 24 LTS (the website's CI uses 24) ✅ 2026-12-31
- [x] `gitleaks` (`winget install Gitleaks.Gitleaks`), then check that `gitleaks version` works in a new terminal ✅ 2026-12-31
- [x] Obsidian ✅ 2026-12-31
- [x] Claude Code, signed in with the subscription plan ✅ 2026-12-31
	- [x] **Make sure `ANTHROPIC_API_KEY` is not set anywhere.** If it is, sessions bill the API instead of the plan ✅ 2026-12-31
	- [x] Test a headless run: `claude -p "hello" --model haiku --output-format json`, and check that `total_cost_usd` comes back ✅ 2026-12-31

## 2. Move the vault to the desktop
- [x] On the laptop, let Obsidian Git finish its last push, then check that the newest commit is on GitHub ✅ 2026-12-31
- [x] On the laptop, close the vault and remove it from Obsidian's vault list, so it can't commit or push again. Keep the folder until the end of this step ✅ 2026-12-31
- [x] On the desktop, clone `AgenticQueue` to the local drive, outside OneDrive or any other synced folder ✅ 2026-12-31
- [x] Copy `.git/hooks/pre-commit` over from the laptop's folder. Git doesn't sync hooks, and this one blocks commits that contain a secret ✅ 2026-12-31
	- Wrote a new hook on the desktop instead of copying the laptop's. It blocks a commit if `gitleaks` finds a secret or isn't installed, and also looks in winget's folder in case `gitleaks` isn't on Obsidian's PATH
- [x] Open the vault in Obsidian and turn on community plugins when it asks ✅ 2026-12-31
- [x] Check that the dashboard, the dropdowns, and "New work item" and "New repo note" still work. Delete the test notes afterwards ✅ 2026-12-31
- [x] Edit a note and confirm the auto-commit reaches GitHub ✅ 2026-12-31
- [x] Confirm the hook works: in a shell, try to commit a throwaway note with a fake key in it, see that it's blocked, then delete the note. Do this with Obsidian closed ✅ 2026-12-31
- [x] Set Obsidian to open at sign-in, since the vault is only backed up while it's open ✅ 2026-12-31
	- A shortcut in the Windows Startup folder, which opens it minimized
- [x] Delete the laptop's copy of the vault ✅ 2026-12-31

## 3. Code folders and the first project
- [x] Create `C:\code\` for repos and worktrees ✅ 2026-12-31
- [x] Create `C:\queue\state\` for locks, `end.json`, `result.json` and logs. It sits outside the vault and outside any repo, so it never ends up in public history ✅ 2026-12-31
- [x] Clone `LeviJKuhn.github.io` into `C:\code\` ✅ 2026-12-31
- [x] Run `npm ci`, `npx playwright install chromium`, then the repo note's build, lint and test commands by hand. All of them should pass before an agent touches the project ✅ 2026-12-31
- [x] Add that repo's `.claude/settings.json` through a PR: allow edits, `queue gate` and local git; deny `git push`, `gh` and network installs ✅ 2026-12-31
	- The allow rules only work once the repo folder is trusted: run `claude` in it once and accept the prompt. Its worktrees are then trusted too. Do this for every new repo

## 4. GitHub
- [x] Look through the vault's git history for anything you wouldn't publish. The repo is already public, so do this soon ✅ 2027-01-01
	- First pass on 2026-12-26: no secrets, phone numbers, home address or images. Tick after your own look
- [x] Create the runner repo as public, and clone it into `C:\code\` ✅ 2026-12-31
	- `AgenticQueueRunner`. Its main branch is `main`, while the vault and the website use `master`
- [x] Read over `README.md` and add the runner repo's link ✅ 2027-01-01
	- The link is added. Tick after reading it over

## 5. Runner: picking work
None of this starts a Claude session, so it costs nothing to test.
- [x] Scaffold the TypeScript project and its CI ✅ 2027-01-01
- [x] Config settings for the vault folder and the state folder ✅ 2027-01-01
- [x] Read notes, and write only runner-owned properties ✅ 2027-01-01
	- [x] Skip a note that changed in the last 30 seconds, and re-read a note right before writing it ✅ 2027-01-01
	- [x] Unit tests: human-owned properties and the note's text never change, and a note you just edited is skipped ✅ 2027-01-01
- [x] Move items between folders to match `status`, creating `Completed/YYYY/MM` when needed ✅ 2027-01-01
- [x] Write the picking function and its unit tests (a pure function) ✅ 2027-01-01
	- [x] Priority order, inherited priority, then oldest first ✅ 2027-01-01
	- [x] Waiting on dependencies, missing links and cycles ✅ 2027-01-01
	- [x] `dropped` (dependents go to blocked, "dependency dropped") and `paused` (skipped) ✅ 2027-01-01
- [x] Add a dry-run option that prints what would happen without changing anything, and try it on the real vault ✅ 2027-01-01

## 6. Runner: building an item
- [ ] `queue gate`: runs the repo note's `setup`, `build`, `lint` and `test` commands on Windows and prints the counts
- [ ] `queue add <package>`: the only way a session can add a package. It's the MVP's stand-in for Docker, which comes in phase 1.5
	- [ ] Install with scripts turned off (`--ignore-scripts`)
	- [ ] Refuse versions that are very new (npm's `min-release-age`) and packages with few downloads
	- [ ] Record each package it adds in the state folder
	- [ ] The gate fails before `setup` if `package.json` or the lockfile has a change `queue add` didn't make
	- [ ] Change `setup` in the website's repo note to `npm ci --ignore-scripts`, once the build and tests are shown to pass with it. Otherwise the gate would run the scripts `queue add` skipped
	- [ ] Allow `queue add` in the website's `.claude/settings.json`, and keep `npm install` denied
	- [ ] Unit tests: a refused package isn't installed, and an unrecorded package fails the gate
- [ ] Create a worktree and a `claude/<item>` branch for each item, and remove the worktree when the item is completed
- [ ] Prompts
	- [ ] `prompts/shared/public-output.md`: everything written to the vault, commits or PRs is public, so summarize logs and never include secrets, personal details or full local paths
	- [ ] The build prompt. It says to use `queue add` for a new package and, if that's refused, to stop and report which package is needed
	- [ ] The runner adds the shared file to every prompt, with a unit test that no prompt goes out without it
- [ ] Stage launcher: starts `claude -p` in the worktree, writes `end.json` when it exits, then reads `result.json`
	- [ ] Turn and time limits, and 3 attempts before the item is blocked
	- [ ] "Usage limit reached" doesn't count as an attempt, and the stage resumes after the limit resets
	- [ ] A stage interrupted by a reboot counts as one attempt and starts again
	- [ ] A refused package blocks the item straight away with the package's name, instead of using up the other attempts. The queue moves on to the next item
- [ ] Pausing: when `queue_paused` is ticked, the next run ends the session and starts nothing new
	- [ ] Unit tests: a paused queue starts nothing, and a stage stopped by pausing isn't an attempt

## 7. Runner: finishing an item
- [ ] Run the gate from a clean checkout. If it's red, block the item with the reason
- [ ] Secret scan: run `gitleaks` before every branch push. If it finds something, or isn't installed, stop the push and report it without printing the secret
	- [ ] Unit test: a planted fake secret stops the push
- [ ] Push the branch (only `claude/` branches), open a draft PR, set `branch` and `pr`, and move the item to `For You`
	- [ ] List any new packages at the top of the PR, so merging it approves them
- [ ] When the PR has been merged on GitHub, set `status: merged` and move the item to `Completed`
- [ ] When `dropped` is ticked, close the PR, set `status: dropped` and move the item to `Completed`

## 8. Try it by hand
Nothing is scheduled yet, so nothing starts on its own.
- [ ] Run `queue gate` on the website
- [ ] Secret scan test: commit a fake key on a throwaway `claude/` branch and confirm the runner refuses to push it, then delete the branch
- [ ] Tick `ready` on `Add a projects section to MyWebsite`, then start the runner by hand until the item reaches `For You`
	- [ ] Record the build's turns, `total_cost_usd` and how long it took
- [ ] Merge the PR and confirm the item moves to `Completed`

## 9. Run it on a schedule
- [ ] Power settings: never sleep, hibernate off
- [ ] Windows Update active hours and restart policy, so it doesn't reboot by surprise in the middle of a stage
- [ ] Automatic sign-in (Sysinternals Autologon)
- [ ] Task Scheduler task
	- [ ] Runs every 5 minutes
	- [ ] Runs as your user, only when signed in (Claude's credentials need the session)
	- [ ] Hidden window
	- [ ] "Do not start a new instance" so runs can't overlap

## 10. MVP checks
- [ ] Tick `ready` on a second work item and confirm it reaches `For You` without any help
- [ ] Edit a note's text while the runner is working on it. Your edit and the runner's properties should both survive
- [ ] Tick `queue_paused` during a build. The session stops, `attempts` stays the same, and unticking it restarts the stage
- [ ] Reboot during a build. Sign-in and the scheduled task come back, and the interrupted stage counts as one attempt
- [ ] Leave two or three items running overnight

**The MVP is done when all of these pass.** Use it for a week or so before adding anything from the list below.

---

# Later
In order, matching the phases in the design doc. Most of it can go through the queue as work items.

## Phase 1.5: Docker
The first feature after the MVP. It keeps package code away from the desktop's files and sign-ins.
- [ ] WSL2 and Docker Desktop
	- [ ] Install with the WSL2 backend, and turn on "Start Docker Desktop when you sign in"
	- [ ] Create `%USERPROFILE%\.wslconfig` with `memory=8GB` (optionally also `processors` and `swap`), then run `wsl --shutdown`
	- [ ] Check it works with `docker run hello-world`
- [ ] `image` support in `queue gate`. Pausing also stops the containers
- [ ] An image for the website that includes Chromium, set as `image` in its repo note
- [ ] Run `queue add` in the container too, keeping its checks
- [ ] Give containers only the worktree: no GitHub or Claude sign-ins, and no other folders
- [ ] If Docker isn't answering, the runner doesn't start items that need it, and it isn't counted as an attempt

## Phase 2: design, review and fix
- [ ] Design, design review, code review and fix stages, with a 2-round fix limit
- [ ] `changes_requested` and the revise stage. The runner unticks the box when revising starts (open question 7)
- [ ] Packet summary, and the morning report in `Queue Report/`

## Phase 3: sign-off and merging
- [ ] `signed_off` starts the merge, so you no longer merge on GitHub by hand
- [ ] The merge lane, and the heavy-job lock it shares with the pipeline

## Phase 4: demos
- [ ] The runner records the demo and adds it to the packet

## Phase 5: watchdog and checkup
- [ ] The watchdog's rules
	- [ ] A broken worktree sets `status: blocked` and `blocked_reason` on the item, never `paused`
	- [ ] Low disk pauses the queue with a flag file in the state folder, never by writing `queue_paused`. Record the reason in the flag file so the report can show it
	- [ ] Docker not answering pauses the queue with the same flag file
- [ ] `queue pause` and `queue resume`, which use the same flag file and stop the session right away, with desktop shortcuts
- [ ] Each checkup writes `Checkups/YYYY-MM-DD HHmm.md` with the trigger, findings and actions
- [ ] Delete checkup notes older than 30 days, going by the date in the filename and leaving `.gitkeep` alone
- [ ] Link new checkup notes in the morning report
- [ ] Unit tests for each of these rules

## Phase 6: more checks and a second language
- [ ] `services` support in `queue gate`. Pausing also stops the service containers
- [ ] `audit` in the gate, and the break-it stage
- [ ] A second repo in a different language

## Phase 7: portfolio
- [ ] The design decisions page and a month of measured results

## Phase 8: a second device
Only if working from one device gets annoying. Remote access to the desktop (RDP or Tailscale) may be enough, and it needs no change to the queue.
- [ ] Decide what the second device can do. Ticking boxes and reading packets needs much less than editing everything
- [ ] Move the desktop's vault commits from Obsidian Git to the runner: pull, commit and push, with a secret scan
- [ ] When both devices change the same lines, your version wins, with a unit test
- [ ] A watchdog rule that reports vault conflicts
- [ ] Set up the second device: clone, pre-commit hook, and auto pull every 5 minutes
- [ ] Test it both ways: a tick on the second device reaches the runner, and the runner's change shows up there

---

# Open Questions
Each has a recommendation, so "agreed" is enough to settle it.

1. **Who writes `status: dropped`?** The sign-off stage says the human does, but the ownership rule says only the runner writes `status`.
	- *Recommendation:* add a human checkbox, `dropped`, and let the runner set the status.
	- Agreed.
2. **Who owns `paused`?** The human pauses items, and the watchdog also pauses them, so both would write it.
	- *Recommendation:* make `paused` human-only, and have the watchdog use `blocked` with `paused_reason`.
	- Agreed.
	- Update: the same goes for the checkup, and `paused_reason` is now `blocked_reason`.
3. **Where does runner state live** (locks, `end.json`, `result.json`, logs)?
	- *Recommendation:* outside the vault, for example `C:\queue\state`, so it never syncs.
	- Agreed.
4. **Where does the daily budget and `active_hours` setting go?**
	- *Recommendation:* a `Queue settings.md` note in the vault, so it can be changed from the laptop.
	- Agreed.
	- Update: no `active_hours` and no daily or usage budget. The only setting is `queue_paused`, alongside desktop "Pause queue" and "Resume queue" shortcuts. Pausing is a hard stop that doesn't count as an attempt.
	- Update (2026-12-29): the shortcuts moved to phase 5 (see question 10).
5. ~~**Target repos on GitHub Free:** branch protection and auto-merge need public repos.~~
	- ~~*Recommendation:* keep portfolio-safe repos public; for private ones use `push_branches: false` or a merge lane without auto-merge.~~
	- Resolved: all repos (the vault, the runner and target repos) are public, so branch protection and auto-merge work on GitHub Free.
6. **Should the vault repo stay private?** The runner repo is the public showpiece, and the vault will hold work items.
	- *Recommendation:* keep the vault private.
	- No I want both to be public.
7. **Who unticks `changes_requested`?** (phase 2) It's human-owned, so by the ownership rule the runner can't clear it. If it stays ticked after the revise stage, the item looks like it needs revising again.
	- *Recommendation:* one exception: the runner unticks `changes_requested` when it starts the revise stage, and changes no other human-owned property.
	- Agreed.
8. **What does `blocked` hold?** It's a text property, but `status: blocked` and `blocked_reason` already cover it, and nothing says what goes in it.
	- *Recommendation:* remove `blocked` and keep the other two, so they can't disagree.
	- Agreed.
9. **Who commits the vault, now that there's one device?** The old plan had the runner pull, commit and push.
	- *Recommendation:* leave it to Obsidian Git, which already works and scans for secrets. The runner then needs no git code for the vault. The catch is that the vault is only backed up while Obsidian is open.
	- Agreed.
10. **Is the `queue_paused` checkbox enough for the MVP?** It takes effect on the runner's next run, so up to 5 minutes later.
	- *Recommendation:* yes. The instant "Pause queue" shortcut comes in phase 5, with the flag file the watchdog also needs.
	- Agreed.
11. **Is merging by hand on GitHub fine for the MVP?** `signed_off` and `changes_requested` do nothing until phases 2 and 3.
	- *Recommendation:* yes. It leaves out the merge lane, the lock and rebasing. If a PR needs changes, fix the branch yourself, or drop the item and file a new one.
	- Agreed.
12. **How do agents add packages while you're away?** Plain `npm install` is denied, because installing can run a stranger's code on the desktop.
	- *Recommendation:* a guarded `queue add` command in the MVP, then Docker as the first feature after it (phase 1.5, moved up from phase 6). Until then, a new package's code still runs on the desktop during builds and tests.
	- Agreed.

---

# Already done
Finished on the laptop before the change to one device, and kept as a record. The step numbers are the old ones (L for laptop, D for desktop), and notes about syncing between the two no longer apply.

**Gaps found in the config (12/21/2026):**
- ~~**Property types:** none of the queue properties have a type yet. `types.json` only lists the Tasks plugin's `TQ_*` fields.~~ Settled: every queue property now has a type.
- ~~**Metadata Menu:** no file classes are set up, so there are no dropdowns for `priority`, `status`, `stage` or `kind`.~~ Settled: the classes are in `FileClasses/`.
- ~~**QuickAdd:** no actions exist (`choices: []`), so there's no one-click way to make a new work item.~~ Settled: "New work item" and "New repo note" are set up and tested.
- ~~**Obsidian Git:** the auto pull interval is 0, and syncing only runs after a file is edited. With no edits on the laptop, the runner's changes won't show up there.~~ Settled: it pulls every 5 minutes.
- ~~**Folder name:** the folder and the design doc used different capitalization.~~ Settled: `For You` everywhere. The runner has to match it exactly.
- ~~**Empty folders:** `Completed/2026/12`, `Completed/2027/1` and `Queue Report/` have no `.gitkeep`, so git doesn't track them and they won't reach the desktop. Also, `1` doesn't match the `YYYY/MM` format, which would be `01`.~~ Settled: `Queue Report/` has a `.gitkeep`, and the empty `Completed` subfolders are gone.
- ~~**Git branches:** there's a leftover local `main` branch next to `master`, and only `origin/master` is on the remote.~~ Settled: `master` is the only branch.

## L1. Vault structure cleanup
- [x] Use `For You` for the folder and in every doc, matching what git already tracks ✅ 2026-12-21
- [x] Decide whether the report is a folder (`Queue Report/`) or one note (`Queue report.md`, as the design says) ✅ 2026-12-21
	- Folder set up
- [x] Add a `Checkups/` folder with a `.gitkeep` (a folder instead of `Checkups.md`: one note per checkup) ✅ 2026-12-21
- [x] Add `CLAUDE.md` at the vault root with the public-output rule and the paused/blocked rule ✅ 2026-12-21
- [x] Add `Queue settings.md` at the vault root with a `queue_paused` checkbox (open question 4). You edit it from the laptop; the runner only reads it ✅ 2026-12-22
- [x] Delete the empty `Completed/2026/12` and `Completed/2027/1` folders; the runner creates `YYYY/MM` folders when it needs them ✅ 2026-12-22
- [x] Delete the stale local `main` branch, or settle on `main` everywhere ✅ 2026-12-22
- [x] Add `*.webm`, `*.png` and `*.gif` as `binary` in `.gitattributes`, ready for Git LFS later ✅ 2026-12-22

## L2. Property types
Set through the Obsidian property menu, or edit `.obsidian/types.json` with Obsidian closed.
- [x] **Checkbox:** `ready`, `signed_off`, `changes_requested`, `dropped`, `paused`, `queue_paused`, ~~`push_branches`~~ ✅ 2026-12-22
- [x] **Number:** `attempts` ✅ 2026-12-22
- [x] **List:** `depends_on`, `services` ✅ 2026-12-22
- [x] **Date:** `created` ✅ 2026-12-22
- [x] **Text:** `repo`, `status`, `stage`, `waiting`, ~~`blocked`~~, `blocked_reason`, `branch`, `pr`, `priority`, `kind`, `image`, `folder`, `main_branch`, and the command fields (`setup`, `build`, `test`, `lint`, `audit`, `demo`) ✅ 2026-12-22

## L3. Template properties
- [x] Write down the allowed values (suggested; the design doc doesn't list them yet): ✅ 2026-12-22
	- In the design doc under "Property reference", which is the version to follow
	- `status`: filed / queued / active / for_you / blocked / merged / dropped
	- `stage`: design / design_review / build / gate / code_review / fix / break_it / packet / signoff / revise / merge
		- Added `revise`: the design doc sends `changes_requested` items to a revise stage
- [x] Write down who owns every property, not just the 7 the design doc covers ✅ 2026-12-22
	- Runner-owned: `status`, `stage`, `waiting`, ~~`blocked`~~, `blocked_reason`, `attempts`, `branch`, `pr`
		- When `dropped` is ticked, the runner sets `status: dropped` (open question 1)
		- When the watchdog or a checkup stops an item, it sets `status: blocked` and `blocked_reason`, never `paused` (open questions 2 and 8)
	- Human-owned: `ready`, `signed_off`, `changes_requested`, `dropped`, `paused`, `priority`, `repo`, `depends_on`
	- Human-owned, runner reads only: everything in `Queue settings.md` and in repo notes
	- Set once by the template: `created`
- [x] Remember the vault is public (open question 6): never put secrets, keys or private details in a work item's Context or Requirements ✅ 2026-12-22
	- Added a reminder to `Templates/Work item.md`
- [x] Rename `paused_reason` to `blocked_reason` in `Templates/Work item.md` ✅ 2026-12-21
- [x] Replace the `repo: "[[]]"` placeholder in `Templates/Work item.md` with an empty value that QuickAdd or Metadata Menu fills in ✅ 2026-12-22

## L4. Metadata Menu file classes
- [x] Settle open question 8 (whether to remove `blocked`), so the class starts with the right properties ✅ 2026-12-22
- [x] Set the file class folder (for example `Templates/FileClasses`) ✅ 2026-12-22
	- `FileClasses/` at the vault root, so the classes don't show up as templates
- [x] **Work item** class ✅ 2026-12-22
	- [x] `priority` dropdown: `1 Urgent`, `2 High`, `3 Normal`, `4 Low` ✅ 2026-12-22
	- [x] `status` and `stage` dropdowns (values from L3) ✅ 2026-12-22
	- [x] `repo` as a link limited to `Repos/` ✅ 2026-12-22
		- A dropdown filled from the notes in `Repos/`. Metadata Menu's own link field can only be limited to a folder with Dataview's JavaScript turned on, and then any note could run code in Obsidian, including notes agents write. Leave it off
	- [x] `depends_on` as a multi-link ✅ 2026-12-22
- [x] **Repo** class: `kind` dropdown (web / cli / library / database) ✅ 2026-12-22
- [x] Assign classes by folder query (lifecycle folders → Work item, `Repos/` → Repo) rather than a `fileClass:` property, so the runner doesn't have to handle an extra field ✅ 2026-12-22

## L5. QuickAdd and the first notes
- [x] "New repo note": uses `Templates/Repo note.md`, saves to `Repos/` ✅ 2026-12-26
- [x] Choose the first target repo for phase 1 ✅ 2026-12-26
	- `LeviJKuhn.github.io`, the personal website
- [x] Write the first repo note in `Repos/`, ~~using "New repo note"~~ ✅ 2026-12-26
	- `Repos/MyWebsite.md`, written before the action existed. `test`, `lint` and `demo` were filled in once Phase 1.5 of the website plan was done
	- [x] Set `folder` to the repo's path on the desktop, under `C:/code/` (the folder D6 creates) ✅ 2026-12-26
- [x] "New work item": uses `Templates/Work item.md`, saves to `Filed/`, asks for a title and then a repo from `Repos/` ✅ 2026-12-26
	- The repo prompt comes from the `{{FILE:Repos|link|label:Repo}}` token in the template, so make work items with QuickAdd. The core Templates plugin would leave the token in as text
- [x] Make a first work item ~~with it~~, leaving `ready` unticked ✅ 2026-12-26
	- `Filed/Add a projects section to MyWebsite.md`, written directly from the template. Phase 1.5 of the website plan, which it needed, is done
	- Don't use commas in work item titles: Metadata Menu splits `depends_on` at commas
- [x] Check the L4 dropdowns on both notes: `repo`, `priority`, `depends_on`, `status` and `stage` on the work item, `kind` on the repo note ✅ 2026-12-26
	- Checked on throwaway notes made with both actions, since deleted
- [x] Make sure `{{title}}` and `{{date}}` rendered correctly in both notes ✅ 2026-12-26
	- QuickAdd 2.35.2's code handles both: `{{date}}` becomes `YYYY-MM-DD` and `{{title}}` becomes the file name

## L6. Obsidian Git (laptop)
- [x] Install `gitleaks` on the laptop (`winget install Gitleaks.Gitleaks`) ✅ 2026-12-21
- [x] Add a pre-commit hook (`.git/hooks/pre-commit`) that blocks any commit containing a secret, or any commit at all if `gitleaks` is missing ✅ 2026-12-21
	- Git doesn't sync hooks, so a fresh clone on another laptop needs it again
- [x] Add `.gitleaks.toml`, which skips only the bundled plugin code (`main.js`) because it causes false alarms ✅ 2026-12-21
- [x] Set the auto pull interval to about 5 minutes so the runner's updates arrive without editing anything ✅ 2026-12-26
- [x] Check the conflict setting against the "human's version wins" rule (the runner enforces that rule on its side) ✅ 2026-12-26
	- "Merge strategy on conflicts" was "None", which leaves conflict markers in the note and stops syncing until you fix it. Now "Our changes", so the laptop's version wins
	- Side effect: if you and the runner change neighbouring lines at the same time (such as `dropped` and `status`, or `paused` and `attempts`), the runner's change is lost too. Grouping the human and runner properties in the template, with `created` between them, avoids this. Done on 2026-12-26, so keep that order
- [x] Restart Obsidian, edit a note, and confirm the auto-commit still goes through ✅ 2026-12-26

## L7. Views
- [x] A dashboard note (Bases or Dataview): For You, Blocked, Queued with its `waiting` reason, and Active with its stage ✅ 2026-12-26
	- `Dashboard.md` at the vault root, built with Bases, so you can tick `signed_off` and your other boxes right in the tables

## L8. GitHub prep (in the browser)
- [x] Decide whether your commit email can be public. Every vault commit so far carries your real address. To hide it, switch to GitHub's `noreply` address for new commits; the old commits need a history rewrite, or a fresh repo ✅ 2026-12-21
	- I dont care if they see my email address. 
- [x] Make the `AgenticQueue` vault repo public (Settings → General → Danger Zone → Change visibility) ✅ 2026-12-26
- [x] Make sure the target repo is public and has a GitHub Actions workflow that has run at least once. GitHub only offers a check as "required" after it has run ✅ 2026-12-26
- [x] On the target repo, turn on branch protection for ~~`main`~~ `master` with required checks ✅ 2026-12-26
- [x] On the target repo, turn on "Allow auto-merge" ✅ 2026-12-26
	- ~~On GitHub Free, branch protection and auto-merge only work on **public** repos (see open question 5)~~
