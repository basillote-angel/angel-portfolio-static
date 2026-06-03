# Angel Rose Basillote Portfolio - Static Version

This folder is the pure static version of the portfolio. It does not require Laravel, PHP, Composer, a database, or a build step.

## Open directly

You can open index.html directly in a browser using ile://.

## Preview locally

```powershell
npx serve . -l 4173
```

Open http://localhost:4173.

## Deploy to Vercel

Deploy this folder directly. Vercel will serve the existing static files.

## Deploy to Netlify

Drag and drop this folder into Netlify, or connect this folder as the publish directory. No build command is required.

## Notes

- Main page: `index.html`
- Project pages: `projects/*/index.html`
- Assets: `build/` and `images/`
- This is static, so there is no backend, database, PHP route, or Laravel runtime.
- The resume link points to `/documents/resume.pdf`; add that file if you want the download button to work.

