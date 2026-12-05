# WoodStyle — Liquid Glass Edition

A static multi-page website redesign for WoodStyle, featuring a translucent Liquid Glass interface, warm espresso/ivory/champagne palette, and interactive canvas-based 3D wooden product previews.

## Project structure

The complete website source is in `woodstyle-website-redesign/`:
- `index.html` — home page with interactive 3D product hero
- `katalog.html` — product catalog with category filters and 3D previews
- `ueber-uns.html`, `kontakt.html`, `versand.html` — information pages
- `impressum.html`, `datenschutz.html` — legal pages
- `css/style.css` — responsive Liquid Glass visual system
- `js/main.js` — navigation, catalog filters, scroll effects, and pointer depth
- `js/wood-3d.js` — interactive canvas-based wooden product scenes
- `images/` — local product and workshop images
- `favicon.svg` — site icon

## Run locally

Open `woodstyle-website-redesign/index.html` in a browser, or upload the whole `woodstyle-website-redesign/` folder to static web hosting.

There is no build step and no external JavaScript or font dependency.

## 3D interaction

Drag the wooden models with a mouse or finger to rotate them. Use the arrow keys when a model is focused. Double-click a model (or press Home / 0) to reset its angle. The photo control switches between the 3D model and the original product photograph.

## Notes

The site copy and contact details are retained from the supplied project archive. Image assets are resized for web delivery while retaining their original filenames and aspect ratios.