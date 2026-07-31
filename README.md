# Sibel Deren Güler — Portfolio

A lightweight, low-impact static portfolio (plain HTML/CSS, no build step,
no JavaScript, system fonts). Inspired by the Organic Basics Low Impact website.

## Files
- `index.html` — Work / project grid
- `bio.html` — Bio + contact
- `teaching.html` — Teaching + publications
- `style.css` — all styling (light + dark aware)
- `images/` — put your project images here

## Edit the content
- Text: open any `.html` file and edit the text between the tags. Look for
  `<!-- EDIT THIS -->` comments.
- Add an image to a project: put a file in `images/` (e.g. `images/teknikio.jpg`),
  then in `index.html` replace the matching
  `<div class="thumb">…</div>` with:
  ```html
  <img src="images/teknikio.jpg" alt="Teknikio" loading="lazy" width="800" height="600">
  ```
  Tip: resize/compress images first (aim for < 200 KB each) to keep the site low-impact.

## Preview locally
Just double-click `index.html`, or run a tiny local server:
```
cd deren-portfolio
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publish on GitHub Pages
See the step-by-step guide provided in chat, or:
1. Create a repo named `<your-username>.github.io` (or any repo + enable Pages).
2. Push these files to the `main` branch.
3. Settings → Pages → Source: `main` / root → Save.
4. Visit `https://<your-username>.github.io`.
