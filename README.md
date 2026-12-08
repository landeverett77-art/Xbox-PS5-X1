# Xbox & PS5 Hub — static site

This repository currently publishes two static HTML pages with GitHub Pages:

- `index.html` — Xbox/PS5 cross-play hub interface.
- `index (2).html` — PSn00bSDK information page, published as `psn00bsdk.html`.

## Build and deploy

The **Deploy static site** workflow copies only the two HTML pages into `_site/` and publishes that directory to GitHub Pages when changes are pushed to `main`. It can also be started manually from the Actions tab.

For the first deployment, open **Settings → Pages** and set the build and deployment source to **GitHub Actions**. After the workflow succeeds, the deployment URL appears in the workflow summary and the `github-pages` environment.

## Preview locally

From the repository root, run:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/` for the hub or `http://localhost:8000/index%20(2).html` for the documentation page.

## Current limitations

The hub is a frontend only. Its room/auth API and WebSocket routes must be provided by a separate backend; the example token in the page is a placeholder, not console authentication. Configure a real HTTPS API before relying on those controls. GitHub Pages only hosts the static files and does not provide these endpoints.
