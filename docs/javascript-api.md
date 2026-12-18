# JavaScript API

| | |
| --- | --- |
| `motion` | Default slide motion. See [Motion](motion.md). |
| `play()`, `pause()` | Start or stop auto-advancing. Without `loop`, `play()` on the last slide starts over from the first. |
| `next()`, `prev()` | Move one slide, wrapping round if `loop` is on. Repeated calls queue up rather than waiting for each image. |
| `goTo(index)` | Show a specific slide. Out-of-range indexes wrap if `loop` is on, and are ignored otherwise. |
| `currentIndex`, `currentSlide` | The slide on screen (`-1`/`null` before the first one). |
| `length`, `slides` | Number of slides, and a copy of the slide list. |
| `playing` | Whether auto-advance is on. It stays `true` while temporarily held by hover, focus or a hidden tab. |
| `config` | Set to load slides and settings. Reading it returns the last config applied. |

Each attribute also has a matching property: `src`, `interval`, `transition`, `transitionEasing`, `transitionDuration`, `autoplay`, `shuffle`, `loop`, `startIndex`, `fit`, `position`, `focalPoint`, `focalRange`, `sizes`, `fillPanel`, `metadata`, `keyboard`, `swipe`, `pauseOnHover`. `metadata` applies the next time slides load. Setting `autoplay`, `shuffle`, `fillPanel` or `metadata` to `false` sets the attribute to `"false"`, which keeps it off even if the config turns it on, as `loop="false"` does.

The panel also reports what it's doing through [events](events.md).
