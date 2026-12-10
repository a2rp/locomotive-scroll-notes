# Chapter 023 — Performance and Motion Design

## Learning goals

You will reduce unnecessary scroll work, choose effects that perform well, and measure the page instead of guessing.

## Keep motion purposeful

Every moving item asks for attention. Start with one or two visual targets that help explain hierarchy. Avoid animating every paragraph, icon, card, and navigation item independently. Too much motion can make the page harder to read even if the frame rate is high.

The current v5 project uses separate observer strategies for simple triggers and continuous animation targets. That does not make unlimited targets free. Each effect still needs style updates, image decoding, layout, paint, and compositing work.

## Prefer small visual updates

For an entrance effect, short changes to `transform` and `opacity` are often more efficient than repeatedly changing layout properties like `top`, `left`, `height`, or `margin`. Still profile your actual page; CSS property performance can depend on the effect and browser.

```css
.accent { transform: translateY(8px); transition: transform 250ms ease; }
.accent.is-inview { transform: translateY(0); }
```

Do not hide essential text and wait for an animation. A technically smooth but inaccessible animation is not a quality improvement.

## Reduce repeated work

- Use in-view detection for one-time changes instead of custom per-frame loops.
- Avoid printing each scroll event to the Console in production.
- Avoid measuring element geometry repeatedly in many event handlers.
- Give images explicit dimensions so loading media does not shift the page.
- Remove custom listeners and instances when their owner is removed.
- Keep parallax speed modest and disable it for touch/reduced motion when appropriate.

## Measure with DevTools

Use the browser Performance panel to record a representative scroll. Look for long main-thread tasks, frequent layout/paint work, and dropped frames. Compare before and after adding an effect. Test on a slower device or CPU-throttled profile as well as your development machine.

Also check network size: an animation dependency adds JavaScript and CSS. Make sure the visual benefit earns that cost.

## Exercises

1. Name two CSS properties often suitable for small visual transitions.
2. Why should you avoid updating `top` on every animation frame?
3. What can a browser Performance recording reveal?

### Answers

1. `transform` and `opacity` are common candidates; actual performance should still be measured.
2. Layout-affecting properties can force layout work repeatedly and make scrolling less smooth.
3. Long tasks, dropped frames, and repeated layout or paint work during the recorded interaction.

## Challenge: remove unnecessary motion

Record a page while scrolling. Find one effect that adds little meaning. Remove or simplify it, then record again and compare visual quality and performance.

### Example answer

“The three small icons moved at different speeds but did not explain anything. I removed their parallax and kept one subtle hero image effect. The page looked calmer and produced fewer animation updates while scrolling.”

## Key takeaways

- Fewer, purposeful effects are easier to understand and optimize.
- Prefer short transform/opacity changes, then measure.
- Test representative devices and scroll patterns.

## References

- [Official v5 performance overview](https://scroll.locomotive.ca/docs/)
- [Chrome DevTools Performance overview](https://developer.chrome.com/docs/devtools/performance/overview)
- [MDN: CSS will-change guidance](https://developer.mozilla.org/en-US/docs/Web/CSS/will-change)
