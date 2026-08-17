# dhiaamejdi.github.io

Personal research site (Academic Pages / Jekyll). Key content lives in:

- `_pages/about.md` — homepage (thesis, pillars, research experience, artifacts, honors)
- `_pages/research.md` — research statement
- `_pages/artifacts.md` — research artifacts with roles
- `_pages/awards.html`, `_pages/teaching.html`, `_pages/cv.md`
- `_publications/*.md` — one file per paper (fields: `status`, `status_kind` = review|published, `paperurl`, `codeurl`, `doiurl`)
- `assets/css/research.css` — custom components (loaded from `_includes/head/custom.html`)
- `files/` — PDFs (papers, résumé)

Build locally with `bundle exec jekyll serve`; GitHub Pages builds automatically on push.
