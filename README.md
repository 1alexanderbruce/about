# Alexander Bruce: personal site

Static site (plain HTML and CSS, no build step) published with GitHub Pages at
<https://1alexanderbruce.github.io/about/>.

## Pages

| File | Content |
|---|---|
| `index.html` | Introduction, featured work, latest research, skills |
| `projects.html` | Open-source projects and work projects |
| `research.html` | FEDS Notes, undergraduate research, awards, conferences |
| `cv.html` | Web version of the CV, with a link to `cv.pdf` |
| `contact.html` | Email and profile links |

`styles.css` holds all styling (automatic light and dark mode, print styles for the CV page).
All links between pages are relative, so the site works under the `/about/` path.

## Preview locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Updating

- **New CV:** replace `cv.pdf` and update the summary in `cv.html`.
- **New publication:** add an item at the top of the list in `research.html` (and the "Latest research" block in `index.html` if it is the newest).
- **New project:** copy a `<article class="card">` block in `projects.html`.
