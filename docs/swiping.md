# Swiping

With `swipe`, dragging across the panel moves to the next or previous slide, like the arrow keys do with `keyboard`. Dragging left brings in the next slide, or the previous one in a right-to-left layout, and directional transitions follow the drag. Without `loop`, a swipe past either end does nothing.

- A drag counts once it has gone 50px, or a quarter of the panel's width if that's less, or when it's flicked. Flicking back the other way before letting go cancels it, and the slide stays put.
- The panel sets `touch-action: pan-y pinch-zoom`, so vertical drags scroll the page and pinches zoom it. A drag that starts out mostly vertical is left to the page.
- Auto-advance is held while dragging (a `'swipe'` hold). A swipe restarts the countdown, as other navigation does. A drag that snaps back carries on from where the countdown was.
- The click at the end of a drag is swallowed, so a panel inside a link doesn't follow it. Plain clicks and taps go through as normal.
- The slide doesn't follow the finger yet: the transition plays once the swipe is decided.
