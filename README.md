# Kamildex Apps

Public pages for all Kamildex apps: privacy policies, terms, support pages and any
other page an app needs to link to. Static files, hosted on Cloudflare Pages, no build
step.

## Structure

One folder per app, one folder per page. The folder path is the page's URL.

```
<app-name>/
├── privacy/index.html    → /<app-name>/privacy/
├── terms/index.html      → /<app-name>/terms/
├── support/index.html    → /<app-name>/support/
└── assets/               → images and files for this app
```

To add an app or a page, create the folders and push. Nothing else to update.

## Not indexed

The whole site is kept out of Google and other search engines by
`X-Robots-Tag: noindex` in `_headers`. It applies to every file automatically,
including future ones.

- Do not remove that line from `_headers`.
- Do not add a `robots.txt` with `Disallow`.
- Pages are still public to anyone with the link, so never commit private files.

## Contact

[kamildex.com](https://kamildex.com) · contact@kamildex.com
