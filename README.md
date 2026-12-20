# Junjie (Jimmy) Ma — Academic Website

Personal academic website of Junjie (Jimmy) Ma, built with the open-source [al-folio](https://github.com/alshedivat/al-folio) Jekyll template and published with GitHub Pages at <https://jimmy-ma.com>.

## Editing the site

- **About / homepage:** `_pages/about.md`
- **Research:** `_pages/research.md`
- **Publications:** add BibTeX entries to `_bibliography/papers.bib`
- **Teaching:** `_pages/teaching.md`
- **CV:** edit `_data/cv.yml`; replace `assets/pdf/JunjieMa_CV.pdf` for the downloadable PDF
- **Social links:** `_data/socials.yml`
- **Site title, description, URL:** `_config.yml`
- **Photo:** `assets/img/prof_pic.jpg`

## Publishing

Push changes to the `main` branch. The GitHub Actions workflow in `.github/workflows/deploy.yml` builds the site and publishes the result to the `gh-pages` branch. GitHub Pages serves that branch at the custom domain `jimmy-ma.com` (configured through the `CNAME` file and the repository's Pages settings).

Do not edit the `gh-pages` branch directly; it is overwritten on every deployment.

## Local preview

With Ruby 3.x and Bundler installed:

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://127.0.0.1:4000>.

## License

The al-folio template is MIT-licensed (see `LICENSE`). Site content © Junjie (Jimmy) Ma.
