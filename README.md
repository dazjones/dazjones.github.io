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

## Migrating an existing checkout

Use a new branch. If Bear Blog is tracked as a Git submodule in your original checkout, remove it with `git rm themes/hugo-bearblog` before copying the new source files. Remove the old `layouts/` directory before copying the new one. Preserve your existing `.git` directory. Check the diff and run the local server before committing.

The existing blog posts, original favicon files, RSS URL and post permalink configuration remain. The tags index is now enabled. The About page and project selections are initial editorial suggestions.

The legacy filename-based link to the Localhost article has a static redirect in `static/posts/`. The full-text RSS feed remains at `/index.xml`.
