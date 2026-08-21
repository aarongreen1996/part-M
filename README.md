# Part M Approach Route

Approach route calculator for **Approved Document M Volume 1** (2015 edition
incorporating 2016 amendments, England). Covers M4(1), M4(2) and M4(3).

Put in the height difference and the distance from the point of access to the
door. It works out the approach type, designs something that actually fits,
draws it in section, 3D and plan with every element dimensioned, and tells you
plainly when nothing compliant will fit in the space.

Runs entirely in the browser. No accounts, no network, nothing leaves the device.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The tool. Works on its own if you just want to open it. |
| `sw.js` | Service worker. Caches everything so it runs with no signal. |
| `manifest.webmanifest` | Makes it installable to the home screen. |
| `icon-192.png` `icon-512.png` `apple-touch-icon.png` | Home screen icons. |
| `.nojekyll` | Stops GitHub Pages running the files through Jekyll. |

## Publishing

Settings → Pages → Source: **Deploy from a branch** → `main` → `/ (root)` → Save.

Live at `https://<user>.github.io/<repo>/` after about a minute.

## Installing on a phone

- **iPhone** — open the URL in Safari, Share, Add to Home Screen. It has to be
  Safari; other iOS browsers cannot install to the home screen.
- **Android** — open in Chrome or Edge, menu, Install app.

First open needs signal. After that it runs with none.

## Updating

Edit `index.html`, then **bump the cache name in `sw.js`** — `part-m-v1` becomes
`part-m-v2`. Without that bump, phones keep serving the old cached copy.

## Scope

Guidance tool, not a determination. Following AD M gives a presumption of
compliance, not a guarantee; the building control body decides on the particular
case and other ways of complying are open to you. Cross-check level and ramped
approaches against Part C (C2, C4) for moisture, and Part K where Part M does not
apply (AD M 0.14, 0.15).
