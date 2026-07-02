# TaikoCon

A community-maintained documentation site about **taiko drum conferences**, gatherings, and resources. Built with [Docusaurus](https://docusaurus.io/) and hosted on GitHub Pages.

## Adding content

All content lives under `docs/` as Markdown files. The sidebar is generated automatically.

### Add a new page

1. Pick a section (`docs/conferences/`, `docs/groups/`, `docs/resources/`, ...).
2. Copy the matching template from `docs/_templates/` (e.g. `conference.md`).
3. Rename it to your slug (e.g. `docs/conferences/european-taiko-gathering.md`).
4. Edit the frontmatter (`title`, `sidebar_position`, `description`) and the body.
5. Commit and push — the site rebuilds automatically.

### Add a new section

1. Create a folder under `docs/`, e.g. `docs/workshops/`.
2. Add a `_category_.json`:
   ```json
   {
     "label": "Workshops",
     "position": 6,
     "link": { "type": "generated-index" }
   }
   ```
3. Drop pages into the folder. They'll show up in the sidebar automatically.

## Local development

Requires **Node.js 20+**.

```bash
npm install
npm start
```

Opens http://localhost:3000 with live reload.

## Build

```bash
npm run build     # static site → ./build
npm run serve     # preview the built site locally
```

## Deployment

Pushes to `main` trigger `.github/workflows/deploy.yml`, which builds the site and publishes it to GitHub Pages.

**One-time setup on GitHub:**

1. In the repo settings → **Pages**, set **Source** to **GitHub Actions**.
2. In `docusaurus.config.js`, replace `GITHUB_USER` with your GitHub username (and `REPO_NAME` if you rename the repo).

## Customizing the look

- **Colors, fonts** — edit CSS variables in `src/css/custom.css` (see [Infima docs](https://infima.dev/) for the full list).
- **Logo, favicon** — replace files in `static/img/` and update `themeConfig.navbar.logo` in `docusaurus.config.js`.
- **Nav bar links, footer, site title** — edit `docusaurus.config.js`.
- **Deeper layout changes** — swizzle a theme component: `npm run swizzle @docusaurus/theme-classic <ComponentName>`.
