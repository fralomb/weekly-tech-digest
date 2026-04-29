# Weekly Tech Digest

A weekly, source-verified digest covering:

- Kubernetes & CNCF
- AWS
- Artificial Intelligence
- Solution Architecture

Built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme (consumed as a Hugo Module). Published to GitHub Pages via GitHub Actions.

A new post is published every Monday morning by an automated agent that researches authoritative sources and dedupes against previous posts.

## Local development

PaperMod is declared as a Hugo Module in `hugo.toml` and resolved via `go.mod` — no git submodule, no manual clone. To preview locally you need both Hugo (extended) and Go installed:

```bash
hugo mod get -u
hugo server -D
```

## Adding a post manually

```bash
hugo new posts/$(date +%F)-my-post.md
```

## Layout

- `content/posts/` — the digest entries (one Markdown file per week)
- `archetypes/default.md` — front matter template
- `.github/workflows/hugo.yml` — build & deploy pipeline
- `hugo.toml` — site configuration
