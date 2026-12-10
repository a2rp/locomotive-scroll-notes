# Chapter 022 — Sticky, Fixed, and Overflow Layout

## Learning goals

You will use native CSS sticky positioning, understand how fixed elements relate to the viewport, and diagnose why overflow and custom containers change scroll behavior.

## Use CSS for sticky layout

Locomotive Scroll v5 recommends CSS `position: sticky` instead of the removed v4 `data-scroll-sticky` attribute:

```css
.chapter-nav {
  position: sticky;
  top: 1rem;
  align-self: start;
}
```

```html
<aside class="chapter-nav">
  <a href="#intro">Introduction</a>
</aside>
```

Sticky elements stay within the boundaries of their containing block. They do not stick forever beyond that block. Check the height of the parent and inspect ancestor overflow styles if sticky seems broken.

## Fixed elements

`position: fixed` places an element relative to the viewport, such as a small reading progress line:

```css
.top-line { position: fixed; inset: 0 0 auto; z-index: 20; height: 4px; }
```

Reserve space when a fixed header covers content. `scroll-margin-top` on section targets is often clearer than compensating for the header in many unrelated places.

## Overflow and scroll roots

The default v5 setup uses the window as its scroll wrapper. A custom scroll container is possible with `lenisOptions.wrapper` and `content`, but it needs deliberate layout:

```js
const scroll = new LocomotiveScroll({
  lenisOptions: {
    wrapper: document.querySelector('.scroll-container'),
    content: document.querySelector('.scroll-content'),
  },
});
```

```css
.scroll-container { height: 100vh; overflow: auto; }
.scroll-content { min-height: 100%; }
```

The official guide requires a fixed-height wrapper with `overflow: hidden`, `auto`, or `scroll`, and a content element that is its direct child. The observer root follows the wrapper. Do not add a custom container to a basic page without a reason; nested scrolling can confuse keyboard, touch, and anchor behavior.

## Debug sticky and fixed behavior systematically

1. Inspect every ancestor's `overflow` and height.
2. Confirm which element actually scrolls.
3. Check whether the sticky element's parent is tall enough.
4. Verify `z-index` and whether another element covers it.
5. Try native scrolling without the library to isolate the CSS issue.

## Exercises

1. Which v5 technique replaces the old `data-scroll-sticky` pattern?
2. What must be true about the custom wrapper's height and overflow?
3. Why can `overflow: hidden` on an ancestor affect sticky behavior?

### Answers

1. Native CSS `position: sticky`.
2. Give it a fixed height and an appropriate overflow value (`hidden`, `auto`, or `scroll`) and make the content a direct child.
3. Sticky positioning is constrained by scroll containers and ancestor layout; overflow can change the relevant scrolling/containing context. Inspect the actual ancestor chain.

## Challenge: sticky table of contents

Create a two-column desktop page with a sticky table of contents and a single-column mobile layout. Ensure links remain visible and the mobile layout does not trap scrolling.

### Example answer

```css
.article-layout { display: grid; grid-template-columns: 14rem minmax(0, 1fr); gap: 2rem; }
.toc { position: sticky; top: 1rem; align-self: start; }
@media (max-width: 45rem) {
  .article-layout { grid-template-columns: 1fr; }
  .toc { position: static; }
}
```

Use ordinary anchor links. If a fixed site header obscures targets, add appropriate `scroll-margin-top` to the section headings.

## Key takeaways

- Prefer native sticky positioning in v5.
- Confirm which element is the actual scroll root.
- Use custom scroll containers only when the design needs one.

## References

- [Official v5 custom scroll container options](https://scroll.locomotive.ca/docs/documentation/options#custom-scroll-container)
- [Official v4-to-v5 breaking changes](https://github.com/locomotivemtl/locomotive-scroll/releases)
- [MDN: position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
