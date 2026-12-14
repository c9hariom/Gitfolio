# c9hariom.com

Hariom Singh's portfolio: one static page built with [Lantern](https://github.com/c9hariom/lantern), no build step.

## Files

- `index.html`: the page and all its words
- `site.css`: page layout, made only from Lantern tokens
- `lantern/`: Lantern 0.6.0 (`tokens.css`, `components.css`, Figtree and Marcellus fonts). To update, copy the same files from a newer `@c9hariom/lantern`.
- `assets/`: portrait and company marks as WebP; JPEG portrait, icons and `og-card.jpg` for sharing and search
- `brand/`: HTML sources for the share card and icons (see `brand/README.md`)
- `404.html`, `robots.txt`, `sitemap.xml`, `llms.txt`, `.well-known/security.txt`: search, AI tools and security contact
- `CNAME`: custom domain for GitHub Pages

Light and dark themes follow the system until the visitor picks one; the choice is kept in localStorage.

## Run locally

```sh
python -m http.server 4321
```

Then open http://127.0.0.1:4321/.

## Editing

Change the words in `index.html`. Keep to Lantern's rules: one warm accent, hairline cards, section hues only on icons and kickers, no exclamation marks.
