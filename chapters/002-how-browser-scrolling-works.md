# Chapter 002 — How Browser Scrolling Works

## Learning goals

After this lesson, you can describe the viewport, document, and scroll position, and use a small JavaScript example to inspect an element. These browser concepts remain useful whether you use Locomotive Scroll or not.

## Document and viewport

The **document** is the whole page. The **viewport** is the part currently visible inside the browser window. If the document is taller than the viewport, the browser lets a visitor move through it with a mouse wheel, trackpad, keyboard, touch gesture, scrollbar, or link.

The browser normally owns this behavior. A page should preserve it unless there is a clear reason to enhance it.

```text
document:  [top section][middle section][bottom section]
viewport:          [middle section]
```

`window.scrollY` reports how far the top of the document has moved vertically in a normal document-scrolling page. An element's `getBoundingClientRect()` reports its current position relative to the viewport.

```js
const card = document.querySelector('.card');

console.log('Document scroll position:', window.scrollY);
console.log('Card top in viewport:', card.getBoundingClientRect().top);
```

If the card's top is positive, it is below the viewport's top edge. If it is negative, its top has moved above that edge. This is a snapshot: it reports the position at the instant you call it.

## Try it without a library

Add several sections and this listener to `main.js`:

```js
const heading = document.querySelector('h2');

window.addEventListener('scroll', () => {
  console.log(Math.round(heading.getBoundingClientRect().top));
}, { passive: true });
```

Scroll the page and watch the Console. The number changes because the heading moves through the viewport. This is useful for learning, but logging on every scroll event can create lots of work. Avoid turning a raw event listener into an expensive animation loop. Browser APIs such as `IntersectionObserver` are often a better way to detect entry and exit; Locomotive Scroll uses viewport-observation strategies in its current line.

## Coordinates to remember

- `window.scrollY`: vertical document scroll offset, in CSS pixels.
- `getBoundingClientRect().top`: distance from the viewport's top to the element's top.
- `getBoundingClientRect().bottom`: distance from the viewport's top to the element's bottom.
- `window.innerHeight`: viewport height in CSS pixels.

For a simple “is any part inside?” check, compare the rectangle edges:

```js
function isPartlyVisible(element) {
  const rect = element.getBoundingClientRect();
  return rect.bottom > 0 && rect.top < window.innerHeight;
}
```

This teaching example omits edge cases such as nested scroll containers, hidden elements, and layout changes. Prefer a well-supported observer or the chosen library for production detection.

## Normal flow, sticky, and fixed

Elements in normal document flow take up space and move as the page scrolls. `position: sticky` lets an element stay near an edge while its containing block scrolls through a range. `position: fixed` positions an element relative to the viewport. These are CSS features, not Locomotive Scroll attributes.

```css
.section-title {
  position: sticky;
  top: 1rem;
}
```

Sticky behavior depends on its ancestors and layout. An ancestor with certain `overflow` values or insufficient height can change the result. Chapter 022 examines those interactions.

## Exercises

1. In your practice page, record `window.innerHeight` and `window.scrollY` at the top, then after scrolling down.
2. For an element with `rect.top === 120` and `rect.bottom === 220`, is it visible in a 700-pixel-tall viewport?
3. For an element with `rect.top === 730` and `rect.bottom === 810`, is any part visible in that same viewport?

### Answers

1. `innerHeight` stays roughly the same unless the window changes; `scrollY` increases when you move down the document.
2. Yes. Both edges are inside the viewport.
3. Yes, the first  - actually none of its area is inside when the viewport ends at 700. Since `rect.top` is 730, it is below the viewport. The simple check returns false.

## Challenge: make a visibility note

Add a `<p class="status">` and write a function that prints “inside” or “outside” for a chosen element. Call it after a button click rather than on every scroll event.

### One answer

```js
const target = document.querySelector('.story');
const button = document.querySelector('#check');

button.addEventListener('click', () => {
  const rect = target.getBoundingClientRect();
  const visible = rect.bottom > 0 && rect.top < window.innerHeight;
  document.querySelector('.status').textContent = visible ? 'inside' : 'outside';
});
```

The button is only an experiment. A production interface should not make users click to discover whether an element is visible.

## Key takeaways

- Native browser scrolling is the baseline.
- Viewport coordinates and document coordinates answer different questions.
- Use CSS positioning for layout behavior; use scroll code for actual interaction needs.

## References

- [MDN: Window.scrollY](https://developer.mozilla.org/en-US/docs/Web/API/Window/scrollY)
- [MDN: getBoundingClientRect](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect)
- [MDN: Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
