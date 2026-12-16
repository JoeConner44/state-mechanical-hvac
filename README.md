# state-mechanical-hvac

## Editing CSS and JS

Pages load `assets/style.min.css` and `assets/main.min.js`. Edit the readable
sources (`assets/style.css`, `assets/main.js`), then regenerate the minified
files before committing:

```bash
npx -y clean-css-cli@5 -o assets/style.min.css assets/style.css
npx -y terser@5 assets/main.js -c -m -o assets/main.min.js
```

## Images

Photos in `images/` are 1200 px wide (hero 1920 px), each with a `.webp`
alongside the `.jpg`. Keep new photos under 150 KB (hero under 300 KB) and
reference them with `<picture>` as the existing pages do.
