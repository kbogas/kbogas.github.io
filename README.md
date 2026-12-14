# Konstantinos Bougiatiotis — personal website

Source of [kbogas.github.io](https://kbogas.github.io), built with [Jekyll](https://jekyllrb.com/) on top of the [al-folio](https://github.com/alshedivat/al-folio) theme.

## Content

- `_pages/` — static pages (home, publications, projects, news, CV, impressum)
- `_news/` — short news/announcement entries
- `_projects/` — project cards grouped by category
- `_bibliography/papers.bib` — publications rendered with jekyll-scholar
- `_pages/cv.md` — academic profile and supervision
- `_data/socials.yml` — Google Scholar and GitHub identifiers
- `assets/folio/` — portfolio styles, scripts, local Albert Sans font and network illustration

The homepage shows the five latest news items, papers marked `selected={true}` and projects with a `map_label`. Keep three map labels for the three positions around the portrait.

## Local development

Use Ruby 3.3, Bundler and ImageMagick.

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000. The generated site is written to `_site/` (ignored by git).

## Deployment

Choose **GitHub Actions** as the Pages source. Pushing to `main`/`master` triggers `.github/workflows/jekyll.yml`, which builds the site and deploys it to GitHub Pages. To check the deployment build locally, run `JEKYLL_ENV=production bundle exec jekyll build`.

## License

Theme content is available under the [MIT License](https://github.com/alshedivat/al-folio/blob/main/LICENSE).
