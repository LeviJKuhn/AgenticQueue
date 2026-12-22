# Agentic Queue vault

This vault holds the work items, repo notes and logs for an agentic work queue. The design is in `Setup/Agentic Queue Overview Brainstorming.md`, and the remaining setup steps are in `Setup/Agentic Queue Setup Checklist.md`.

## Everything here is public
This repo, its full git history, and all commits and PRs made by the queue are public.
- Never write secrets, keys, tokens or passwords.
- Never write personal details, such as email addresses.
- Never write full local paths that include a username. Use paths relative to the repo or vault.
- Summarize logs. Don't paste raw output; quote only the lines that matter, after checking them against these rules.

## Paused and blocked are different
- `paused` is set only by the human. It means "don't work on this right now". Never change it.
- `status: blocked` with `blocked_reason` is set by the runner, watchdog or checkup. It means the item hit a problem and needs the human, and the item moves to `For You`.

## Checkups
Each checkup writes one short note, `Checkups/YYYY-MM-DD HHmm.md`, with the trigger, findings and actions taken. The runner deletes notes older than 30 days.
