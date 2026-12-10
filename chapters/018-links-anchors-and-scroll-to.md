# Chapter 018 — Links, Anchors, and Scroll-To

## Learning goals

You will create meaningful in-page links, use v5's scroll-to attributes, account for fixed headers, and preserve link behavior when enhancements are unavailable.

## Start with an ordinary anchor

Use a real `href` that points to an element ID:

```html
<a href="#contact">Go to contact</a>

<!-- Later in the document -->
<section id="contact">
  <h2>Contact</h2>
</section>
```

This works as browser navigation without a JavaScript library. Keep the `href`; it gives the link a destination and supports normal browser behavior.

## Enhance with v5 `data-scroll-to`

The current attribute documentation describes `data-scroll-to` as preventing the click's default action and initiating a scroll. For an anchor, the `href` provides the target:

```html
<a href="#contact" data-scroll-to>Go to contact</a>
```

You can add an offset or duration through documented attributes:

```html
<a href="#contact" data-scroll-to data-scroll-to-offset="-72" data-scroll-to-duration="0.7">
  Contact us
</a>
```

The negative 72-pixel offset is an example for a 72-pixel fixed header. Measure your own header; do not copy a number without checking. A CSS `scroll-margin` on the target or `scroll-padding` on the container can also provide spacing, and current v5 accounts for those values.

```css
section[id] { scroll-margin-top: 5rem; }
```

If you use both CSS spacing and a data offset, remember that they add together. Avoid applying the same gap twice.

## Programmatic scrolling

The instance method can scroll to a number, an element, a selector, or a keyword. Example:

```js
const target = document.querySelector('#contact');
scroll.scrollTo(target, { offset: -72, duration: 0.7 });
```

Programmatic `scrollTo` follows the reduced-motion setting; under the default reduced-motion behavior, it jumps instantly. Prefer actual links for user navigation and reserve direct method calls for deliberate controls or application behavior.

## Exercises

1. What makes a regular anchor work without Locomotive Scroll?
2. What target does `data-scroll-to` use on an `<a>` element?
3. If the target already has `scroll-margin-top: 5rem`, should you add another 80-pixel offset automatically?

### Answers

1. Its `href="#id"` points to an element with the matching ID.
2. It uses the link's `href`.
3. No. CSS and data offsets add together in current v5; first check whether the CSS gap already solves the header overlap.

## Challenge: accessible table-of-contents link

Create a table-of-contents link to a later section and enhance it for smooth scrolling. Confirm the destination is still understandable and keyboard reachable.

### Example answer

```html
<nav aria-label="On this page">
  <a href="#case-study" data-scroll-to>Case study</a>
</nav>
<section id="case-study" tabindex="-1">
  <h2>Case study</h2>
  <p>Section content...</p>
</section>
```

The anchor remains a real link. A `tabindex="-1"` can make a non-interactive target programmatically focusable if the app's navigation strategy requires it; test focus behavior rather than adding it everywhere by habit.

## Key takeaways

- Preserve real `href` links as the baseline.
- Use `data-scroll-to` for documented v5 enhancement.
- Coordinate CSS scroll spacing and data offsets to avoid double gaps.

## References

- [Official scroll-to attributes](https://scroll.locomotive.ca/docs/documentation/attributes#data-scroll-to)
- [Official `scrollTo` method](https://scroll.locomotive.ca/docs/documentation/methods#scrolltotarget-options)
- [MDN: scroll-margin-top](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-margin-top)
