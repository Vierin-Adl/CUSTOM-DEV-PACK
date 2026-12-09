# CTV / ISVA (SIMID / VPAID)

Interactive CTV creative, 16:9 fullscreen, laid out in `vmin` / `%` — no fixed sizes.
It never renders on its own: the dev server hosts it in a mock player at `/ctv-preview`.

## Project structure

```
ctv_simid/
├── index.html                        ← Creative markup                     ← EDIT
├── css/
│   ├── base.css                      ← CTV scaffolding — do not edit
│   ├── style.scss                    ← Your styles (source)                ← EDIT
│   └── style.css                     ← Compiled from style.scss — never edit
├── js/
│   ├── creative/                     ← Everything visual                   ← EDIT
│   │   ├── index.js                  ← Entry point: open this first
│   │   ├── layout.js                 ← Overlay fullscreen/minimized + video state
│   │   ├── slider.js                 ← Carousel with dots
│   │   ├── qr-view.js                ← QR rendering + click
│   │   └── remote-navigation.js      ← Remote keys → left/right/up/down/ok
│   ├── sdk/transport.js              ← SDK + SIMID/VPAID transport — only
│   │                                   autoMinimizeDelayMs is meant to change
│   └── vendor/                       ← Third-party libs only
├── rtbh_video_interactive_sdk.js     ← Ad platform SDK — do not edit
├── rtbh_video_interactive_sdk.dev.js ← Dev build of the SDK — do not edit
├── vpaid-loader.js                   ← VPAID loader — do not edit
└── img/                              ← Assets (note: img/, not images/)
```

## Rules

- Only `js/sdk/transport.js` may touch the SDK, SIMID or VPAID. Keep `js/creative/` free of them.
- Keep `vpaid-loader.js` ES5-only.
- Remote input is normalised to `left` / `right` / `up` / `down` / `ok` — bind with `RemoteKeys.mapKey`.

## Dev preview

The panel is a bar over the mock player: STATE (video / banner), SPOT (video URL),
DELAY (`autoMinimizeDelayMs`, written through to `transport.js`), Replay, and REMOTE
key buttons. WEIGHT counts only files in this folder; the mock spot is excluded.
