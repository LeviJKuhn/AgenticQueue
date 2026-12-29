> **In the first version (MVP):** everything happens on the desktop, and items are only built and tested. At step 5, review the draft PR and merge it on GitHub, or tick `dropped`. `signed_off` and `changes_requested` don't do anything yet.

## 1. Set up the project once
- Clone its code to the desktop.
- Add a note in `Repos/` with its folder and its build and test commands.
- Its GitHub repo also needs CI and branch protection.

## 2. Ask Claude to draft the work items
Do this one bucket at a time. For example:

```text
Read bucket 2 of <plan.md> and look at the code in <repo>. Create work items in Filed/ from the work item template. Combine or split checklist items so each is one reviewable PR. Set repo, priority and depends_on, and leave ready unticked. List anything unclear instead of guessing. Work items are public, so leave out private details from the plan.
```

- **Start small:** begin with two or three items to learn what size works.
- **Privacy:** work items will be public, so keep private details from the plan out of them. If it's a shared project, check that your teammates are fine with that first.

## 3. Review each draft
This matters most, because nobody checks in again until sign-off. Look for:
- **Size:** checklist lines rarely match work items one to one. Five small ones may be a single item, and a vague one may be three.
- **Requirements you can check:** "Search returns results by city, and an empty search shows a message", not "improve search".
- **Enough context:** the agent may not see your project vault, so the item must include the relevant decisions.
- **Dependencies:** add only real ones, because each makes an item wait for another to merge.
- **Private details:** remove any that slipped in from the plan.

## 4. Tick `ready`
Tick it on the ones you're happy with. The runner queues them, then designs, builds, tests and reviews each one.

## 5. Check `For You`
Read the packet and watch the demo, then tick one:
- `signed_off`: the item merges, which frees up anything waiting on it.
- `changes_requested`
- `dropped`

## 6. Draft the next bucket
Do this once most of the current one has merged. Earlier work often changes the plan, so items written too far ahead go stale.
