---
folder: "C:/code/LeviJKuhn.github.io"
main_branch: master
kind: web
image:
services: []
setup: npm ci --ignore-scripts
build: npm run build
test: npm test
lint: npm run lint
audit: npm audit --audit-level=critical
demo: npm run demo
---
# MyWebsite

## About
A personal portfolio site, aimed at recruiters first, with playful extras that never get in the way.

- **Live site:** https://levijkuhn.github.io/
- **Repo:** https://github.com/LeviJKuhn/LeviJKuhn.github.io
- **Stack:** Astro 7, static output, strict TypeScript config, npm. `package.json` needs Node 22.23.4 or newer; CI uses Node 24.
- **Deployment:** every push to `master` builds and publishes to GitHub Pages (`.github/workflows/deploy.yml`), so a merge goes live right away.

**Structure**
- `src/pages/`: one file per route. Only `index.astro` so far, a placeholder page.
- `src/layouts/Base.astro`: the HTML shell, page metadata, global styles and color variables.
- `public/`: files served as they are, such as the favicon.
- `tests/`: Playwright tests, run in Chromium against the built site.
- `demo/`: the captioned walkthrough. Its video and screenshots go to `demo-results/`, which git ignores.
- `dist/`, `.astro/` and `node_modules/` are generated and ignored by git.

**Planned, in order**
1. Recruiter content: intro with photo, projects from one Markdown file each, resume with a PDF download, mobile layout.
2. Motion (anime.js) and small playable project demos.
3. A drawing wall backed by Supabase, where only approved drawings are public.

## Conventions
- Put pages in `Base.astro` and pass it a `title` and `description`.
- Use the color variables in `Base.astro` (`--bg`, `--text`, `--muted`), which cover light and dark mode. Keep page-specific styles in that page's `<style>` block.
- Keep it accessible: semantic HTML, keyboard access, visible focus, and respect for reduced-motion settings.
- Motion must never delay the content. The target is a Lighthouse mobile performance score of 90 or higher.
- The rest of the page must work if Supabase is down.
- Never publish a phone number or home address, on the page or in the resume PDF.
- Never commit `.env` files, keys or generated folders.
- Don't change `deploy.yml` or `site` in `astro.config.mjs` unless the work item asks for it.

**Gaps in the gate**
- `audit` fails only on critical findings. At `high` it fails today on Astro's own dependencies (`svgo`, `domutils`), and npm's only fix is a breaking downgrade. Tighten it once Astro updates them.

## Demo notes
- Run `npm run build`, then `npm run preview`, and open http://localhost:4321/.
- No seed data, sign-in or services are needed.
- Check phone and desktop widths, light and dark mode, and moving through the page with the keyboard.
- Today a reviewer should see the name, a one-line intro, "Full site coming soon." and links to GitHub and LinkedIn.
