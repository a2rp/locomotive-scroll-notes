# Chapter 013 — Scroll Progress, Direction, and Velocity

## Learning goals

You will read global scroll state from the v5 callback and use it for a small progress indicator without writing expensive DOM work.

## Four useful values

The current v5 options documentation describes a `scrollCallback` that can receive an object containing:

- `scroll`: current scroll position;
- `limit`: maximum scroll position;
- `velocity`: current movement speed value;
- `direction`: direction of travel;
- `progress`: normalized global progress, usually between 0 and 1.

The callback is useful for a page-level interaction such as a reading progress bar. Do not log every callback to the Console in a production page; it can produce a large amount of output.

```js
import LocomotiveScroll from 'locomotive-scroll';

const progressBar = document.querySelector('.reading-progress');

const scroll = new LocomotiveScroll({
  scrollCallback({ progress, direction, velocity }) {
    progressBar.style.transform = `scaleX(${progress})`;
    progressBar.dataset.direction = String(direction);
    progressBar.dataset.moving = String(Math.abs(velocity) > 0.01);
  },
});
```

```css
.reading-progress {
  position: fixed;
  inset: 0 auto auto 0;
  z-index: 10;
  width: 100%;
  height: 4px;
  background: #3157a4;
  transform: scaleX(0);
  transform-origin: left center;
}
```

The bar is decorative. It should not cover content or be the only indication of a long article's structure. Confirm the callback option in the installed v5 docs before using it, because v4 has a different API.

## What does velocity mean?

Velocity represents the current rate and direction of movement. It is useful for tiny visual accents, but it changes rapidly. Avoid tying a large layout change to every small fluctuation. Filter or simplify the behavior if it feels jittery.

The example uses `Math.abs(velocity)` to ask whether movement magnitude is above a small threshold. `Math.abs` removes the sign, so up and down movement both count.

## Exercises

1. What does progress `0` usually indicate? What does progress `1` indicate?
2. Why does the example use `Math.abs(velocity)`?
3. Which part needs a fixed position for the bar to stay at the top of the screen?

### Answers

1. At the top of the scroll range and at the bottom of the scroll range, respectively.
2. It tests movement magnitude without caring whether the visitor is scrolling up or down.
3. `position: fixed` positions the bar relative to the viewport.

## Challenge: change direction styling

Use the `data-direction` attribute to give the progress bar a different color while moving upward and downward. Keep the style subtle.

### Example answer

```css
.reading-progress[data-direction="1"] { background: #3157a4; }
.reading-progress[data-direction="-1"] { background: #7852a9; }
```

Direction encodings can vary with the underlying engine's documented convention. Inspect the values emitted by your installed version and adjust selectors accordingly; do not assume an undocumented numeric mapping.

## Key takeaways

- The v5 callback can provide position, limit, velocity, direction, and normalized progress.
- Use global progress for small page-level feedback.
- Verify callback types and direction values against the exact release.

## References

- [Official v5 options: scrollCallback](https://scroll.locomotive.ca/docs/documentation/options#scrollcallback)
- [Official progress examples](https://scroll.locomotive.ca/docs/examples)
