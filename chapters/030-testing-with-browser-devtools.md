# Chapter 030 — Testing with Browser DevTools

## Learning goals

You will test the page through realistic navigation, inspect scroll performance, and verify behavior when animation is reduced or unavailable.

## A repeatable test pass

Use this checklist after each substantial change:

1. Reload with the Console open; fix errors before judging the animation.
2. Check the Network panel for missing JavaScript or CSS.
3. Scroll slowly and quickly; observe entrances, exits, and anchor positions.
4. Tab through every link and control; confirm focus remains visible.
5. Toggle reduced motion in the OS or DevTools rendering emulation.
6. Check a narrow viewport and a physical touch device when possible.
7. Record a representative interaction in the Performance panel.

## Inspect the right thing

- **Elements:** confirm `data-scroll` is present and watch the in-view class change.
- **Computed styles:** inspect transforms, opacity, overflow, z-index, and focus outlines.
- **Network:** verify the module and stylesheet load, and check media sizes.
- **Console:** read the first useful error, not only the last cascading message.
- **Performance:** look for long tasks, layout recalculations, paint work, and dropped frames.
- **Rendering/Emulation:** test viewport size, touch behavior, and reduced motion options.

## Compare before and after

Make a short recording of the page before adding an effect, then record the same scroll path afterwards. Use the same browser, viewport, and device profile. A useful improvement should preserve usability and avoid a noticeable performance regression.

Avoid treating one perfect desktop scroll as a full test. People use different refresh rates, browser zoom, input devices, and system preferences.

## Write a small test note

For each project, record the browser, viewport, input method, motion preference, and what you checked. This helps reproduce bugs when the page changes.

## Exercises

1. Which DevTools panel shows failed CSS and JavaScript requests?
2. Where can you inspect whether `is-inview` was added?
3. Why should you compare performance recordings with the same viewport and scroll path?

### Answers

1. Network.
2. Elements panel, by inspecting the target's class list while scrolling.
3. Keeping conditions similar makes the comparison meaningful; otherwise the recording may differ because the test changed.

## Challenge: make a short test report

Test one parallax page with keyboard input and reduced motion. Record a pass/fail note and one action item.

### Example answer

```text
Browser: Chrome, viewport 1280 × 800, keyboard + wheel
Keyboard links: pass; focus outline visible
Reduced motion: pass; parallax disabled, text remains visible
Performance: no long task during the tested scroll
Action: check the same hero on a low-powered phone before release
```

## Key takeaways

- Test behavior, network loading, accessibility, and performance separately.
- Compare like with like.
- Record enough context to reproduce an issue.

## References

- [Chrome DevTools Performance overview](https://developer.chrome.com/docs/devtools/performance/overview)
- [Chrome DevTools Network panel](https://developer.chrome.com/docs/devtools/network/)
- [MDN: `prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
