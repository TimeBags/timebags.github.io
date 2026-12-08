# timebags.org

The website of [TimeBags](https://github.com/TimeBags/timebags), built with [Hugo](https://gohugo.io/)
and published on GitHub Pages by a GitHub Actions workflow at every push on `master`.

Until December 2026 the site was built with Jekyll 3.9 and the `minima` theme.

## Structure

```
content/_index.md          the About page (home)
content/news/              the news, one Markdown file each
layouts/                   baseof.html, home.html, section.html (news list), page.html (single news), 404.html
assets/css/style.css       the whole stylesheet, no theme or dependencies
static/CNAME               timebags.org
hugo.toml                  site settings, menu, links in the footer
.github/workflows/hugo.yml build and publish
```

## Writing a news item

Create `content/news/<short-name>.md`:

```markdown
---
title: The title
date: 2027-01-15
draft: true          # remove when ready to publish
---

The text, in Markdown.
```

The address will be `/news/2027/<short-name>/`. The news are listed from the newest and published
in the RSS feed at `/feed.xml`.

## Running it locally

```bash
hugo server      # then open http://localhost:1313
```

Hugo **extended** 0.152.2, the same version as in the workflow. To upgrade Hugo, change
`HUGO_VERSION` in `.github/workflows/hugo.yml` and the local installation together.

## Addresses kept from the Jekyll site

| Old address | Now |
|---|---|
| `/news.html` | redirects to `/news/` |
| `/2020/03/01/first-release.html` | redirects to `/news/2020/first-release/` |
| `/2021/01/30/chaining-up-time.html` | redirects to `/news/2021/chaining-up-time/` |
| `/feed.xml` | same address (now RSS instead of Atom) |

The redirects are the `aliases` in the front matter of each page.
