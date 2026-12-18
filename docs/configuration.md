# Configuration

The JSON file and the `config` property share the same shape. Every top-level setting is optional, and attributes take priority over config values.

```json
{
    "basePath": "images/",
    "autoplay": true,
    "interval": 6000,
    "transitionDuration": 1000,
    "shuffle": false,
    "loop": true,
    "startIndex": 0,
    "fit": "cover",
    "position": "center",
    "sizes": "100vw",
    "slides": [
        {"src": "boat.jpg", "alt": "A woman selling goods from a small boat", "title": "Hạ Long Bay"}
    ]
}
```

| Setting | Attribute | Default | |
| --- | --- | --- | --- |
| `basePath` | | | Prefix for slide URLs. Relative paths resolve against the JSON file's URL, or the page for inline config. |
| `autoplay` | `autoplay` | off | Start advancing automatically. |
| `interval` | `interval` | `6000` | Milliseconds each slide is shown for, after its transition finishes. |
| `transition` | `transition` | `"fade"` | Default [transition](transitions.md) for slides without their own, e.g. `"dip white"` or `"push cardinal"`. |
| `transitionEasing` | `transition-easing` | `ease-in-out` | Easing for wipe, slide and push [transitions](transitions.md): any CSS easing function. |
| `transitionDuration` | `transition-duration` | `1000` | Transition length in ms. `0` for a hard cut. Always `0` when the user prefers reduced motion. |
| `shuffle` | `shuffle` | off | Shuffle the slides when loaded. |
| `loop` | `loop` | on | Wrap round from the last slide to the first, and back. Set `loop="false"` to stop at the ends: autoplay then pauses on the last slide. |
| `startIndex` | `start-index` | `0` | First slide to show. |
| `fit` | `fit` | `cover` | Default `object-fit` for slides. |
| `position` | `position` | `center` | Default `object-position` for slides. |
| `focalPoint` | `focal-point` | none | Default [focal point](framing.md#focal-point) for slides, e.g. `"30% 20%"`. |
| `focalRange` | `focal-range` | `0%` | Default [focal range](framing.md#focal-point): how far `random` motion may take the focal point from the centre. |
| `sizes` | `sizes` | panel width | Default `sizes` for slides with a `srcset`. |
| `fillPanel` | `fill-panel` | off | Never show the panel background behind a slide. See [Filling the panel](framing.md#filling-the-panel). |
| `metadata` | `metadata` | off | Fill in missing slide fields from each image's [metadata](metadata.md). |
| `motion` | `motion` | none | Default [motion](motion.md) for slides without their own: `"random"`, `"none"`, or a motion spec (config and JS only). |
| | `keyboard` | off | Arrow keys, Home and End navigate. Makes the panel focusable. |
| | `swipe` | off | Dragging sideways with touch, pen or mouse navigates, mirrored in right-to-left layouts. Vertical drags still scroll the page. See [Swiping](swiping.md). |
| | `pause-on-hover` | off | Hold auto-advance while the pointer is over the panel. |
| | `src` | | URL of a JSON config. |

A [JSON Schema](../schema/image-panel.schema.json) describes the config, for validation and editor autocomplete. Point a JSON file at it with `"$schema"`, which the panel ignores:

```json
{"$schema": "https://unpkg.com/image-panel/schema/image-panel.schema.json", "slides": ["…"]}
```

From npm it's `image-panel/schema.json`. Besides the usual keywords it carries a few annotations for authoring tools: `x-attribute` gives a setting's attribute name, `x-inherits` the panel setting a slide field overrides, and `x-attributeOnly` the options that have no config key.

## Slides

A slide can be a plain URL string, or an object with these fields. Child images use `data-*` attributes for the same fields: `data-fit`, `data-flip` and so on.

| Field | | |
| --- | --- | --- |
| `src` | required | Image URL. |
| `srcset`, `sizes` | | Responsive image candidates, as on `<img>`. |
| `alt` | | Alt text. Falls back to `title`. Use `""` for purely decorative images. |
| `title`, `description` | | Not displayed. Passed back in events for your own captions. |
| `creator`, `copyright` | | Not displayed. Passed back in events for your own credits. |
| `fit` | `cover` | `object-fit`: `cover`, `contain`, `fill`, `none` or `scale-down`. |
| `position` | `center` | `object-position`, e.g. `"left 20%"`. Moves the image within the panel. |
| `focalPoint` | | The part of the image that matters, e.g. `"30% 20%"`. Crops and motion keep it in view. See [Focal point](framing.md#focal-point). `"none"` turns off a panel-wide default. |
| `focalRange` | `0%` | How far `random` motion may take the focal point from the centre, e.g. `"40% 10%"`. See [Focal point](framing.md#focal-point). |
| `flip` | | `horizontal`, `vertical` or `both`. |
| `transform` | | Any CSS transform, e.g. `"scale(1.2) rotate(-4deg)"`. Applied before `flip`. |
| `clip` | | Any CSS `clip-path`, e.g. `"inset(5% round 8px)"`. |
| `transition`, `transitionEasing` | | How this slide transitions in, overriding the panel's. See [Transitions](transitions.md). |
| `motion` | | A slow pan or zoom over the slide's time on screen: `"random"` or a motion spec. See [Motion](motion.md). `false` or `"none"` turns off a panel-wide default. |
| `style` | | Raw inline CSS for the `<img>`, for anything else. The fields above take priority. |

Any other fields you add are kept and passed back to you in events.
