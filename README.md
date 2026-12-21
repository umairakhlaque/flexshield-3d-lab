# FLEXSHIELD 3D Concept Lab

Isolated preview repository for two Kimi-generated interactive 3D Intelligent Enterprise Engine concepts. **This project is entirely separate from the production `flexshield-si` website.**

## Ready-to-upload build

The prepared static site archive is available in the ChatGPT conversation as `FLEXSHIELD_3D_Lab_GitHub_Pages_Ready.zip`. **Extract it and upload its contents into this repository root** (not the ZIP file by itself). In particular, the following are necessary:

- `index.html` — side-by-side comparison page
- `option-a/` — React/Next.js exported preview, including its `_next`, images and GLB files
- `option-b/` — standalone Three.js preview, including its GLB files
- `.nojekyll` — preserve Next.js asset paths
- `robots.txt` — request that search engines not index this experimental demo

This repo includes a GitHub Actions workflow to publish the repository root to Pages after the files are uploaded.

## Pages setup

1. For **GitHub Free**, make the repository **Public** in Settings → General → Change repository visibility. Public previews are viewable by anyone; `robots.txt` is not access control.
2. In **Settings → Pages → Build and deployment**, choose **GitHub Actions** as source.
3. Upload the extracted preview files (via Add file → Upload files, or Git locally), commit to `main`.
4. Open **Actions → Publish 3D Concept Lab to GitHub Pages** and ensure the job completes.
5. The expected address is https://umairakhlaque.github.io/flexshield-3d-lab/ .

**Do not change any settings or files in the live FLEXSHIELD repository.**

## Verification

Check both full-screen previews on desktop and mobile. Check developer console for missing GLB files, failed Three.js CDN requests, broken asset prefixes, and WebGL incompatibilities. The assets are experimental and publishing workflow success alone does not guarantee both demos render correctly.
