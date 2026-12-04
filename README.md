# Introduction to Web Technologies (26CSE0106) - Practical Programs

**Rahul Kakwani** | Roll No. 2610990058 | Group G-10 | B.E. (CSE), Chitkara University, Punjab
Submitted to: Dr. Abhishek Khanna

One folder per experiment. All programs use **HTML and CSS only (no JavaScript)**.
Open any `index.html` in a browser (or with the VS Code Live Server extension).

| Exp | Folder | Files | Assets to copy in (not part of the code) |
|----:|--------|-------|-------------------------------------------|
| 1 | exp-01-client-server | index.html, style.css, data.json, README.md | logo.png |
| 2 | exp-02-personal-profile | index.html | - |
| 3 | exp-03-department-semantic | index.html | - |
| 4 | exp-04-course-info | index.html | - |
| 5 | exp-05-event-media | index.html | poster.jpg, theme.mp3, theme.ogg, highlights.mp4, highlights.webm |
| 6 | exp-06-registration-form | index.html | - |
| 7 | exp-07-form-validation | index.html | - |
| 8 | exp-08-meta-seo | index.html | favicon.ico |
| 9 | exp-09-student-portal-ux | index.html | - |
| 10 | exp-10-accessible-page | index.html | campus.jpg |
| 11 | exp-11-css-types | index.html, style.css | - |
| 12 | exp-12-selectors-specificity | index.html | - |
| 13 | exp-13-box-model-cards | index.html | - |
| 14 | exp-14-flexbox-menu | index.html | - |
| 15 | exp-15-responsive-news | index.html | - |
| 16 | exp-16-pseudo-classes-elements | index.html | - |
| 17 | exp-17-transforms-animations | index.html | - |
| 18 | exp-18-bootstrap-grid | index.html | - (Bootstrap CSS from CDN) |
| 19 | exp-19-bootstrap-portal | index.html | - (Bootstrap CSS from CDN) |
| 20 | exp-20-debugging | before.html, index.html | images/campus.jpg |
| 21 | exp-21-cross-browser-optimization | index.html, css/styles.css, css/styles.min.css, optimization-results.txt | img/hero-600.webp, hero-1200.webp, hero-1200.jpg, g1-400.webp, g2-400.webp, g3-400.webp |
| 22 | exp-22-github-pages | steps.txt | - |
| 23 | exp-23-website-maintenance | changes.txt, linkcheck.py | - |
| 24 | exp-24-mini-project | index.html | - (Bootstrap CSS from CDN) |

## Changes made to remove JavaScript
- **Exp 1** - `script.js` / `fetch()` removed. The button is now a link that requests `data.json` and shows the response in an `<iframe>`.
- **Exp 9** - feedback form: `required` + `type="email"` replace the JS check; success message uses `:target`, error message uses `:has(:invalid)`.
- **Exp 19, 24** - Bootstrap's JS bundle removed; navbar toggle rebuilt with a hidden checkbox + label (`:checked`).
- **Exp 24** - contact form success alert uses `:target` instead of JS.
- **Exp 21** - `main.js`, `main.min.js` and the `defer` script tag removed.
- **Exp 22** - `js/main.min.js` removed from the project folder tree.
