# tomimulhartono.github.io

Source for [tomimulhartono.github.io](https://tomimulhartono.github.io/), built with
[Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme
and deployed to GitHub Pages by GitHub Actions.

## Requirements

- Hugo **0.170.1** (standard edition is enough; the theme needs >= 0.158.0)
- Git (the theme is a submodule)

## Local development

```sh
git clone --recurse-submodules https://github.com/tomimulhartono/tomimulhartono.github.io.git
cd tomimulhartono.github.io
hugo server            # http://localhost:1313
hugo build --gc --minify --panicOnWarning   # same checks as CI
```

## Structure

| Path | Purpose |
| --- | --- |
| `hugo.toml` | Site configuration (menus, params, privacy, markup) |
| `content/posts/` | Posts. Categories: `Projects`, `Security`, `Certifications` |
| `content/categories/`, `content/tags/` | Term pages, including aliases that keep old taxonomy URLs working |
| `content/search.md`, `content/archives.md` | Search and archive pages |
| `layouts/_partials/extend_head.html` | Content Security Policy and referrer policy |
| `layouts/_partials/footer.html` | Footer override (credit line removed) |
| `layouts/_markup/render-link.html` | Link hook: external links get `noopener noreferrer`, unsafe schemes are blocked |
| `layouts/rss.xml` | RSS override without the generator tag |
| `assets/css/extended/custom.css` | Site-specific styling on top of the theme |
| `static/` | Favicons and post images (`/images/...`) |
| `archetypes/default.md` | Template for new posts |

## New post

```sh
hugo new content posts/my-post.md
```

Fill in `title`, `description`, `summary`, `categories` (one of the three above), `tags`,
and `cover.image` (used for social previews), then set `draft: false`.

## Updating

- **Hugo:** bump `HUGO_VERSION` and `HUGO_SHA256` in `.github/workflows/hugo.yaml`
  (checksum from the release's `hugo_<version>_checksums.txt`).
- **Theme:** `git -C themes/PaperMod fetch && git -C themes/PaperMod checkout <commit>`, then commit the submodule pointer.
- **Actions:** pinned to commit SHAs; update the SHA and the version comment together.

## Security notes

GitHub Pages cannot set custom response headers, so the CSP is delivered as a `<meta>` tag.
`frame-ancestors` cannot be set that way, and the theme's inline scripts require
`script-src 'unsafe-inline'`; all third-party origins are still blocked. For full header
control (CSP via headers, `frame-ancestors`, `Permissions-Policy`), the site would need a
proxy/CDN in front of it.
