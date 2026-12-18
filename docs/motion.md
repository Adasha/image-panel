# Motion

`motion` moves a slide while it's on screen. It's a list of CSS transforms, spread evenly from the moment the slide starts fading in to the moment it finishes fading out (`transitionDuration + interval + transitionDuration`):

```json
{"src": "boat.jpg", "motion": ["scale(1.15) translate(-3%, 2%)", "scale(1)"]}
```

Or an object, to add an easing (default `linear`) or a transform origin:

```json
{"src": "boat.jpg", "motion": {"from": "scale(1)", "to": "scale(1.2) translate(4%, 0)", "easing": "ease-in-out", "origin": "center"}}
```

`{"keyframes": [...], "easing": "..."}` takes a list in the same way.

`"random"` picks a gentle zoom in or out between two random points, fresh each time the slide shows, and never far enough to reveal the panel edges. With a [focal point](framing.md#focal-point), it zooms about that instead.

A panel-wide default applies to every slide without its own `motion`, and `"motion": false` (or `"none"`) on a slide keeps it still. Set the default any of these ways, highest priority first:

```js
panel.motion = {from: 'scale(1)', to: 'scale(1.1)'};  // any spec, from JavaScript
panel.motion = 'random';                               // strings are reflected to the attribute
```
```html
<image-panel motion="random"></image-panel>
```
```json
{"motion": "random", "slides": ["…"]}
```

Changing it affects the next slide shown, not the current one. Set `panel.motion = null` to fall back to the config.

- The transforms apply to a wrapper round the image (`::part(motion)`), in panel coordinates, so they combine with the image's own `transform` and `flip` rather than replacing them. Translating by a percentage moves by that much of the panel.
- They pivot on the slide's [focal point](framing.md#focal-point), or the centre without one. A spec's `origin` (any CSS `transform-origin`) sets its own, and `::part(motion) { transform-origin: … }` overrides both.
- Zoom in rather than out (scale ≥ 1 throughout), or the panel background shows at the edges. [`fill-panel`](framing.md#filling-the-panel) does this for you.
- Motion only runs while the panel is playing: it freezes with `pause()` and whenever auto-advance is held (focus, hover, hidden or offscreen), and it holds on its last frame if the slide outlives it. Without `autoplay`, slides stay still.
- It's turned off entirely when the user prefers reduced motion.
