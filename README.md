# Maple Tree Childminding website

Source for the Maple Tree Childminding website, built with [Jekyll](https://jekyllrb.com/) and hosted free on GitHub Pages. GitHub builds the site on every push to `main`, so day-to-day changes are just edits to Markdown or HTML files.

Live site: https://mapletreechildminding.co.uk/

## Where things are

| What | Where |
|---|---|
| Pages | `index.html`, `about.md`, `a-day-with-us.md`, `starting-with-us.md`, `policies.html`, `local-offer.md`, `testimonials.md`, `contact.md`, `privacy.md` |
| Policy document links | `_data/policies.yml` (replace each `url: "#"` with the Google Drive share link) |
| Site settings, email and phone | `_config.yml` |
| Header, footer, page layout | `_includes/`, `_layouts/` |
| Styles | `assets/css/style.css` |
| Logo and images | `assets/images/` |

## Common edits

- **Change the hourly rate**: search for `£7.50` in `index.html` and `starting-with-us.md`.
- **Add or replace a policy link**: edit `_data/policies.yml`. Links set to `#` show as "link coming soon".
- **Enquiries**: the site uses a plain `mailto:` link. There is no form or backend.

## Custom domain

The site is served on `mapletreechildminding.co.uk`. These are the steps that were used to set it up:

1. Add a `CNAME` file containing `mapletreechildminding.co.uk`.
2. In `_config.yml` set `url: "https://mapletreechildminding.co.uk"` and `baseurl: ""`, and update `robots.txt`.
3. At the domain registrar add the four GitHub Pages `A` records (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) for `@` and a `CNAME` for `www` pointing to `martynfagg.github.io.`
4. In the repo's Settings, then Pages, enter the custom domain and turn on Enforce HTTPS.

## Previewing locally

Needs Ruby.

```bash
bundle install
bundle exec jekyll serve --livereload
```
