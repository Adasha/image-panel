# image-panel

A small, dependency-free image viewer web component. It shows one image at a time, transitions between them, and can auto-advance. Originally just the image viewer on my own website, it's now the low-stakes component I've been messing around with in Claude to see just how overengineered we can go.

It is not a gallery component, nor is it any sort of complete app. It has no built-in UI: you drive it from attributes, a JSON file or JavaScript, and build whatever controls you need on top using its methods and events.

- Slides from nested HTML, JSON or JavaScript.
- Fade, dip, wipe, slide and push [transitions](docs/transitions.md).
- [Pans and zooms](docs/motion.md), and [focal points](docs/framing.md) that stay in view.
- Titles, captions and credits from embedded image [metadata](docs/metadata.md).
- Real `<img>` elements, carousel semantics and reduced-motion support.
- Lazy loading, with the next image decoded before it's shown.
- About 30 KB minified, around 12 KB gzipped.

## Quick start

```sh
npm install image-panel
```

```js
import 'image-panel';   // registers <image-panel>
```

Or, without a bundler, add `<script src="dist/image-panel.js"></script>` to the page.

Next, give it some images:

```html
<image-panel autoplay aria-label="Recent work" style="aspect-ratio: 16 / 9; height: auto">
    <img src="one.jpg" alt="…">
    <img src="two.jpg" alt="…" loading="lazy">
</image-panel>
```

By default the panel fills its container, so either size it as above or give the container a height. If you use `autoplay`, add your own pause control: see [Accessibility](docs/accessibility.md).

Slides can also come from a JSON file (`<image-panel src="slideshow.json">`) or from JavaScript (`panel.config = ['one.jpg', 'two.jpg']`). [Getting started](docs/getting-started.md) covers all three.

## Documentation

- [Getting started](docs/getting-started.md)
- [Configuration](docs/configuration.md): every setting, attribute and slide field
- [JavaScript API](docs/javascript-api.md) and [events](docs/events.md)
- [Styling](docs/styling.md) and [accessibility](docs/accessibility.md)
- [Migrating from 0.3](docs/migrating.md)
- [Development](docs/development.md)

The [documentation index](docs/README.md) lists everything. To see it running, `npm start` serves a [demo](demo/index.html) and a [playground](demo/playground.html) with every setting. See also the [changelog](CHANGELOG.md) and [roadmap](ROADMAP.md).

## Licence

[MPL-2.0](LICENSE)
