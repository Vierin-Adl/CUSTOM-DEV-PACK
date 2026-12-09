# Interstitial

Responsive full-viewport banner with **no fixed sizes**. Body gets `land` or `vert`
depending on device orientation; lay out with the `.vert` and `.land` selectors.

## Project structure

```
0x0_responsive/
├── index.html        ← Click tag, viewability config, HTML markup  ← EDIT
├── css/
│   ├── base.css      ← Reset / scaffolding — do not edit
│   ├── style.scss    ← Your styles (source)                        ← EDIT
│   └── style.css     ← Compiled from style.scss — never edit
├── js/
│   ├── banner.js     ← Framework init — do not edit
│   ├── extra.js      ← Click wiring, frame setup, animation        ← EDIT
│   └── gsap.min.js   ← GSAP — do not edit
└── images/           ← Banner assets
```

## Where to work

- **Markup** — between the `Banner HTML structure` comments in `index.html`.
- **Styles** — `css/style.scss` (`.vert` / `.land`); compiled on every save.
- **Animation** — `extra.js`.
- **Click** — set `clickTag` in `index.html`'s `<head>`; elements with `data-action="click"` are wired automatically.

## Dev preview

The SIZE dropdown offers two orientations (`768x1024` portrait, `1024x768` landscape).
They set `body` width/height and the `land`/`vert` class for preview only and are
never written to `settings.json`.
