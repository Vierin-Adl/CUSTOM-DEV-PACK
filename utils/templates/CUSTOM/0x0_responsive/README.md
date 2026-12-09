# Custom Banner

Standard fixed-size banner. Body gets a `b{W}x{H}` class (e.g. `b300x600`).

## Project structure

```
0x0_responsive/
├── index.html        ← Click tag, viewability config, HTML markup  ← EDIT
├── css/
│   ├── base.css      ← Reset / scaffolding — do not edit
│   ├── style.scss    ← Your styles (source)                        ← EDIT
│   └── style.css     ← Compiled from style.scss — never edit
├── js/
│   ├── banner.js     ← Framework init, size detection — do not edit
│   ├── extra.js      ← Click wiring + your animation               ← EDIT
│   └── gsap.min.js   ← GSAP — do not edit
└── images/           ← Banner assets
```

## Where to work

- **Markup** — between the `Banner HTML structure` comments in `index.html`.
- **Styles** — `css/style.scss`; the server compiles it on every save.
- **Animation** — `extra.js` (`extraInit()` is called automatically from `banner.js`).
- **Click** — set `clickTag` in `index.html`'s `<head>`; any element with `data-action="click"` is wired automatically.

Sizes come from `settings.json` → `FLUID_CREATIVE_SIZES[0].sizes` and are synced to `$sizes` in `style.scss` and `KNOWN_SIZES` in `banner.js` — change them from the dev panel, not by hand.
