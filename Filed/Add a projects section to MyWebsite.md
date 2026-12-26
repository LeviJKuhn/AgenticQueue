---
repo: "[[MyWebsite]]"
ready: false
priority: 3 Normal
depends_on: []
signed_off: false
changes_requested: false
dropped: false
status: filed
stage:
waiting:
blocked_reason:
paused: false
attempts: 0
branch:
pr:
created: "2026-12-26"
---
# Add a projects section to MyWebsite

## Goal
Show recruiters what Levi has built. The home page gets a projects section, generated from one Markdown file per project, so adding a project later means adding a file and changing no code.

## Requirements
**Content**
- One Markdown file per project, loaded as an Astro content collection. The build fails if a required field is missing.
- Fields: title, one-sentence description and display order are required. Code link and demo link are optional.
- Two projects to start, in this order:
	1. **PanelVision:** "A computer vision model, built with a team of four, that sorts solar panel photos into six conditions, from clean to electrically damaged." Code: https://github.com/LeviJKuhn/PanelVision
	2. **AgenticQueue:** "A work queue that takes coding tasks from design to a reviewed pull request, with a person signing off before anything merges." Code: https://github.com/LeviJKuhn/AgenticQueue

**Section**
- A "Projects" heading below the intro, then one card per project with its title, description and links.
- A project without a demo link shows no demo link: no empty or disabled button.
- Each link's accessible name says which project it belongs to, such as "PanelVision code".
- The intro and social links stay as they are. Remove "Full site coming soon."
- One column at phone width (375px) with no sideways scrolling. Works in light and dark mode.

**Tests and demo**
- Tests: both projects appear in the right order, their links point to the right places, and a project without a demo link shows none.
- Extend the demo with a step that shows the projects section on desktop and at phone width.

**Done when**
- The build, linting, tests and demo all pass, including the existing accessibility check in both color modes.
- Adding a third Markdown file makes a third card appear with no other change. Check this, then remove the file.

**Out of scope**
- The photo, the resume section, animation, playable demos and the accent color.
- A separate page per project.

## Context
- The site is one page: `src/pages/index.astro`, inside `src/layouts/Base.astro`. Reuse the color variables in `Base.astro`.
- The intro fills the whole screen today (`min-height: 100svh` on `main`). Adjust that so it's clear there is more below it.
- Style: restrained, in the spirit of rauno.me. Plenty of space, few borders, no decoration for its own sake.
- No new packages should be needed: content collections are part of Astro.
- The AgenticQueue sentence is a stand-in and will probably change.

**For the human**
- Before ticking `ready`: finish Phase 1.5 of the website build plan (tests, linting and the demo script), and fill in `test`, `lint` and `demo` in [[MyWebsite]]. This item builds on them.
- Check both project sentences. They were drafted from the build plan, the PanelVision README and this vault's design doc.

## Changes requested
%% Write here, then tick changes_requested, to send the item back. %%

---
## Design

## Design review

## Gate

## Code review

## Break it

## Packet

## Log
