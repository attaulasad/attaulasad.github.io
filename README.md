# Atta Ul Asad — academic homepage

Static single-page site served by GitHub Pages. Plain HTML/CSS, no build step.

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: bio, updates, papers, ongoing work, experience |
| `stylesheet.css` | Jon Barron's stylesheet, plus a small mobile block at the end |
| `images/` | Profile photo, paper thumbnails, favicons |
| `data/AttaUlAsad_CV.pdf` | CV linked from the header |
| `data/second-opinion-or-echo.pdf` | Preprint of *Second Opinion or Echo?* (under review at ACM FAccT 2027) |
| `robots.txt` | Crawl rules. The page is currently `noindex` (hidden from search); see the comment in `index.html` to re-list it |

## Updating

- **CV:** replace `data/AttaUlAsad_CV.pdf` (keep the filename so the link stays valid).
- **Updates:** add a `<li>` at the top of the `Updates` list; drop stale "under review" items once decisions are out.
- **Papers:** copy an existing `<tr class="paper-row">` block. Thumbnails are each paper's main figure in `images/`, linked to the full-size file; give the `<img>` the classes `thumb thumb-fig` and its pixel `width`/`height`.
- **Preview locally:** `python3 -m http.server 8000`, then open http://localhost:8000.

Design and source code from [Jon Barron's website](https://github.com/jonbarron/jonbarron_website).
