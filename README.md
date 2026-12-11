# Gattu website

The public, static marketing website for Gattu. Coming to the Mac App Store starting January 2027.

Built with HTML, CSS and vanilla JavaScript. No build step, dependencies, analytics, cookies or external fonts. Six website languages: English (`en`), German (`de`), French (`fr`), Spanish (`es`), Brazilian Portuguese (`pt-BR`) and Dutch (`nl`). Use `?lang=de` (or any supported code) to link directly to a language. The legacy `?lang=pt` link still works. Without a language parameter, the site uses a supported browser language and falls back to English. The language picker preserves your choice in links between pages, without cookies or local storage.

Translations live in `app.js` (English and Brazilian Portuguese) and `locales.js` (German, French, Spanish and Dutch). The website language list is independent of the app’s current four supported languages.

## Local preview

Run `python3 -m http.server 8080` in this directory, then open http://localhost:8080.

## Publishing

GitHub Pages serves the root of `main`. Push changes to publish. The site includes `/privacy/` and `/support/`.

All brand assets, cat renders and landscapes belong to Eduardo Luis de Medeiros. Cat portraits were rendered from the actual Gattu SceneKit models. The desktop scene on the home page is an illustrative website composition, not an app screenshot.

© 2026 Eduardo Luis de Medeiros. All rights reserved.

The landscape preview uses JPEG exports of the current app backgrounds in `Gattu/Wallpapers`: café, forest, fjord, canal and Tokyo.
