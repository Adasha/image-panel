# Accessibility

- The panel is exposed as a group with the role description "carousel". Give it a name with `aria-label`. If it's purely decorative, use `aria-hidden="true"` and empty `alt`s.
- Nothing is announced to screen readers, since any wording or counter is UI and yours to choose. To announce slide changes, use a polite live region of your own and update it from `slidechange`. Skip changes that auto-advance or the initial load caused, following the WAI-ARIA carousel pattern:

  ```js
  panel.addEventListener('slidechange', ({detail}) => {
      if (detail.trigger === 'auto' || detail.trigger === 'start') return;
      status.textContent = `Slide ${detail.index + 1} of ${panel.length}`;
  });
  ```
- Auto-advance is off unless you ask for it. When it's on, add your own pause control: WCAG 2.2.2 requires a way to stop content that moves on its own. Focusing the panel holds it, and `pause-on-hover` holds it on hover too.
- `swipe` is a path-based gesture, so WCAG 2.5.1 asks for a single-pointer alternative: give it previous and next buttons of your own, and turn on `keyboard` too.
- With `prefers-reduced-motion: reduce`, slides change instantly and `motion` is ignored.
- `motion` stops whenever auto-advance does, so the same pause control covers both.
