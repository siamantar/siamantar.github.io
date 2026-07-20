# siamantar.com

Personal research site. Static HTML, no build step, no JavaScript.

## Before you push: set your domain

Everything is wired to `siamantar.com`. If you buy a different domain, change it
in three places:

```bash
grep -rl 'siamantar.com' . | xargs sed -i '' 's/siamantar\.com/YOURDOMAIN.com/g'   # macOS
grep -rl 'siamantar.com' . | xargs sed -i    's/siamantar\.com/YOURDOMAIN.com/g'   # Linux
```

That covers `CNAME`, `robots.txt`, `sitemap.xml`, and the `citation_*` meta tags.

## Deploy

1. Create a **public** repo named `<username>.github.io`.
2. Push these files to the default branch.
3. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
4. Settings → Pages → Custom domain: enter your domain. Tick **Enforce HTTPS**
   once the certificate is issued (can take up to an hour).

## DNS at your registrar

Apex domain (`siamantar.com`) — four A records:

```
A    @    185.199.108.153
A    @    185.199.109.153
A    @    185.199.110.153
A    @    185.199.111.153
```

And the `www` subdomain:

```
CNAME    www    <username>.github.io.
```

DNS takes anywhere from minutes to a few hours. GitHub verifies the domain before
issuing the HTTPS certificate.

## Adding a paper

Three steps, and all three matter:

1. Drop the PDF in `papers/`.
2. Copy `publications/cold-start-hyperlocal-pm25.html` to a new file and edit the
   `citation_*` meta tags, the title, authors, venue, and abstract.
3. Add an `<article class="rec">` block to `index.html` linking to it.

Do not skip step 2. Google Scholar reads bibliographic metadata from the HTML
landing page. A PDF that no landing page links to via `citation_pdf_url` is
treated as having no metadata at all, and generally will not be indexed.

Do not skip step 3 either. Crawlers discover articles by following links, so a
landing page nothing links to may never be found.

## Getting indexed by Google Scholar

There is no submission form. Scholar discovers sites by crawling. To improve the
odds:

- Keep `robots.txt` permissive and `sitemap.xml` current.
- Submit the domain to Google Search Console (regular Google index feeds Scholar
  discovery).
- Link the site from places already crawled: your ORCID record, LinkedIn, GitHub
  profile, lab page, and email signature. Inbound links from established academic
  domains are the strongest signal a new domain can get.
- Expect weeks to months, not days. New domains have no crawl history.

## After the paper is published

Update the landing page with the DOI and the IEEE Xplore link, and add:

```html
<meta name="citation_doi" content="10.1109/XXXXXXX">
```

IEEE requires the accepted version to carry a full citation to the published work
and a link to the Xplore abstract once it exists.
