# Transitions

`transition` sets how each slide replaces the last. It's a type, optionally followed by an option:

| Type | Option | |
| --- | --- | --- |
| `fade` | | Cross-fade (dissolve). The default. `dissolve` works too. |
| `dip` | colour | Fade out to a colour, then in from it, e.g. `"dip white"` or `"dip #1a1a1a"`. Without a colour it uses `--image-panel-dip-color`, which defaults to black. |
| `wipe` | direction, feather | An edge sweeps across, revealing the new slide over the old. Add a width to soften the edge, e.g. `"wipe left 10%"` or `"wipe diagonal 40px"`. |
| `slide` | direction | The new slide slides in over the old one. |
| `push` | direction | The new slide slides in and pushes the old one out. Cardinal directions only. |
| `none` | | A hard cut. `cut` works too, as does `"transition": false` on a slide. |

Directions are the way things move: `left`, `right`, `up`, `down`, `up-left`, `up-right`, `down-left` or `down-right`. Diagonal wipes sweep corner to corner. Instead of a fixed direction, `random` picks one of all eight each time, `cardinal` one of the first four, and `diagonal` one of the last four. Push only goes left, right, up or down: it ignores diagonal directions and `diagonal`, and its `random` picks from the four cardinals. With no direction, it follows the navigation: moving forward goes left, and back goes right (the other way round in a right-to-left layout).

A wipe's feather is any CSS length, in either order with the direction. A bare number is in pixels, and a percentage is of the distance the edge travels (corner to corner for diagonals). Without one, the edge is hard.

```html
<image-panel src="slideshow.json" transition="push"></image-panel>
```
```json
{"transition": "wipe diagonal", "slides": ["a.jpg", {"src": "b.jpg", "transition": "dip white"}]}
```

- A slide's own `transition` decides how it comes in, overriding the panel's. Like `motion`, changes take effect from the next slide.
- `transitionDuration` sets the length of every type, and `0` makes them all cuts.
- `transitionEasing` sets how wipe, slide and push move: any CSS easing function, such as `ease-out`, `linear` or `cubic-bezier(0.16, 1, 0.3, 1)`. The default is `ease-in-out`. Fade stays linear and dip eases in and out of its colour, since a different curve there just changes how long each image is visible. An easing that overshoots (a `cubic-bezier` with y values outside 0–1) briefly shows the panel background at the edge on slide and push, unless `fill-panel` is on.
- `slide` and `wipe` don't move the old slide, so with `fit: contain` it shows round the edges of the new one until the transition ends. `push`, `fade` and `dip` don't have this issue.
- Each slide clips its image to the panel's box, so rotated or offset images (`transform`) move in with straight edges.
- Wipes mask the slide wrapper, so if the slide also has `motion`, the edge sweeps across the moving image and takes slightly less than the full duration to cross the visible part of the panel.
