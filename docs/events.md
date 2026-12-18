# Events

All events are `CustomEvent`s dispatched on the panel. They don't bubble.

Every event's `detail` includes a `trigger` saying what caused it:

| `trigger` | Cause |
| --- | --- |
| `'start'` | The panel starting up: the first slide shown after slides load, and `autoplay` starting playback. |
| `'auto'` | The panel acting on its own: auto-advance, preloading the next slide, and playback ending. |
| `'keyboard'` | Arrow keys, Home or End. |
| `'swipe'` | A swipe across the panel. |
| `'api'` | Your code: methods like `next()` or `play()`, and setting `src`, `config`, `interval` or child images. |
| `'focus'`, `'hover'`, `'swipe'`, `'hidden'`, `'offscreen'` | A hold starting or ending: focus in the panel, hover with `pause-on-hover`, a drag with `swipe`, the tab being hidden, or the panel scrolling out of view. |

Events that follow from an earlier action keep its trigger. For example, after pressing →, the image load, `slidechange` and the restarted `countdown` all report `'keyboard'`. The tables below list each event's other `detail` fields.

**Loading**

| Event | `detail` | |
| --- | --- | --- |
| `configloadstart` | `{url}` | Started fetching the `src` JSON. |
| `ready` | `{length}` | Slides are known (from any source) and about to start showing. |
| `error` | `{error}` | The config failed to load, or none of the images could. |
| `slideloadstart` | `{index, slide, preload}` | An image started loading. `preload` is true for the background preload of the next slide. |
| `slideload` | `{index, slide}` | An image loaded and decoded. |
| `slideerror` | `{index, slide}` | An image failed to load. It's skipped from then on. |

**Navigation**, in the order they fire:

| Event | `detail` | |
| --- | --- | --- |
| `navigate` | `{index, previousIndex}` | Heading for a new slide, before its image is ready. `index` can change if that image fails. |
| `loop` | `{index, previousIndex}` | The change wrapped round from one end to the other. |
| `slidechange` | `{index, previousIndex, slide}` | The new slide is starting to show. `currentIndex` is already updated. |
| `slidechangeend` | as `slidechange` | The new slide has finished transitioning in (straight away with reduced motion or `transition-duration="0"`). Not fired if another slide interrupts the transition. |

**Playback**

| Event | `detail` | |
| --- | --- | --- |
| `play` | | Auto-advance turned on. |
| `pause` | | Auto-advance turned off, by `pause()` or by reaching the end. |
| `ended` | | Auto-advance reached the last slide without `loop`. Follows `pause`. |
| `hold` | | Auto-advance is held while still playing. `trigger` gives the cause. |
| `resume` | | The last hold was released and auto-advance carries on. `trigger` is the hold that was released last. |
| `countdown` | `{remaining, interval}` | The timer to the next slide started, or resumed with `remaining` ms left. Useful for progress indicators. |

A minimal set of controls:

```js
panel.addEventListener('slidechange', ({detail}) => caption.textContent = detail.slide.title ?? '');
playButton.addEventListener('click', () => panel.playing ? panel.pause() : panel.play());
```

See [demo/index.html](../demo/index.html) for a fuller example, and [demo/playground.html](../demo/playground.html) to try every setting live, with an overlay showing each slide's metadata and an event log.
