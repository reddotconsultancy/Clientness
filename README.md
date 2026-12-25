# Clientness

Website for **Clientness**, consulting that takes agencies from zero to one. Built with Jekyll and made for GitHub Pages.

## Edit the content

| What | Where |
| --- | --- |
| Booking link, WhatsApp, email | `_config.yml` |
| Plans | `_data/plans.yml` |
| Agency case studies (hidden until `result` is filled in) | `_data/agencies.yml` |
| Business case studies | `_data/case_studies.yml` |
| 7 day roadmap | `_data/roadmap.yml` |
| What people get for free | `_data/free.yml` |
| Headline and other page text | `index.html` |
| Look of the site (plain, late 90s style) | `assets/css/main.css` |

Stock photos in `assets/images/stock/` are from Unsplash.

Commit to `main` and GitHub Pages rebuilds the site.

## Preview on your computer

```
bundle install
bundle exec jekyll serve
```

## Good to know

- `url` and `baseurl` are not set, because GitHub Pages fills them in.
- `vercel.json` tells Vercel to build with Jekyll if the project is still connected there.
- `blog/`, `style.css` and `app.js` belong to the earlier Meta Ads site. The blog still works but is not linked from the home page.
- Body copy avoids en dashes and em dashes, except in number ranges.
