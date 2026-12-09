# Konstantinos Bougiatiotis — personal website

Source of [kbogas.github.io](https://kbogas.github.io), built with [Jekyll](https://jekyllrb.com/) on top of the [al-folio](https://github.com/alshedivat/al-folio) theme.

## Content

- `_pages/` — static pages (home, publications, projects, news, CV, impressum)
- `_news/` — short news/announcement entries
- `_projects/` — project cards grouped by category
- `_bibliography/papers.bib` — publications rendered with jekyll-scholar
- `_data/` — socials, coauthors, venues and CV data
- `assets/` — images, CSS, JS and other static assets

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000. The generated site is written to `_site/` (ignored by git).

## Deployment

Pushing to `main`/`master` triggers `.github/workflows/jekyll.yml`, which builds the site and deploys it to GitHub Pages.

## License

Theme content is available under the [MIT License](https://github.com/alshedivat/al-folio/blob/main/LICENSE).
