# Framing

How to control which part of an image shows in the panel, beyond the basic `fit` and `position` [settings](configuration.md).

## Focal point

`focalPoint` marks the most important part of an image, so cropping and motion keep it in view. With `random` motion, `focalRange` sets how far the point may drift from the centre of the panel:

```html
<image-panel src="slideshow.json" motion="random" focal-range="30%">
    <img src="portrait.jpg" alt="…" data-focal-point="40% 25%">
</image-panel>
```
```json
{"src": "harbour.jpg", "focalPoint": "right 20% top 30%"}
```

It's written like a CSS `background-position`, with keywords and percentages, but it names a point in the image: `25% 40%` is a quarter of the way across and 40% of the way down, `left` is the left edge, and `right 20%` is 20% in from the right. Lengths aren't accepted, since with `srcset` the image's natural size depends on which candidate loads.

- Cropping: on any axis where the image is bigger than the panel (`cover`, and `none` or `scale-down` with a large image), the panel puts the point as close to its centre as it can without pulling the image away from the edge. That replaces `position` on that axis. `position` still aligns letterboxed axes, and the crop is worked out again when the panel changes size.
- Motion pivots on the point, so a zoom goes into the subject. See [Motion](motion.md).
- `random` motion keeps the point as central as it can at each keyframe. `focalRange` gives it room: a percentage of the way from the centre to the panel edge, from `0%` (the default) to `100%` (anywhere in frame). One value sets both axes, and two set horizontal then vertical, so `"40% 0%"` lets it drift sideways but not up and down.
- A flipped image's point is found where the flip puts it. A slide's `transform` isn't taken into account.
- With `fill-panel`, its extra zoom comes first: if covering the panel pushes the point off-centre, it stays there.

## Filling the panel

With `fill-panel` on, every slide covers the whole panel, whatever its settings:

```html
<image-panel src="slideshow.json" fill-panel></image-panel>
```

- `fit` values that leave gaps (`contain`, `none`, `scale-down`, including from `--image-panel-fit`) become `cover`. `fill` stays as it is.
- A slide's `transform` and its `motion` get just enough extra zoom to cover the panel. That handles zooming out, panning too far and rotating. The pan and angle are kept, so the image is zoomed in a little more rather than moved. For `motion`, the zoom runs alongside it on the image and is worked out all along the motion, not just at its keyframes, so it also covers the frames in between. The zoom is worked out again whenever the panel changes size, including when a hidden or collapsed panel is shown.
- Easings that overshoot, for `motion` and for transitions, are limited to 0–1, so slide and push stop exactly at the edge.

It doesn't change `clip`, which is always deliberate, or `dip`, whose colour is the point. The first slide still transitions in over the empty panel. Like `motion`, it applies from the next slide shown.
