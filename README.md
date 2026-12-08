# tree-list.com

The website for **Treelist: Tree Log & Life List**, a private tree journal for iPhone.

**Live site:** [tree-list.com](https://tree-list.com)

| Page | Address | Used for |
|---|---|---|
| Home | [tree-list.com](https://tree-list.com/) | What the app does |
| Support | [tree-list.com/support/](https://tree-list.com/support/) | App Store support URL, contact and common questions |
| Privacy Policy | [tree-list.com/privacy/](https://tree-list.com/privacy/) | App Store privacy policy URL |

## About Treelist

Treelist lets you log the trees around you in a couple of taps, keep a life list the way birders do, and follow each tree through the seasons. It's private by default: there's no account and no tracking, and your trees stay on your iPhone or in your own iCloud. The app itself is coming soon to the App Store.

## How the site is built

It's plain HTML and CSS with a little inline JavaScript. There's no build step, framework or tracking.

```
index.html           Home
support/index.html   Support
privacy/index.html   Privacy policy
404.html             Page not found
styles.css           All styles
icon.png, favicon.png, apple-touch-icon.png
CNAME                Custom domain for GitHub Pages
.nojekyll            Serve files as-is (no Jekyll processing)
```

- **Light and dark mode.** The site follows the device's appearance. The **Auto / Light / Dark** switch in the header overrides it and remembers the choice in the browser (`localStorage`). A small script in each page's `<head>` applies the saved choice before the page draws, so there's no flash. Colors use the CSS `light-dark()` function.
- **Phones and computers.** Layouts use flexible grids and container queries, so they adapt to any screen width. The privacy table becomes stacked cards on narrow screens.
- **Accessibility.** Sizes are in `rem` and `em`, so the browser's text size setting scales everything. Links and buttons are at least 44 points tall. There's a skip link and visible focus outlines. Status is never shown by color alone. Without JavaScript, everything works except the appearance switch, which is hidden.

### Editing

The header, footer and appearance script are repeated in each page. If you change one, change them all.

To preview locally, run this from the repo folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Hosting

GitHub Pages serves the `main` branch from the repo root, with HTTPS. The domain's DNS is at Squarespace: A and AAAA records for the bare domain point to GitHub Pages, and `www` is a CNAME to `gtharp.github.io`.

## Contact

[support@tree-list.com](mailto:support@tree-list.com)

© 2026 Treelist. iPhone and iCloud are trademarks of Apple Inc.
