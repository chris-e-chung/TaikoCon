---
title: Contributing
sidebar_position: 2
---

# Contributing to TaikoCon

TaikoCon is written in Markdown. Every page you see is a `.md` file in the `docs/` directory of the [GitHub repository](https://github.com/chris-e-chung/TaikoCon).

## Add a new page

1. Pick the right section under `docs/` (e.g. `docs/conferences/` for a new conference).
2. Copy [`docs/_templates/conference.md`](https://github.com/chris-e-chung/TaikoCon/blob/main/docs/_templates/conference.md) and rename it, e.g. `my-conference.md`.
3. Fill in the frontmatter and content.
4. Commit the file (or open a pull request). The site rebuilds automatically.

## Add a new section

1. Create a new folder under `docs/`, e.g. `docs/workshops/`.
2. Add a `_category_.json` inside it:
   ```json
   {
     "label": "Workshops",
     "position": 5,
     "link": { "type": "generated-index" }
   }
   ```
3. Add pages. The sidebar picks them up automatically.

## Run the site locally (optional)

```bash
npm install
npm start
```

Then open http://localhost:3000. The site hot-reloads as you edit files.

## Build the site

```bash
npm run build
```

Produces the static site under `build/`. GitHub Actions runs this on every push to `main`.
