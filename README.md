# [Junjie (Jimmy) Ma](https://jimmy-ma.com)

| Page | Source |
| --- | --- |
| About | `_pages/about.md`, `_data/socials.yml`, `assets/img/prof_pic.jpg` |
| Teaching | `_pages/teaching.md` |
| Research | `_pages/research.md` lists `@article` entries from `_bibliography/papers.bib` |

Add journal papers as `@article` with their publication year, month and DOI. Drafts and preprints stored as `@misc` stay off the page.

All three pages share `_layouts/academic.liquid`. The old `/publications/` and `/cv/` links lead to Research and the PDF.

## Preview and publish

Run `bundle install`, `npm ci` and `bundle exec jekyll serve` to preview locally. Pushing site changes to `main` builds the site and publishes it to `gh-pages` through GitHub Actions. Keep `CNAME` set to `jimmy-ma.com`.

Built with [al-folio](https://github.com/alshedivat/al-folio) under the [MIT license](LICENSE). Site content © Junjie (Jimmy) Ma.
