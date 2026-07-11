# Clientness

Marketing website for **Clientness**, a performance driven Meta (Facebook and Instagram) Ads agency for small and medium businesses.

Live site: https://clientness.vercel.app

## Tech

Static HTML, CSS and vanilla JavaScript. No build step. Deployed on Vercel from the `main` branch.

## Project structure

```
.
├── index.html              Home page
├── style.css               All site styles
├── app.js                  Sliders, counters, lightbox, FAQ, etc.
├── robots.txt              Crawler rules
├── sitemap.xml             All page and blog URLs
│
├── talk-to-expert/         "Talk to an Expert" contact page
├── tos/                     Terms of Service
├── privacy/                Privacy Policy
├── refund/                 Refund Policy
│
├── blog/                   Blog section
│   ├── index.html          Blog index
│   └── <post-slug>/        One folder per post (clean URLs)
│
└── assets/
    └── images/
        ├── logo/           Logos and favicon
        ├── ad-creatives/   Ad creative showcase images
        ├── case-studies/   Client case study images
        └── ad-results/     Meta Ads dashboard result images
```

## Conventions

- Image files use descriptive, lowercase, hyphenated names (for example `meta-ads-case-study-01.png`), never random export hashes.
- Every image has descriptive `alt` text for accessibility and SEO.
- Each page includes meta description, canonical, Open Graph and Twitter tags.
- Blog posts include BlogPosting, FAQPage and BreadcrumbList structured data.
- Body copy avoids en dashes and em dashes.

## SEO and AEO

- `sitemap.xml` lists every page and blog post.
- Structured data (JSON-LD) is used across the site for rich results and AI answer engines.
- Update the domain in canonical, Open Graph, sitemap and schema URLs if the site moves to a custom domain.
