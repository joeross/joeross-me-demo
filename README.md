# joeross.me — Micro.blog theme improvements demo

A demo of proposed code improvements for [joeross.me](https://joeross.me), prepared after reviewing the live site and the [joeross.micro.blog](https://github.com/joeross/joeross.micro.blog) backup archive.

**Live demo:** https://by.joeross.me/joeross-me-demo/

The demo page recreates the current look of joeross.me — identity column, post cards, right sidebar, typography, and colors — using the twelve most recent posts, with the fixes applied underneath. The stylesheet is hand-written to match the live site's measured layout and palette rather than copying the theme's CSS. Nothing here changes the live site.

## What's in here

- `index.html` + `styles.css` — the rendered demo (what GitHub Pages serves).
- `templates/` — the same changes expressed as Micro.blog/Hugo template overrides and custom CSS, ready to adapt into the custom theme:
  - `head.html` — charset/viewport/description/canonical/Open Graph/feed autodiscovery/`fediverse:creator`, with the plug-in hook loops preserved.
  - `baseof.html` — landmarks + skip link skeleton.
  - `post-item.html` — list-view post markup: title as `<h2>` with `p-name`, ISO 8601 `<time>`, category chips.
  - `render-image.html` — Hugo image render hook: lazy loading, async decoding, dimensions.
  - `footer.html` — footer without inline styles or hidden empty links.
  - `custom.css` — the CSS that replaces the footer's inline styles, plus focus visibility and reduced-motion guards.

## Compatibility rules honored

1. **Override, don't fork** — only templates that change are included; everything else falls back to the built-in design / Blank theme.
2. **Plug-in hooks preserved** — `plugins_css`, `plugins_js`, and `plugins_html` loops stay in the head; `baseof.html` blocks stay intact for plug-in pages.
3. **Hugo 0.91 syntax only** — that's the version Micro.blog builds with.
4. **No post edits required** — fixes live in templates/CSS/render hooks, so they apply site-wide and survive theme updates.

## Findings this addresses

From the backup archive (995 posts): 724 `<h1>`s in list view, 197 of 249 images without `alt`, no lazy loading/`srcset`/dimensions, incomplete microformats (no `p-name`/`u-photo`), non-ISO `datetime`, `fediverse:creator` meta in the body, hidden empty `rel="me"` links, and heavy inline styles in the footer.
