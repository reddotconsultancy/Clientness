# Clientness

Website for **Clientness**, consulting that takes agencies from zero to one. Built with Jekyll and made for GitHub Pages.

## Edit the content

| What | Where |
| --- | --- |
| Booking link, email, Instagram | `_config.yml` |
| Case studies | `_data/case_studies.yml` |
| 30 day plan | `_data/steps.yml` |
| Client quotes | `_data/quotes.yml` |
| Questions | `_data/faq.yml` |
| Ad gallery | `_data/ads.yml` and `assets/images/site/` |
| Headline, about and other page text | `index.html` |
| Look of the site (old static page, lightly modernised) | `assets/css/main.css` |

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
