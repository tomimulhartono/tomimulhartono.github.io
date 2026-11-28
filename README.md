<div align="center">

<img src="docs/screenshots/banner.png" alt="tomimulhartono.github.io" width="100%">

### My personal site: security write-ups, project notes and certifications

[![Visit the site](https://img.shields.io/badge/visit-tomimulhartono.github.io-60a5fa?style=for-the-badge&logo=githubpages&logoColor=white)](https://tomimulhartono.github.io/)
[![Deploy](https://img.shields.io/github/actions/workflow/status/tomimulhartono/tomimulhartono.github.io/hugo.yaml?style=for-the-badge&label=deploy&logo=githubactions&logoColor=white)](https://github.com/tomimulhartono/tomimulhartono.github.io/actions/workflows/hugo.yaml)

![Hugo](https://img.shields.io/badge/Hugo_0.170.1-FF4088?style=flat-square&logo=hugo&logoColor=white)
![PaperMod](https://img.shields.io/badge/theme-PaperMod-1f2937?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white)

</div>

---

## 📸 Screenshots

<img src="docs/screenshots/home.png" alt="Home page in light and dark mode" width="100%">

<img src="docs/screenshots/pages.png" alt="A post with table of contents, and the search page" width="100%">

<div align="center">
<img src="docs/screenshots/mobile.png" alt="Mobile home, post and dark mode" width="80%">
</div>

## ✨ What's inside

| Section | What you'll find |
| --- | --- |
| 🧪 **Projects** | Case studies of systems I have built, such as WebGIS, public-service and integration platforms |
| 🛡️ **Security** | Hands-on write-ups: T-Pot honeypot, GoPhish, malware analysis, VulnHub, alerting with Grafana, Slack and Jira |
| 🎓 **Certifications** | A running record of courses and certifications, with credential links |
| 🗂️ **Archive** | Every post grouped by year and month |
| 🔎 **Search** | Instant client-side search across all posts |

Plus: light and dark mode, reading time, table of contents, RSS, and social links (LinkedIn, GitHub, HackTheBox).

## 🧭 How it is built and deployed

```mermaid
flowchart LR
    W["Write a post<br/>content/posts/*.md"] --> P["git push<br/>to master"]
    P --> A["GitHub Actions<br/>Hugo 0.170.1 (pinned SHA-256)"]
    A -->|"hugo build --gc --minify<br/>--panicOnWarning"| ART["Static site<br/>artifact"]
    ART --> GP["GitHub Pages<br/>tomimulhartono.github.io"]
```

## 🚀 Local development

Requirements: Hugo **0.170.1** (the standard edition is enough; the theme needs >= 0.158.0) and Git (the theme is a submodule).

```sh
git clone --recurse-submodules https://github.com/tomimulhartono/tomimulhartono.github.io.git
cd tomimulhartono.github.io
hugo server                                  # http://localhost:1313
hugo build --gc --minify --panicOnWarning    # same checks as CI
```

### Writing a new post

```sh
hugo new content posts/my-post.md
```

Fill in `title`, `description`, `summary`, `categories` (one of `Projects`, `Security`, `Certifications`), `tags` and `cover.image` (used for social previews), then set `draft: false`.

## 📁 Structure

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

## 🔄 Updating

- **Hugo:** bump `HUGO_VERSION` and `HUGO_SHA256` in `.github/workflows/hugo.yaml` (checksum from the release's `hugo_<version>_checksums.txt`).
- **Theme:** `git -C themes/PaperMod fetch && git -C themes/PaperMod checkout <commit>`, then commit the submodule pointer.
- **Actions:** pinned to commit SHAs; update the SHA and the version comment together.

## 🔒 Security notes

GitHub Pages cannot set custom response headers, so the CSP is delivered as a `<meta>` tag. `frame-ancestors` cannot be set that way, and the theme's inline scripts require `script-src 'unsafe-inline'`; all third-party origins are still blocked. For full header control (CSP via headers, `frame-ancestors`, `Permissions-Policy`), the site would need a proxy or CDN in front of it.
