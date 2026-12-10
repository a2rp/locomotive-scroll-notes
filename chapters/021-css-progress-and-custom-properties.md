# Chapter 021 — CSS Progress and Custom Properties

## Learning goals

You will expose an element's scroll progress to CSS with `data-scroll-css-progress`, create a small effect, and keep a useful static state for reduced motion.

## Progress from zero to one

In v5, adding `data-scroll-css-progress` makes the element's current progress available in the CSS custom property `--progress`. The value ranges from `0` to `1` as the element moves through its trigger range.

```html
<div class="progress-track" data-scroll data-scroll-css-progress>
  <div class="progress-fill"></div>
</div>
```

```css
.progress-track {
  height: 0.5rem;
  background: #e1e5ec;
}

.progress-fill {
  width: 100%;
  height: 100%;
  background: #3157a4;
  transform: scaleX(var(--progress, 0));
  transform-origin: left center;
}
```

The fallback `0` keeps the CSS valid before the custom property is available. The bar above describes progress through its own element, not overall article progress. For a page-wide reading indicator, use the global scroll callback from Chapter 013 instead.

## Progress can drive different styles

Because `--progress` is a number, CSS can use it in compatible property calculations:

```css
.progress-card {
  opacity: calc(0.65 + (var(--progress, 0) * 0.35));
}
```

Keep the effect subtle and test the exact CSS property in your target browsers. Scroll-linked changes should not cause large layout recalculations. Transform and opacity are common choices for small visual effects.

## Entry position and fold behavior

Progress depends on the element's trigger range. Use `data-scroll-position` and `data-scroll-offset` when the default range does not fit. The documentation also describes `data-scroll-ignore-fold` for special handling of an element already within the initial visible fold. Use it only after understanding the default behavior and testing the initial viewport.

## Exercises

1. What is the name of the CSS variable created by `data-scroll-css-progress`?
2. What are the documented minimum and maximum progress values?
3. Is an element's progress bar the same as global page progress?

### Answers

1. `--progress`.
2. `0` and `1`.
3. No. It tracks the element's progress through its trigger range; use a global scroll callback for whole-page progress.

## Challenge: draw progress through a feature

Create a short colored line that grows as a feature card moves through its scroll range. Ensure the progress has a visible non-motion cue and does not change layout width.

### Example answer

```css
.feature-meter { height: 4px; overflow: hidden; background: #d9deea; }
.feature-meter::after {
  content: "";
  display: block;
  height: 100%;
  background: #3157a4;
  transform: scaleX(var(--progress, 0));
  transform-origin: left;
}
```

Attach `data-scroll` and `data-scroll-css-progress` to the meter. If the element is only decorative, hide it from assistive technology; do not make it the sole way to understand important status.

## Key takeaways

- `data-scroll-css-progress` exposes element progress as `--progress`.
- Use global and element progress for different questions.
- Choose styles that avoid layout shifts and remain understandable.

## References

- [Official progress attribute documentation](https://scroll.locomotive.ca/docs/documentation/attributes#data-scroll-css-progress)
- [Official progress examples](https://scroll.locomotive.ca/docs/examples)
