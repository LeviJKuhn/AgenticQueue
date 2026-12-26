The setup steps still to do, based on [[Agentic Queue Overview Brainstorming]] and [[Agentic Queue Setup]]. Split into what can be done on the laptop and what needs the desktop.

Work through each bucket from top to bottom: nothing depends on a later step in the same bucket. If a section needs something from the other bucket first, it says so at the top.

## Where things stand

**Done:** the vault and its lifecycle folders exist. Six community plugins are installed. Git is set up with `.gitignore`, `.gitattributes`, a GitHub remote and Obsidian Git auto-commit. The core Templates plugin points at `Templates/`, which holds a work item template and a repo note template.

**Gaps found in the config (12/21/2026):**
- ~~**Property types:** none of the queue properties have a type yet. `types.json` only lists the Tasks plugin's `TQ_*` fields.~~ Settled: every queue property now has a type.
- ~~**Metadata Menu:** no file classes are set up, so there are no dropdowns for `priority`, `status`, `stage` or `kind`.~~ Settled: the classes are in `FileClasses/`.
- ~~**QuickAdd:** no actions exist (`choices: []`), so there's no one-click way to make a new work item.~~ Settled: "New work item" and "New repo note" are set up and tested.
- ~~**Obsidian Git:** the auto pull interval is 0, and syncing only runs after a file is edited. With no edits on the laptop, the runner's changes won't show up there.~~ Settled: it pulls every 5 minutes.
- ~~**Folder name:** the folder and the design doc used different capitalization.~~ Settled: `For You` everywhere. The runner has to match it exactly.
- ~~**Empty folders:** `Completed/2026/12`, `Completed/2027/1` and `Queue Report/` have no `.gitkeep`, so git doesn't track them and they won't reach the desktop. Also, `1` doesn't match the `YYYY/MM` format, which would be `01`.~~ Settled: `Queue Report/` has a `.gitkeep`, and the empty `Completed` subfolders are gone.
- ~~**Git branches:** there's a leftover local `main` branch next to `master`, and only `origin/master` is on the remote.~~ Settled: `master` is the only branch.

---

# Laptop bucket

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
- [ ] Create the runner repo ~~(it can stay private until phase 7)~~ as public from the start (open question 6)
- [ ] Make the `AgenticQueue` vault repo public (open question 6)
	- [x] Decide whether your commit email can be public. Every vault commit so far carries your real address. To hide it, switch to GitHub's `noreply` address for new commits; the old commits need a history rewrite, or a fresh repo ✅ 2026-12-21
		- I dont care if they see my email address. 
	- [ ] Expand `README.md` (currently just a title): what the vault is, how items move through the folders, and a link to the runner repo
		- Drafted on 2026-12-26. Read it over, and add the runner repo's link once that repo exists
	- [ ] Look through the vault's git history for anything you wouldn't publish. Making the repo public publishes every past commit, not just the current files. Run `gitleaks` over the history too; it finds secrets, but you still need to look for personal details yourself
		- First pass on 2026-12-26: no secrets, phone numbers, home address or images. Tick after your own look
	- [x] Then change it under Settings → General → Danger Zone → Change visibility ✅ 2026-12-26
- [x] Make sure the target repo is public and has a GitHub Actions workflow that has run at least once. GitHub only offers a check as "required" after it has run ✅ 2026-12-26
- [x] On the target repo, turn on branch protection for ~~`main`~~ `master` with required checks ✅ 2026-12-26
- [x] On the target repo, turn on "Allow auto-merge" ✅ 2026-12-26
	- ~~On GitHub Free, branch protection and auto-merge only work on **public** repos (see open question 5)~~

## L9. Runner: phase 1
D7 installs this on the desktop, so it has to be finished first.
- [ ] Scaffold the TypeScript project and its CI
- [ ] Make the runner state folder a config setting, outside the vault and outside any repo (open question 3)
- [ ] Settle open question 7 (who unticks `changes_requested`)
- [ ] Write the picking function and its unit tests (it's a pure function, so it doesn't need the desktop)
	- [ ] Include tests for `dropped` (dependents go to blocked, "dependency dropped") and `paused` (skipped)
