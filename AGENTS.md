# AGENTS.md

GitHub Pages (Jekyll, GitHub-hosted) site. No build/test/lint tooling, no package manifest, no CI, no local preview setup. Changes are verified only after pushing to GitHub Pages.

## Jekyll / theme

- `_config.yml` pins the theme via `remote_theme: jekyll/minima` at an exact commit hash plus the `jekyll-remote-theme` plugin. The theme is not vendored, so overrides must use minima's names: layout `base`, hook includes `custom-head.html` and `footer.html` (not `head-custom.html`).
- `_layouts/page.html` and `_layouts/post.html` set `layout: base` and render only `{{ content }}` inside `.post-content` (no page-title or post-meta header). `_includes/footer.html` is fully commented out to hide minima's footer.
- `index.md` uses minima's `layout: home` (post list). Excerpt separator is `<!--more-->`; timezone `Asia/Tokyo`.
- `_config.yml` excludes `AGENTS.md` and `README.md` from the published site.
- Pages are Markdown with front matter `layout: page` and `title: <title>` (see `docs/about.md`, `docs/knowledge.md`). Posts go in `_posts/YYYY-MM-DD-<slug>.md`.

## Markdown extras are client-side JS, not plugins

`_includes/custom-head.html` (minima's head hook) injects all site-wide features:

- `alerts.html` → GitHub-style blockquote alerts (`[!NOTE]`, `[!TIP]`, ...). Kramdown does not render these natively; the include styles and transforms them in the browser.
- `copy-button.html` → copy button on every `<pre>`.
- mermaid 11.4.1 from jsdelivr CDN → fenced ` ```mermaid ` blocks in pages/posts render as diagrams.

Add new site-wide features here, not as Jekyll plugins (GitHub Pages only allows a whitelisted set; only `jekyll-remote-theme` is in use).

## Static bundles (not Jekyll-processed content)

- `webadb-tool/` — prebuilt Vite bundle ("bridge" WebUSB ADB console). Hashed asset filenames under `assets/`, including a binary payload `assets/server-*.bin`. HTML references absolute paths `/webadb-tool/...`. Do not hand-edit; replace the whole directory from a build elsewhere.
- `markdown-preview/index.html` — standalone single-file tool. Loads marked, highlight.js, DOMPurify, and mermaid from jsdelivr at `@latest` (versions unpinned).
