# Chapter 017 — Responsive Design, Touch, and Mobile

## Learning goals

You will make scroll effects fit small screens, understand the default touch behavior in v5, and test interaction with real input types.

## Responsive effects start with responsive layout

Locomotive Scroll does not replace responsive CSS. Make the layout adapt first; then add an effect. A two-column desktop composition might become a single column on a narrow screen:

```css
.project-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; }
@media (max-width: 42rem) {
  .project-grid { grid-template-columns: 1fr; }
}
```

Keep text size, line length, image cropping, and links usable before judging the animation. A parallax movement that looks modest on a desktop may dominate a small mobile screen.

## Touch behavior in v5

The current v5 documentation says parallax is disabled on touch devices by default to preserve natural scrolling performance. If a specific decorative element truly benefits from it, an element can opt in with `data-scroll-enable-touch-speed`:

```html
<div data-scroll data-scroll-speed="0.2" data-scroll-enable-touch-speed>
  Optional decoration
</div>
```

You can also enable it globally through the `enableTouchSpeed` option, but that affects every speed target. Use this cautiously and test on target devices, especially lower-powered phones. Reduced motion still disables the parallax by default.

Do not confuse touch support with screen width. A tablet can have a large viewport and touch input; a laptop may have a touch screen but be used with a trackpad. The library's current detection considers the primary pointer, and can respond as that changes.

## Test combinations

Try the page at a narrow width and with touch emulation. Check for:

- horizontal overflow caused by moving elements;
- images covering headings or controls;
- link targets obscured by a fixed header;
- sluggish scrolling when too many elements animate;
- motion that stays enabled when reduced motion is requested.

## Exercises

1. Is touch parallax enabled by default in current v5?
2. Which attribute opts one speed target into touch parallax?
3. Why should you test a phone instead of relying only on a desktop emulator?

### Answers

1. No; it is disabled by default.
2. `data-scroll-enable-touch-speed`.
3. Emulation cannot reproduce every device's performance, pointer behavior, viewport controls, or touch feel. Real-device testing can reveal issues that emulation misses.

## Challenge: mobile review

Review your hero at desktop and phone widths. Keep the heading fixed in normal flow, make the decorative effect optional, and ensure no element causes horizontal scrolling.

### Example answer

```css
.hero { position: relative; overflow: clip; }
.hero__art { max-width: min(80vw, 28rem); }
.hero__title { position: relative; max-width: 11ch; }
@media (max-width: 42rem) {
  .hero__art { max-width: 90vw; }
}
```

I would leave `data-scroll-enable-touch-speed` off unless device testing demonstrates that the effect remains smooth and useful.

## Key takeaways

- Responsive CSS comes before motion tuning.
- Touch parallax is opt-in in current v5.
- Test physical devices and reduced-motion behavior before enabling extra motion.

## References

- [Official touch speed and reduced-motion attributes](https://scroll.locomotive.ca/docs/documentation/attributes)
- [Official options: enableTouchSpeed](https://scroll.locomotive.ca/docs/documentation/options)
