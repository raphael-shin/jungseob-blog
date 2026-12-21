# Blog publishing

Source notes remain outside this repository. Import only files explicitly listed in publishing/selection.json with publish:true. Never scan or copy the entire vault. scripts/import_notes.py preserves the body except the redundant first H1; source author is not the blog author. Dates and stable slugs must survive subsequent imports. Run importer tests and a production Jekyll build before pushing. The daily automation and Hermes mail are separate and must not be changed as part of site work. New local attachments and wiki links must be resolved before importing; fail rather than silently breaking links.

## Homepage design

- Start the post list directly below the navigation and search. Keep the homepage free of hero banners, slogans and extra section headings.
- Keep compact rows with a title, two-line summary, date and category on the left and a small thumbnail on the right, including on mobile. Preserve the thin dividers and vertical padding of 20px per side on desktop and 15px on mobile.
- For new posts, put the main point first in `description` and use accurate `tags`. When a representative image is available, set `image.path` and descriptive `image.alt`. Otherwise omit `image`. The homepage automatically rotates ten engraved thumbnails from `assets/img/thumbnails/` for missing or unavailable images. Keep these defaults out of post front matter.
- Keep content updates separate from layout changes. If editing `_layouts/home.html` or `assets/css/jekyll-theme-chirpy.scss`, check long titles and posts with and without images at desktop and mobile widths.