- [ ] Secret scan before pushes (open question 6)
	- [ ] Run `gitleaks` before every vault or branch push. If it finds something, or isn't installed, stop the push and report it without printing the secret
	- [ ] Unit test: a planted fake secret stops the push
- [ ] Vault sync: pull, read the notes, write only runner-owned properties, move items between folders, commit and push
	- [ ] When the desktop merges, the laptop's version wins (in git, `theirs` for a merge; the laptop's own setting is `ours`)
	- [ ] Unit test: a human change and a runner change to the same lines keeps the human's
- [ ] `queue gate`: takes the heavy-job lock, starts the services, runs the repo note's commands and prints the counts
- [ ] Stage prompts (open question 6)
	- [ ] Write `prompts/shared/public-output.md` in the runner repo: everything written to the vault, commits or PRs is public, so summarize logs and never include secrets, personal details or full local paths
	- [ ] Write the build stage prompt
	- [ ] Have the runner add the shared file to every stage and checkup prompt, with a unit test that no prompt goes out without it
- [ ] Stage launcher: starts `claude -p` in the item's worktree, writes `end.json` when it exits, then reads `result.json` and moves the item on
	- [ ] "Usage limit reached" doesn't count as an attempt, and the stage resumes after the limit resets
	- [ ] A stage interrupted by a reboot counts as one attempt and starts again
- [ ] Pause switch (open question 4)
	- [ ] `queue pause`: writes a flag file in the state folder, then hard-stops right away by ending the running Claude session and stopping its containers
	- [ ] `queue resume`: deletes the flag file
	- [ ] On every run, the runner treats the flag file or `queue_paused` in `Queue settings.md` as paused. If a stage is still running, it does the same hard stop
	- [ ] A hard-stopped stage doesn't count as an attempt, and the item restarts that stage on resume
	- [ ] Unit tests for the paused check and for "a hard stop isn't an attempt"

## L10. Runner: later phases
Start this after the phase 1 checks (D9) pass. By then it can go through the queue as work items.
- [ ] Morning report (phase 2): writes to `Queue Report/`
- [ ] Watchdog and checkup (phase 5)
	- [ ] A broken worktree sets `status: blocked` and `blocked_reason` on the item, never `paused`
	- [ ] Docker down or low disk pauses the queue with the flag file in the state folder, never by writing `queue_paused`. Record the reason in the flag file so the report can show it
	- [ ] Each checkup writes `Checkups/YYYY-MM-DD HHmm.md` with the trigger, findings and actions
	- [ ] Delete checkup notes older than 30 days, going by the date in the filename and leaving `.gitkeep` alone
	- [ ] Link new checkup notes in the morning report
	- [ ] Unit tests for each of these rules

---

# Desktop bucket

## D1. Keep it always on
- [ ] Power settings: never sleep, hibernate off
- [ ] Automatic sign-in (Sysinternals Autologon)
- [ ] Windows Update active hours and restart policy, so it doesn't reboot by surprise in the middle of a stage
- [ ] Turn on long paths (the `LongPathsEnabled` registry setting)
- [ ] Optional: RDP or Tailscale to check on the desktop from the laptop

## D2. Core tools
- [ ] Git for Windows
	- [ ] Set name and email
	- [ ] `git config --global core.longpaths true`
- [ ] GitHub CLI, then `gh auth login`
- [ ] Node LTS
- [ ] `gitleaks`, and check that `gitleaks version` works in a new terminal (already on the laptop, see L6)

## D3. Claude Code
- [ ] Install it and sign in with the subscription plan
- [ ] **Make sure `ANTHROPIC_API_KEY` is not set anywhere.** If it is, sessions bill the API instead of the plan
- [ ] Test a headless run: `claude -p "hello" --model haiku --output-format json`, and check that `total_cost_usd` comes back

