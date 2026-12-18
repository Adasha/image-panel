# Getting started

Add the script once, as either a classic script or a module:

```html
<script src="dist/image-panel.js"></script>
<!-- or -->
<script type="module" src="dist/image-panel.esm.js"></script>
```

```js
import 'image-panel';            // registers <image-panel>
import {ImagePanel} from 'image-panel';
```

Then give it slides in one of three ways.

**1. Child images.** These work without any config, and the first image still shows if the script fails to load.

```html
<image-panel autoplay aria-label="Recent work">
    <img src="one.jpg" alt="…">
    <img src="two.jpg" alt="…" loading="lazy" data-position="center 30%">
    <img src="three.jpg" alt="…" loading="lazy" data-flip="horizontal">
</image-panel>
```

Add `loading="lazy"` to every image after the first. Child images are never rendered once the component is defined, so lazy ones are only fetched when the panel actually shows them. To avoid a flash of every image before the script runs, add:

```css
image-panel:not(:defined) > img:not(:first-child) { display: none; }
```

**2. A JSON file**, so you can update the slideshow without republishing the page:

```html
<image-panel src="slideshow.json"></image-panel>
```

**3. JavaScript:**

```js
panel.config = {interval: 4000, slides: [{src: 'one.jpg', alt: '…'}, 'two.jpg']};
// or just an array of slides
panel.config = ['one.jpg', 'two.jpg'];
```

By default the panel fills its container (`height: 100%`), so the container needs a height. Otherwise, size the panel directly:

```css
image-panel { aspect-ratio: 16 / 9; height: auto; }
```

## Loading and performance

- Nothing loads until the panel is near the viewport.
- Rotation stops while the tab is hidden.
- The next image is preloaded and decoded before it's shown.
- `srcset` is supported, and `sizes` defaults to the panel's rendered width.
