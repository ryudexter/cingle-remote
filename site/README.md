# Cingle Remote's website

GitHub Pages serves `docs/` from `main` at <https://ryudexter.github.io/cingle-remote/>. The repository's root (this support page's `README.md`, `privacy/` and `terms/`) isn't part of the site, so those github.com links stay exactly as the App Store listing has them.

- `site/build.py` holds every page's text and writes the HTML into `docs/`. After changing it, run `python3 site/build.py` from the repository's root and commit `docs/` with it.
- Plain HTML and CSS, no Jekyll (`docs/.nojekyll`). `docs/assets/style.css` and `site.js` are edited by hand.
- Pages: the home page in English (`/`) and Turkish (`/tr/`), one English page per brand (`/lg-tv-remote/`, `/samsung-tv-remote/`, …), and the Turkish Vestel page (`/tr/vestel-kumanda/`). The brand list and what each brand page says follow the support page and the App Store description; keep them in step when TVs are added or dropped.
- App Store links have no country, so Apple opens the visitor's own storefront. The LG, Samsung, Roku, Google TV, Fire TV and Vestel pages link to their brand custom product page (`?ppid=`); the others to the default page. The badge is Apple's own, loaded from Apple's marketing tools.
- No price words (free, trial, discount…) anywhere on the site, as on the store's screenshots. The footer says Cingle isn't affiliated with the TV brands, and carries Apple's trademark line.

## Media

Made from the app repository's `build/store/final/` (gitignored there):

- `assets/video/cingle-<en|tr>.mp4`: the Type on TV opener's 16:9 social cut (`social/Cingle-16x9-1080p-<lang>.mp4`, 28.2 s), without its silent audio:
  `ffmpeg -i <in> -an -vf "scale=1600:-2:flags=lanczos,fps=30" -c:v libx264 -preset slower -crf 23 -profile:v high -pix_fmt yuv420p -movflags +faststart <out>`
- `assets/video/poster-<lang>.jpg`: its frame at 27.2 s ("One remote. All your devices."), 1600 wide (`ffmpeg -ss 27.2 -i <in> -frames:v 1 -vf scale=1600:-2:flags=lanczos -q:v 3 <out>`). `assets/og-<lang>.jpg`: the same frame at 1200×630, for link previews (`-vf scale=1200:-2:flags=lanczos,crop=1200:630`).
- `assets/shots/*.webp`: store screenshots at 600 wide (`cwebp -q 80 -resize 600 0`). `<brand>-<lang>-*` from `screenshots/cpp/<brand>/<lang>/`, `en-*` from `screenshots/redo/iphone/`, `tr-*` from `screenshots/tr/iphone/`. None of the shots with price words (`*-no-ads`, `mac-too`, `05-mac`) are used.
- 2026-12-06: the Mac app's toolbar switcher became three symbols (app repository PR #201), so everything here that
  draws the Mac window was made again with the symbol toolbar: the video (`cingle-<en|tr>.mp4`, from the re-rendered
  1080p social cut with the command above) and the four "together" shots (`en-01-together`, `roku-`, `firetv-` and
  `vestel-en-04-together`), rendered by the app repository's
  `build/store/video-project/mac-symbols/landing/together-symbols.mjs` (their usual composers, only the window's
  toolbar swapped) and converted as above. The posters and `og-*` images were left as they were: in their 27.2 s
  frame the phone covers the Mac's toolbar, so that frame is the same in the old and new cut. The custom product
  pages' own screenshots on the App Store were not changed.
- 2026-12-06, later: the laptop drawn in the video had the menu bar `Cingle Remote  File  Edit  Remote  Window  Help`;
  the Mac app has no File menu, so it now reads the app's own menus, `Edit  View  Remote  Window  Help`. The video
  (`cingle-<en|tr>.mp4`) was made again from the re-rendered 1080p social cut with the command above. This time the
  posters and `og-*` images changed too, as their 27.2 s frame shows that menu bar. Only the JPEG blocks holding the
  menu bar were replaced (`jpegtran -drop`, with each picture's own quantization tables), taken from the new cut's
  27.2 s frame made with the picture's own recipe (poster `scale=1600:-2:flags=lanczos`, og
  `scale=1200:-2:flags=lanczos,crop=1200:630`), so the rest of each picture is exactly as it was (the app repository's
  `build/store/video-project/mac-symbols/menubar/landing_menubar.py`; its README's "fifth pass"). No other picture on
  the site draws the laptop.
- Icons from the app's `AppIcon.appiconset`: `icon-128.png` and `favicon-64.png` from `mac-1024.png` (rounded), `apple-touch-icon.png` and `icon-512.png` from `AppIcon.png`.

## Checking it locally

Serve the folder under the same path Pages uses, so the 404 page's links work too:

```bash
mkdir -p /tmp/cingle-site && ln -sfn "$PWD/docs" /tmp/cingle-site/cingle-remote && python3 -m http.server 8765 -d /tmp/cingle-site
```

Then open <http://localhost:8765/cingle-remote/>.
