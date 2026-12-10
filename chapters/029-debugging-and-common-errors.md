# Chapter 029 — Debugging and Common Errors

## Learning goals

You will isolate a scroll issue by checking version, imports, markup, layout, and lifecycle in a useful order.

## Start with the first failing layer

When an effect does not work, do not change five settings at once. Walk through this sequence:

1. **Version:** Is the installed package version the same one the snippet targets?
2. **Install:** Does `npm list locomotive-scroll` show the package?
3. **Entry script:** Is the correct module file loaded? Check DevTools Network.
4. **CSS:** Does the package stylesheet resolve?
5. **Instance:** Is `new LocomotiveScroll()` called once, after the relevant markup exists?
6. **Target:** Does the element have the attributes supported by that version?
7. **Layout:** Is the target visible and inside the actual scroll root?
8. **Motion preferences:** Is the effect intentionally reduced for touch or reduced motion?

## Common symptoms and likely causes

| Symptom | First things to check |
| --- | --- |
| No effect at all | Import, instance initialization, attribute spelling, correct version |
| `is-inview` never appears | Element has `data-scroll`, correct root, target is not hidden, trigger range |
| Old tutorial works only partly | v4 markup/options mixed with v5 |
| Parallax missing on phone | Touch parallax is disabled by default in v5 |
| Text or image leaves its frame | Speed too large, missing clipping, fixed dimensions or responsive layout |
| Effects duplicate | Multiple instances or listeners were created without cleanup |
| Scroll feels locked | `stop()` called without matching `start()`, or nested scroll configuration |
| Anchor lands under header | Add measured `scroll-margin` or one appropriate offset |

## Inspect the Console and Network panel

Fix the first relevant Console error. If `main.js` is missing, later library behavior cannot run. In Network, confirm that the JavaScript module and stylesheet return successfully. Use Elements to inspect the target's attributes and whether the in-view class appears when you scroll.

Temporarily add a visible outline to an in-view target:

```css
[data-scroll].is-inview { outline: 2px solid magenta; }
```

Remove this diagnostic style after testing.

## Exercises

1. A project uses v5 but the code snippet wraps all content in `data-scroll-container`. What should you verify?
2. Parallax works on desktop but not a touch device. Is that always an installation bug?
3. A callback runs twice after navigating away and back. What is a likely cause?

### Answers

1. Check whether the wrapper is copied from a legacy v4 tutorial; v5 no longer requires that attribute.
2. No. Current v5 disables parallax on touch devices by default for performance.
3. The old instance or custom event listener may not have been cleaned up, or multiple instances were created.

## Challenge: diagnose a deliberately broken page

Disable the CSS import, then restore it. Next remove `data-scroll` from a target, then restore it. Observe how each change differs in the Console, Network panel, and Elements panel.

### Example answer

The missing CSS import produces a failed stylesheet request and may change base appearance. Removing `data-scroll` does not cause a network error; it simply removes the marker the library observes. The symptoms point to different layers, which is why inspecting the right panel matters.

## Key takeaways

- Confirm version compatibility before debugging behavior.
- Inspect Console, Network, and Elements in order.
- Change one cause at a time and remove temporary diagnostics.

## References

- [Locomotive Scroll documentation](https://scroll.locomotive.ca/docs/)
- [Official attributes](https://scroll.locomotive.ca/docs/documentation/attributes)
- [Chrome DevTools Network panel](https://developer.chrome.com/docs/devtools/network/)
