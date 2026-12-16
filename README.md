# Spook Builds — Developer Portfolio

RJ's public developer portfolio, featuring software development, digital solutions and data projects.

## Website

https://spookbuilds.github.io/spookbuilds-portfolio/

## Local preview

Run from the repository root:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000 in a browser.

## Project structure

- `index.html`: portfolio homepage
- `build-archive.html`: earlier learning projects
- `ssq-case-study.html`: Spooks Side Quests technical case study
- `style.css`: shared responsive portfolio styles
- `images/`: original project imagery and optimised web copies
- `public/assets/`: approved logos, background, icons and self-hosted fonts
- `docs/branding/`: brand reference

The HTML entry points remain at the repository root to preserve the existing GitHub Pages URLs. Migration to Cloudflare Pages is a separate task.

The `main` branch is kept stable; changes are prepared on `develop`. Original artwork is preserved alongside optimised web copies. Font licences are included with their respective font families.
