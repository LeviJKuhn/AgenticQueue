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
# Add tests and linting and a demo script to MyWebsite

## Goal
Give the site real checks, so the gate proves more than "it builds". When this is done, `npm test`, `npm run lint` and `npm run demo` all work from a clean checkout, and later work items can add to them instead of setting them up.

## Requirements
**Tests: `npm test`**
- Playwright tests in `tests/`, run in Chromium against the built site (`astro preview`), not the dev server. Playwright starts and stops the server itself.
- Cover the current home page:
	- it loads with the right title, meta description and canonical link;
	- the name, the intro and both social links are there, and the links point to the right profiles;
	- there are no console errors or failed requests;
	- it doesn't scroll sideways at phone width (375px);
	- every link can be reached with the keyboard.
- Run an accessibility check with `@axe-core/playwright` in both light and dark mode, with no violations.

**Linting: `npm run lint`**
- Type-check with `astro check`, and lint `.astro`, `.ts` and `.mjs` files with ESLint.
- Any error or warning makes it fail.
- Fix what it finds in the existing code instead of turning rules off. If a rule has to be off, say why in the config.

**Demo: `npm run demo`**
- A separate Playwright test that walks through the page, with a caption for each step and an expected result that it checks.
- Records a WebM video at 720p and one screenshot per step.
- Steps: the home page on desktop, the same page at phone width, dark mode, and moving through the links with the keyboard.
- `npm test` doesn't run the demo.

**Done when**
- All three commands pass from a clean checkout after `npm ci`, `npx playwright install chromium` and `npm run build`, and exit with an error when something fails.
- Breaking the page on purpose (for example, removing a social link) makes `npm test` fail. Undo the break before committing.
- Reports, videos and screenshots are ignored by git.
- `README.md` lists the commands and the one-time browser install.
- The page looks the same as before, apart from any accessibility fixes, which the packet lists.

**Out of scope**
- New page content or design changes.
- `.github/workflows/`. Running these checks on pull requests is a separate item.
- Unit tests with Vitest. The site has no logic to unit test yet.

## Context
- The site is one page: `src/pages/index.astro`, inside `src/layouts/Base.astro`. There are no tests, linter or demo today.
- New dev dependencies: `@playwright/test`, `@axe-core/playwright`, `@astrojs/check`, `typescript`, `eslint`, `eslint-plugin-astro` and whatever they require.
- Use TypeScript 6, not the latest. As of 2026-12-26, `@astrojs/check` 0.9.12 supports only TypeScript 5 and 6, while npm installs 7 by default.
- Dark mode follows the system setting (`color-scheme: light dark`), so tests can switch it with Playwright's `colorScheme` option.
- `npm audit --audit-level=critical` has to keep passing.

**For the human**
- Before ticking `ready`: queue sessions aren't allowed to install from the network, and this item needs new packages. Either allow installs for this item, or add the packages to the repo first.
- When this merges, fill in the [[MyWebsite]] repo note, which only you edit: `test: npm test`, `lint: npm run lint`, `demo: npm run demo`. Then remove its "Gaps in the gate" line about them. Until then, the gate doesn't run these commands.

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
