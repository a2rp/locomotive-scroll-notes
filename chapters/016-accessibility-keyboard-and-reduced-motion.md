# Chapter 016 — Accessibility, Keyboard, and Reduced Motion

## Learning goals

You will check keyboard access, preserve readable content, honor reduced-motion preferences, and test scroll interactions beyond a mouse wheel.

## Scrolling is an accessibility feature

People navigate pages in different ways: keyboard, screen reader, switch device, touch, mouse, and trackpad. A scroll effect should not trap focus, hide the focused control, or prevent a visitor from reaching content. Keep headings and links in logical document order and preserve a visible focus indicator.

```css
a:focus-visible,
button:focus-visible {
  outline: 3px solid #173f91;
  outline-offset: 3px;
}
```

Test the page with `Tab`, `Shift+Tab`, `Enter`, and the arrow or Page Up/Page Down keys where applicable. Confirm the focused control remains visible and usable.

## Reduced motion in v5

The current v5 documentation describes `respectReducedMotion: true` as the default. Under `prefers-reduced-motion: reduce`, it turns off smoothing and `data-scroll-speed` parallax; programmatic scrolls jump instantly. Leave this behavior enabled unless there is a compelling, tested reason to change it.

Your own CSS transitions are separate, so disable or simplify them too:

```css
.decorative-line {
  transition: width 350ms ease;
}

@media (prefers-reduced-motion: reduce) {
  .decorative-line {
    transition: none;
  }
}
```

Reduced motion does not mean “no visual information.” Use a color, border, or static state when it helps communicate a change without movement.

## Keep meaning in content, not motion

Avoid presenting a required instruction only after an animation. Do not make the keyboard focus wait for a long entrance sequence. Avoid rapid flashing and large zooming movement. Ensure color contrast is adequate and that an in-view state is not conveyed by color alone when it communicates important information.

## Practical test checklist

1. Turn on the operating system's reduced-motion preference or emulate it in DevTools.
2. Navigate the whole page using only the keyboard.
3. Test a narrow viewport and browser zoom.
4. Confirm anchors and skip links still reach their targets.
5. Verify text stays readable if the JavaScript file fails to load.

## Exercises

1. Which CSS media query detects a reduced-motion preference?
2. Name two input methods besides a mouse wheel that you should test.
3. Should an important paragraph be invisible until the visitor scrolls it into view?

### Answers

1. `@media (prefers-reduced-motion: reduce)`.
2. Keyboard and touch; a trackpad, screen reader, or switch device are also useful tests.
3. No. Essential text should remain available even if the effect does not initialize.

## Challenge: write an accessibility test note

Test your page with keyboard navigation and reduced motion. Record one thing that worked and one improvement you made.

### Example answer

“All project links are reachable with Tab and have a visible outline. The hero parallax stops under reduced motion. I removed a long delayed fade from the section headings because it made navigation feel slow.”

## Key takeaways

- Preserve keyboard navigation and visible focus.
- Respect reduced-motion settings in library behavior and your own CSS.
- Make content understandable without animation.

## References

- [Locomotive Scroll reduced-motion options](https://scroll.locomotive.ca/docs/documentation/options)
- [MDN: prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
- [W3C: Understanding animation from interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html)
