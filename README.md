# [Junjie (Jimmy) Ma](https://jimmy-ma.com)

| Page | Source |
| --- | --- |
| About | `_pages/about.md`, `_data/socials.yml`, `assets/img/prof_pic.jpg` |
| Teaching | `_pages/teaching.md` |
| Research | `_pages/research.md` lists journal articles and arXiv preprints from `_bibliography/papers.bib` |

Add journal papers as `@article` with their publication year, month and DOI. Add arXiv preprints as `@misc` with an `arxiv` field containing the identifier. Other `@misc` entries stay off the page.

The site uses the standard al-folio About and Page layouts. The old `/publications/` and `/cv/` links lead to Research and the PDF.

## Preview and publish

Run `bundle install`, `npm ci` and `bundle exec jekyll serve` to preview locally. Pushing site changes to `main` builds the site and publishes it to `gh-pages` through GitHub Actions. Keep `CNAME` set to `jimmy-ma.com`.

Built with [al-folio](https://github.com/alshedivat/al-folio) under the [MIT license](LICENSE). Site content © Junjie (Jimmy) Ma.
