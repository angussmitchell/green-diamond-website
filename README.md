# Green Diamond website assets

Hosted with GitHub Pages and embedded in greendiamond.au (Cargo).

| File | Purpose |
|---|---|
| `seed_cleaner_web.glb` | Web copy of the seed cleaning machine model (Draco-compressed, 0.7 MB). |
| `viewer.html` | 3D viewer page (Google model-viewer) that loads the model from this folder. |

Live viewer: https://angussmitchell.github.io/green-diamond-website/viewer.html

## Embed in Cargo

```html
<iframe src="https://angussmitchell.github.io/green-diamond-website/viewer.html" style="border: 0; height: 600px; width: 100%" loading="lazy" title="Seed cleaning machine 3D view"></iframe>
```

GitHub Pages serves `.glb` files with CORS enabled (`Access-Control-Allow-Origin: *`), so the model can also be loaded
directly from another site at `https://angussmitchell.github.io/green-diamond-website/seed_cleaner_web.glb`.

## Tweaks (in `viewer.html`)

- Background: transparent, so the Cargo page shows through. For a solid colour, change `background: transparent;` on `html, body` to e.g. `#efede4`.
- Spin speed: `rotation-per-second="20deg"`; remove `auto-rotate` to stop spinning.
- Starting view: `camera-orbit="-40deg 70deg 105%"` (turn, height, zoom).
- Remove `camera-controls` to stop visitors dragging the model.
