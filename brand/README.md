# Brand sources

HTML sources for the share card and icons, drawn with Lantern tokens so they match the site.

- `og-card.html` → `assets/og-card.jpg` (1200×630, shown when the link is shared)
- `icon.html` → favicon and app icons. `?size=N` for a rounded icon, `&pad=1` for the maskable (full-bleed, safe-zone) version.

## Re-render

Serve the repo (`python -m http.server 4321`), then with Edge or Chrome:

```sh
msedge --headless=new --hide-scrollbars --force-device-scale-factor=1 --default-background-color=00000000 --virtual-time-budget=4000 --window-size=1200,630 --screenshot=og.png "http://127.0.0.1:4321/brand/og-card.html"
msedge --headless=new --hide-scrollbars --force-device-scale-factor=1 --default-background-color=00000000 --virtual-time-budget=4000 --window-size=512,512 --screenshot=icon-512.png "http://127.0.0.1:4321/brand/icon.html?size=512"
```

Save the card as JPEG (quality ~88). Give `apple-touch-icon.png` (180) a solid background: iOS turns transparent corners black.
