# Migrating from 0.3

- The file is now `dist/image-panel.js`, not `dist/ImagePanel.js`.
- `data` is now `src`, and `fade-duration` is now `transition-duration`. `width` and `height` are gone; use CSS instead.
- In the JSON: `masterPath` is now `basePath`, which now resolves relative to the JSON file. `slideInterval` is now `interval`, and `shuffleSlides` is now `shuffle`.
- The slideshow no longer starts on its own. Add `autoplay` (attribute or JSON).
- Slides are `<img>` elements now, not background images, so `background-*` styles no longer apply:
  - `background-position: X` becomes `"position": "X"`.
  - `background-size: contain` becomes `"fit": "contain"`.
  - `transform: scaleX(-1)` becomes `"flip": "horizontal"`, although a raw `transform` in `style` still works.
