# Academic Portfolio

A lightweight academic portfolio built with plain HTML and CSS. `content.md`
is the source of the page copy, mirrored in `index.html` as semantic HTML. There
is no build step, package manager, or JavaScript; the site can be opened as a
file or served from this directory.

## Files

- `content.md` — canonical page copy and content placeholders
- `index.html` — semantic HTML rendering of `content.md`
- `styles.css` — layout, colors, typography, and responsive styles
- `.github/copilot-instructions.md` — project-wide guidance for coding agents
- `.github/skills/academic-portfolio/SKILL.md` — focused editing workflow for
  this portfolio

## Customize

Edit `content.md` first, then mirror its content and links in `index.html`.
Replace bracketed example text only with verified details. Edit `styles.css` to
adjust the visual design.

Keep navigation links paired with section IDs, use relative paths for local
assets, and preserve the site’s no-JavaScript, no-build-tool setup.

## Preview

Open `index.html` in a browser, or serve this directory with any static file
server. For example, if Python is installed:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.
