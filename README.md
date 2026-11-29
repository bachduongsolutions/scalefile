# ScaleFile Website (Hugo)

Landing page, **ScaleFile Personal (APK)** download page, **Privacy Policy**, and **Support** site built with [Hugo](https://gohugo.io/) for deployment to `https://bachduongsolutions.github.io`.

## Preview Locally

```bash
cd website
hugo server -D
```
Open `http://localhost:1313` in your browser.

## Build Static Site

```bash
cd website
hugo --gc --minify
```
The compiled static site is output to `website/public/`.

## Update APK / Store Links

Edit `website/hugo.toml` under `[params]`:
- `playStoreUrl`: Google Play listing URL
- `personalApkUrl`: Direct download link for ScaleFile Personal `.apk`
- `personalApkVersion`: Displayed version badge (e.g. `v1.0.0`)

## Deploy to `https://bachduongsolutions.github.io/scalefile/`

1. Create repository `bachduongsolutions/scalefile` on GitHub.
2. Copy the contents of `website/` into that repository root, and place `deploy-github-pages.yml` at `.github/workflows/hugo.yml`.
3. In GitHub **Settings → Pages**, set **Source** to **GitHub Actions**.
4. Push to `main` — your site goes live at:
   - Home: `https://bachduongsolutions.github.io/scalefile/`
   - Personal APK: `https://bachduongsolutions.github.io/scalefile/personal/`
   - Privacy Policy (for Google Play & App Store): `https://bachduongsolutions.github.io/scalefile/privacy-policy/`
   - Support: `https://bachduongsolutions.github.io/scalefile/support/`