## D4. WSL2 and Docker Desktop
- [ ] Turn on WSL2 and install Docker Desktop with the WSL2 backend
- [ ] Turn on "Start Docker Desktop when you sign in"
- [ ] Create `%USERPROFILE%\.wslconfig` with `memory=8GB` (optionally also `processors` and `swap`), then run `wsl --shutdown`
- [ ] Check it works with `docker run hello-world`
- [ ] Pre-pull `postgres:16`, the Playwright image and VHS

## D5. Vault clone and sync test
Needs L5 (a work item to tick) and L6 (auto pull on the laptop).
- [ ] Clone `AgenticQueue` onto the local drive (Obsidian isn't needed on the desktop)
- [ ] Give the runner its own git author name so its commits stand out in history
- [ ] Round-trip test: tick `ready` on the laptop, pull on the desktop and see it arrive. Untick it afterwards
- [ ] Round-trip test: commit and push on the desktop and see it arrive on the laptop

## D6. Code folders
Needs L5 (the target repo is chosen).
- [ ] Create `C:\code\` for repos and worktrees
- [ ] Create `C:\queue\state\` for locks, `end.json`, `result.json` and logs. It sits outside the vault and outside any repo, so it never syncs or ends up in public history (open question 3)
- [ ] Clone the first target repo
- [ ] Add that repo's `.claude/settings.json`: allow edits, `queue gate` and local git; deny `git push`, `gh` and network installs
- [ ] If its gate runs on Windows instead of Docker: `npx playwright install chromium`

## D7. Install the runner and test it by hand
Needs L9 (the runner). It isn't scheduled yet, so nothing starts on its own during these tests.
- [ ] Clone the runner repo, then `npm install` and build
- [ ] Run `queue gate` by hand on the first repo
- [ ] Run one build stage by hand and record its turns, `total_cost_usd` and how long it took
- [ ] Secret scan test: commit a fake key on a throwaway `claude/` branch and confirm the runner refuses to push it, then delete the branch

## D8. Schedule it
- [ ] Desktop shortcuts "Pause queue" and "Resume queue" that run `queue pause` and `queue resume`
- [ ] Task Scheduler task
	- [ ] Runs every 5 minutes
	- [ ] Runs as your user, only when signed in (Docker and Claude credentials need the session)
	- [ ] Hidden window
	- [ ] "Do not start a new instance" so runs can't overlap

## D9. Phase 1 checks
- [ ] Tick `ready` on the first work item and confirm the runner picks it up
- [ ] Hard-stop test: click "Pause queue" during a build. The session and containers stop, memory frees up, `attempts` stays the same, and "Resume queue" restarts the stage
- [ ] Round-trip test: tick `queue_paused` in `Queue settings.md` on the laptop and confirm the runner stops, then untick it and confirm it resumes
- [ ] Reboot test: auto sign-in works, Docker starts, the scheduled task fires, and the interrupted stage counts as one attempt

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
5. ~~**Target repos on GitHub Free:** branch protection and auto-merge need public repos.~~
	- ~~*Recommendation:* keep portfolio-safe repos public; for private ones use `push_branches: false` or a merge lane without auto-merge.~~
	- Resolved: all repos (the vault, the runner and target repos) are public, so branch protection and auto-merge work on GitHub Free.
6. **Should the vault repo stay private?** The runner repo is the public showpiece, and the vault will hold work items.
	- *Recommendation:* keep the vault private.
	- No I want both to be public.
7. **Who unticks `changes_requested`?** It's human-owned, so by the ownership rule the runner can't clear it. If it stays ticked after the revise stage, the item looks like it needs revising again.
	- *Recommendation:* one exception: the runner unticks `changes_requested` when it starts the revise stage, and changes no other human-owned property.
	- Agreed.
8. **What does `blocked` hold?** It's a text property, but `status: blocked` and `blocked_reason` already cover it, and nothing says what goes in it.
	- *Recommendation:* remove `blocked` and keep the other two, so they can't disagree.
	- Agreed.
