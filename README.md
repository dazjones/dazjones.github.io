# Northstave

A standalone Hugo site with its own layouts and modernist visual identity. No theme, JavaScript, external fonts or package manager is required.

## Local development

Use Hugo 0.173.2 (the version pinned in the GitHub Pages workflow).

```sh
hugo server -D
```

Open http://localhost:1313/. To build for production, run `hugo --minify`.

## Structure

- `content/posts/`: existing articles (unchanged). Their permalink pattern remains `/posts/:slug/`.
- `content/projects/`: future project pages.
- `data/projects.toml`: curated links to existing articles on the project index and homepage.
- `layouts/`: standalone Hugo templates.
- `static/css/northstave.css`: design tokens, responsive layout, typography.
- `static/mark.svg`: new Northstave symbol.
- `.github/workflows/hugo.yaml`: GitHub Pages deployment.