# Migration from Jekyll to Hugo (December 2026)

On 8 December 2026 the website moved from Jekyll to Hugo, and the GitHub account `TimeBags`
became an organization.

## Before

- `TimeBags` was a personal GitHub account with two repositories:
  - `timebags`: the Python application;
  - `website`: the site, Jekyll 3.9 with the `minima` theme and the `jekyll-feed` plugin, built by
    GitHub Pages from the `master` branch, with the custom domain `timebags.org`.
- Content: the About page, the News page and two news items (2020 and 2021), the Atom feed `/feed.xml`.

## The GitHub account becomes an organization

The goal was an organization owned by a personal account (`cisba`) instead of a separate account
with its own password, **keeping the name `TimeBags`**: the name is the project's brand, and leaving
it free would let anyone register `github.com/TimeBags` and publish a fake TimeBags.

GitHub's "Move your work into an organization" wizard was not used: it creates an organization with
a new name and leaves the old account with the old one.

Steps:

1. The personal account `TimeBags` was renamed `TimeBags-old` (Settings → Account → Change username).
2. Immediately after, `cisba` created the organization **TimeBags** (contact `admin@timebags.org`).
3. `TimeBags-old` was invited into the organization, so that it could transfer repositories there.
4. The `timebags` repository was **transferred** (Settings → Danger zone → Transfer) to the organization:
   history, issues and stars are kept, and `github.com/TimeBags/timebags` is again the right address.
5. The site was published in a new repository, `TimeBags/timebags.github.io` (see below);
   the old `website` repository was not transferred.
6. The domain `timebags.org` was verified in the organization (Settings → Pages → Add a domain,
   TXT record in the DNS), so nobody else can use it on GitHub.
7. `TimeBags-old` was removed from the organization and deleted, together with the old `website` repository.

## The site in Hugo

- Same content: About page and the two news items. Changes: in the news items the `#` headings became
  `##` (one `h1` per page, the title); typo fixed: "Few day later" → "A few days later, on January 14".
- Hand-written layouts and stylesheet, no theme and no dependencies, close to the old `minima` look.
- Added: Open Graph previews for sharing, a 404 page, `robots.txt`, `sitemap.xml`.
- Built and published by `.github/workflows/hugo.yml` (Hugo extended 0.152.2) at every push on `main`.
  The first push did not start any build because the workflow still listened on `master`,
  the branch name of the old repository: fixed by switching the workflow to `main`.

Old addresses kept:

| Old address | Now |
|---|---|
| `/news.html` | redirects to `/news/` |
| `/2020/03/01/first-release.html` | redirects to `/news/2020/first-release/` |
| `/2021/01/30/chaining-up-time.html` | redirects to `/news/2021/chaining-up-time/` |
| `/feed.xml` | same address, now RSS instead of Atom |

## Publishing

1. Repository `TimeBags/timebags.github.io`: Settings → Pages → Source: **GitHub Actions**
   (none of the workflows suggested by GitHub: ours is already in the repository).
2. Custom domain removed from the old `website` repository and set in the new one
   (a domain can only belong to one repository).
3. DNS records added (AAAA and `www`), then "DNS check successful" and **Enforce HTTPS**.

## Final DNS

| Name | Type | Value |
|---|---|---|
| @ | A | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| @ | AAAA | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 |
| www | CNAME | timebags.github.io |
| (name given by GitHub) | TXT | domain verification for the TimeBags organization |

Before the migration only the A records existed: the AAAA records (IPv6) and `www` were added.

Not related to the site, keep it: the SPF record `v=spf1 include:spf.efwd.registrar-servers.com ~all`,
which belongs to the registrar's email forwarding for `admin@timebags.org`.

To check the records (here with Cloudflare's resolver, to avoid stale local caches):

```bash
nslookup -type=A timebags.org 1.1.1.1
nslookup -type=AAAA timebags.org 1.1.1.1
nslookup -type=CNAME www.timebags.org 1.1.1.1
nslookup -type=TXT timebags.org 1.1.1.1
```
