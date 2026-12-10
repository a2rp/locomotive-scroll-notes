# Chapter 015 — Native Scrolling and Smooth Scrolling

## Learning goals

You will distinguish browser scrolling from smooth wheel behavior, decide whether smoothing helps a page, and find the v5 option that controls wheel smoothing.

## Native scrolling is the starting point

Browsers already scroll documents with a scrollbar, wheel, trackpad, keyboard, and touch gestures. Locomotive Scroll v5 builds on Lenis and can smooth wheel-initiated scrolling. The native scrollbar remains visible; the library does not need to fake it.

```js
const scroll = new LocomotiveScroll();
```

The default v5 quick start enables the library's documented behavior. Smoothness is not automatically an improvement. If scrolling feels delayed or the page is mostly text, use the least intervention needed.

## Smooth wheel option

The v5 `lenisOptions` object is passed through to Lenis. Its `smoothWheel` option controls smoothing for wheel events. For example:

```js
const scroll = new LocomotiveScroll({
  lenisOptions: {
    smoothWheel: false,
  },
});
```

This example changes wheel smoothing only. It does not mean you should change every touch or keyboard setting; check Lenis and Locomotive Scroll docs for the specific input behavior you need.

## Respect user preferences

Current v5 documentation sets `respectReducedMotion` to `true` by default. When the visitor requests reduced motion, smooth scrolling is turned off so input follows more directly; programmatic scrolls jump instantly, and parallax is disabled. Do not set this option to `false` merely to force an animation.

## Choose based on the page

Smoothing may support a carefully art-directed portfolio. It may be unnecessary for a help article, long report, or form where people need precise movement. Test with a wheel, a trackpad, keyboard, touch, anchor navigation, and reduced-motion preference. Ask someone unfamiliar with the page to find a specific section.

## Exercises

1. Does Locomotive Scroll v5 replace the native scrollbar with a fake scrollbar?
2. Which `lenisOptions` setting controls smooth wheel scrolling?
3. What should happen when reduced motion is requested with the documented default?

### Answers

1. No. The current line retains a native scrollbar.
2. `smoothWheel`.
3. Smoothing and parallax are disabled so scrolling follows input more directly; programmatic scrolls jump instantly.

## Challenge: compare two experiences

Use your practice page to compare the default behavior and `smoothWheel: false`. Write down whether the change helps you reach text, links, and headings. Also test the reduced-motion setting in your operating system or browser emulation.

### Example answer

“The smooth version looked polished on the short hero page, but I found the article easier to navigate with less smoothing. The reduced-motion test stopped the library's parallax and used direct movement. I will keep the effects only on the portfolio page.”

Your answer depends on the page and devices; the purpose is to make a deliberate choice rather than assume smoothing is universally better.

## Key takeaways

- Native scrolling is familiar and should remain the baseline.
- `smoothWheel` is a v5 Lenis option for wheel smoothing.
- Respect reduced-motion preferences and test multiple input methods.

## References

- [Official options: Lenis settings and reduced motion](https://scroll.locomotive.ca/docs/documentation/options)
- [Lenis documentation](https://github.com/darkroomengineering/lenis)
