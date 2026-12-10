# Chapter 012 — Trigger Offsets and Positions

## Learning goals

You will understand when an element's in-view state begins and ends, and adjust its trigger using `data-scroll-position` and `data-scroll-offset`.

## Default trigger positions

Locomotive Scroll v5 uses the pair in `data-scroll-position` to describe where the element enters and leaves relative to the scroll container. Accepted position names are `start`, `middle`, and `end`; the default is `start,end`.

```html
<section data-scroll data-scroll-position="middle,middle">
  <h2>Enter and leave around the middle</h2>
</section>
```

Think of the first value as the enter position and the second as the leave position. The `middle,middle` example keeps the state transition around the center crossing. `start,end` gives the element a longer interval from entering at the beginning edge to leaving at the far edge.

## Add offsets

`data-scroll-offset` adds an enter and leave offset. You can use pixels or percentages of the viewport height:

```html
<h2
  data-scroll
  data-scroll-position="start,end"
  data-scroll-offset="120, 20%"
>
  Trigger with a custom gap
</h2>
```

Here the enter offset is 120 pixels and the leave offset is 20 percent of the viewport height. The values are written as a pair separated by a comma. A percentage scales when viewport height changes; a pixel value stays a fixed CSS-pixel amount.

## Tune with observation

Trigger timing can feel different depending on element height, viewport height, and the reader's scroll direction. Change one value at a time. Use a temporary outline or a visible class to see exactly when the state switches. Avoid selecting offsets by copying a screenshot from another screen size.

For parallax targets in current v5.1, in-view triggers follow the element's displayed position while the parallax is active. With reduced motion or touch input when parallax is disabled, the trigger follows the natural position. Older v5 releases behaved differently, so check the version notes when timing matters.

## Exercises

1. What are the default enter and leave positions?
2. In `data-scroll-offset="80, 25%"`, what does each value mean?
3. Which option is likely to scale with the viewport height: `100` or `25%`?

### Answers

1. `start` for entering and `end` for leaving.
2. Enter offset is 80 pixels; leave offset is 25 percent of the viewport height.
3. `25%` scales with viewport height; `100` is an absolute 100-pixel offset.

## Challenge: tune a section heading

Make a heading receive its `is-inview` class when it is close to the middle of the viewport, and have the state end as it passes the middle. Test on a tall and a short viewport.

### Example answer

```html
<h2 data-scroll data-scroll-position="middle,middle">
  A heading near the center
</h2>
```

If the heading still changes too early for your design, experiment with `data-scroll-offset` in small increments and verify the behavior at both viewport sizes. There is no universal pixel value for every layout.

## Key takeaways

- `data-scroll-position` controls enter and leave positions (`start`, `middle`, `end`).
- `data-scroll-offset` accepts a pixel or viewport-height percentage pair.
- Tune and test across viewport sizes rather than guessing.

## References

- [Official `data-scroll-position` and offset docs](https://scroll.locomotive.ca/docs/documentation/attributes)
- [Official release notes about v5.1 trigger positions](https://github.com/locomotivemtl/locomotive-scroll/releases)
