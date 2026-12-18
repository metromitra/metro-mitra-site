# Metro Mitra website

One static page (`index.html`) in Marathi and English: what the app does, the privacy policy and
the support email. It loads nothing from other websites and sets no cookies.

Before publishing, replace `support@metromitra.example` with the real address, here and in
`PRIVACY.md`.

Links the app can use (put them in `app.json` → `expo.extra`):

- `privacyPolicyUrl`: `<site address>/#privacy`
- `supportEmail`: the same address as on the page

## GitHub Pages

GitHub Pages can publish only the repository root or a `docs/` folder from a branch, not
`site/`. So either:

- use a GitHub Actions workflow that uploads `site/` (`actions/upload-pages-artifact` with
  `path: site`), or
- copy the contents of `site/` to a `docs/` folder and choose `/docs`.

`.nojekyll` stops GitHub from processing the files.

## Azure Static Web Apps

Create a Static Web App with build preset **Custom**, app location `site`, no output location and
no API. `staticwebapp.config.json` adds security headers.
Site live.
