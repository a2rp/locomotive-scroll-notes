# Chapter 036 — Glossary and Quick Reference

Use this page to review common terms. Examples in the quick reference target the current v5 line; check your installed version before using them.

## Glossary

| Term | Meaning |
| --- | --- |
| **Document** | The full HTML page, including content outside the visible window. |
| **Viewport** | The portion of the page currently visible in the browser. |
| **Scroll container / wrapper** | The element whose content is being scrolled. By default in v5, this is the window. |
| **In view** | An element is within its configured trigger range. |
| **Parallax** | A depth effect where visual layers move at different rates. |
| **Progress** | A normalized value describing how far an element or document has moved through a range, often 0 to 1. |
| **Lenis** | The smooth-scroll engine used by Locomotive Scroll v5. |
| **Data attribute** | Custom HTML metadata beginning with `data-`; it needs JavaScript or CSS to have behavior. |
| **Instance** | A constructed object that manages one Locomotive Scroll experience. |
| **Lifecycle cleanup** | Releasing an instance and listeners when their owner is removed. |
| **Reduced motion** | A user preference asking applications to minimize non-essential movement. |
| **Native scroll** | Scrolling handled by the browser's standard input and document behavior. |

## v5 attribute quick reference

```html
<!-- Enable viewport detection; default in-view class is is-inview -->
<section data-scroll>...</section>

<!-- Use a custom in-view class; optionally repeat detection -->
<section data-scroll data-scroll-class="visible-now" data-scroll-repeat>...</section>

<!-- Subtle parallax; disabled on touch devices by default -->
<div data-scroll data-scroll-speed="0.2">Decoration</div>

<!-- Adjust entry and exit positions/offsets -->
<div data-scroll data-scroll-position="middle,middle" data-scroll-offset="40, 10%">...</div>

<!-- Expose this element's progress as CSS --progress -->
<div data-scroll data-scroll-css-progress>...</div>

<!-- Fire a named custom event when the target enters the viewport -->
<section data-scroll data-scroll-call="feature-entered">...</section>

<!-- Enhance a real anchor with scrolling to its href target -->
<a href="#contact" data-scroll-to>Contact</a>
```

`data-scroll-delay` is available in current v5.1 with updated behavior, but was absent from early v5 releases. Read the docs for your exact version.

## v5 methods and options

```js
const scroll = new LocomotiveScroll();
scroll.scrollTo('#contact', { offset: -72, duration: 0.7 });
scroll.stop();
scroll.start();
scroll.resize(); // rarely needed; most resize handling is automatic
scroll.destroy();
```

- `destroy()` should run when the instance owner is removed.
- `addScrollElements(container)` and `removeScrollElements(container)` are for dynamic targets.
- `lenisOptions.smoothWheel` controls wheel smoothing.
- `lenisOptions.respectReducedMotion` is `true` by default in current docs.
- `enableTouchSpeed` is an opt-in for touch parallax; test before enabling.

## Exercises

1. Which v5 attribute exposes element progress as CSS?
2. Which attribute enables one element's touch parallax?
3. What should you pair with instance creation in a component lifecycle?

### Answers

1. `data-scroll-css-progress`.
2. `data-scroll-enable-touch-speed`.
3. Cleanup that removes the instance with `destroy()` and removes any custom listeners the component added.

## Challenge: recall without looking

Write down the three checks you would do first if a v5 parallax example fails.

### Example answer

1. Confirm the installed package version and that the example targets v5.
2. Check that the module/CSS loaded and one instance was created.
3. Confirm the target has `data-scroll` and `data-scroll-speed`, then check whether touch or reduced motion intentionally disables the effect.

## Official quick references

- [Attributes](https://scroll.locomotive.ca/docs/documentation/attributes)
- [Methods](https://scroll.locomotive.ca/docs/documentation/methods)
- [Options](https://scroll.locomotive.ca/docs/documentation/options)
- [Examples](https://scroll.locomotive.ca/docs/examples)
