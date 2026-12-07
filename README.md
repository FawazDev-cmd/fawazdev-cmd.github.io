# Fawaz Sobowale Portfolio

Portfolio for Fawaz Sobowale, an AI/ML and software engineer. Includes independent projects in document intelligence, ML inference, AI automation, and backend systems.

## Website

https://fawazdev-cmd.github.io/

## Featured work

- [LoreForge](https://github.com/FawazDev-cmd/loreforge): document retrieval and grounded answers.
- [Fraud Detection API](https://github.com/FawazDev-cmd/Fraud-Detection-API): scikit-learn inference behind FastAPI.
- [SentinelStream](https://github.com/FawazDev-cmd/sentinelstream): event processing and deterministic incident detection.
- [Community Intelligence Agent](https://github.com/FawazDev-cmd/community-intelligence-agent): Slack AI automation with reviewed outputs.

## Live application

[LoreForge](https://loreforge-jade.vercel.app/) · demo access code: `loreforge-demo-2026`

## Local preview

Serve this directory with a static HTTP server, for example:

```sh
python -m http.server 8000
```

Open http://localhost:8000. No build or package installation is required.

## Structure

- `index.html`: content, metadata, and accessible navigation.
- `style.css`: responsive styling and reduced-motion support.
- `index.js`: mobile navigation, active section links, and optional animations.
- `assets/`: portrait, project screenshots, and downloadable résumé and CV.

Fonts, icons, and optional GSAP animations use external CDNs. All four projects and their links remain visible without JavaScript or GSAP. The résumé and CV are downloadable from the site. Before publishing this update, compare those PDF assets against the latest approved career documents and replace any outdated versions; do not assume the files in the repository are current.

## Publishing and rollback

GitHub Pages is the preferred portfolio address. GitHub Pages is enabled for this repository; verify the Pages deployment after merging source changes. The website metadata and profile README use the GitHub-hosted URL.

Use reviewed commits and pull requests. To undo an applied change, revert its merge or squash commit on a new branch, verify the result, and redeploy through the same hosting setup. Avoid force-pushing shared history.
