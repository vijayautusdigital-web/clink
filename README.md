# Clink N Co — Netlify + Decap CMS

## Netlify build settings
- Build command: `npm run build`
- Publish directory: `dist`
- Production branch: `main`

## Upload correctly to GitHub
Upload the **contents of this folder** to the top level (root) of the GitHub repository.
Do not upload the outer folder as a nested directory. The repository root must show:
`build.js`, `package.json`, `netlify.toml`, `content/`, `templates/`, `admin/`, `assets/`.

The required product data file is `content/products.json`.
This package includes it. `build.js` now also handles a missing JSON content file safely rather than crashing, but an empty fallback means the corresponding products/blogs will not appear until the content file is restored.

## Important repository check
Open `admin/config.yml` and confirm `backend.repo` exactly matches the GitHub repository owner/name and `backend.branch` matches the deployed branch.
If your repository URL is `https://github.com/OWNER/REPO`, use `repo: OWNER/REPO`.

## CMS
Open `https://YOUR-NETLIFY-SITE.netlify.app/admin/` after successful deployment.
Configure GitHub OAuth for Decap CMS separately in Netlify. Never put OAuth client secrets in this ZIP or GitHub.
