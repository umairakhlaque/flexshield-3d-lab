# FLEXSHIELD 3D Concept Lab — GitHub Pages bundle

Independent preview package. **No files from `flexshield-si` are modified.**

## Publish using an empty public repository

1. Create a **new public repository** named `flexshield-3d-lab` under the `umairakhlaque` GitHub account. Do not initialize it with a README.
2. Upload the **contents of this folder** to the repository root, including `.nojekyll`, `index.html`, `option-a/`, `option-b/`.
3. Under GitHub **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then save.
4. Open `https://umairakhlaque.github.io/flexshield-3d-lab/` after GitHub Pages reports the deployment as successful.

The repository name is embedded in Option A asset paths. To choose a different repository name, replace `/flexshield-3d-lab/` in all text files under option-a with your chosen path before publishing.

This bundle is intended as a preview, not production code. Option B downloads Three.js through jsDelivr; it needs internet. Search-engine indexing is discouraged via robots.txt and noindex. A *public* GitHub Pages site is nevertheless publicly accessible, so do not upload secrets or confidential information.

## Test locally

Run `python3 -m http.server 8000` from a parent directory containing a folder named `flexshield-3d-lab`; this mimics the deployment base path. For Option B alone you can serve the option-b directory directly.
