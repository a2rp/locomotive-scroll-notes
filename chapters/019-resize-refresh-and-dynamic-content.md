# Chapter 019 — Resize, Refresh, and Dynamic Content

## Learning goals

You will understand what happens when page size changes, use the documented methods for dynamically added scroll elements, and avoid manual refresh work when automatic observation is sufficient.

## Layout can change after initialization

An image may load late, a section may expand, or an application may insert new cards after a request. Scroll positions and element dimensions can therefore change after the library starts.

The current v5 documentation says resize handling is automatic through Lenis's internal resize observers. Manual `resize()` is rarely needed unless a particular dynamic layout change is not detected.

```js
// Only after confirming an unusual layout change is not detected:
scroll.resize();
```

Do not call `resize()` on every scroll event. That repeats work unnecessarily.

## Add scroll elements after rendering

If your application inserts new elements containing `[data-scroll]`, v5 exposes `addScrollElements(container)`:

```js
const list = document.querySelector('#project-list');
const card = document.createElement('article');
card.dataset.scroll = '';
card.innerHTML = '<h2>New project</h2><p>Recently added card.</p>';

list.append(card);
scroll.addScrollElements(card);
```

The new container must already be in the DOM. This API is for explicitly adding the new scroll targets to the instance. Follow the current docs for the exact release.

## Remove old elements

Before removing a subtree that contains observed scroll elements, you can ask the instance to unobserve that container:

```js
const oldCard = document.querySelector('.project-card--old');
scroll.removeScrollElements(oldCard);
oldCard.remove();
```

When working with a framework, prefer its normal rendering and cleanup instead of manually mutating the DOM behind the framework's back. Framework-specific handling is covered later.

## Keep content loading predictable

Reserve image dimensions with `width` and `height` or `aspect-ratio` so layout does not jump when an image loads. If content expands asynchronously, verify that anchors still land correctly and in-view triggers happen at the expected positions.

## Exercises

1. Does v5 require you to call `resize()` after every browser resize?
2. What should be true before calling `addScrollElements(newContainer)`?
3. What method unobserves elements inside a removed container?

### Answers

1. No. Resize handling is automatic; manual resize is rarely needed.
2. The container should be inserted into the DOM and should contain the new `[data-scroll]` targets.
3. `removeScrollElements(container)`.

## Challenge: add a card safely

Write a function that appends a card with a heading and text, then registers it with Locomotive Scroll. Also reserve space for a card image so content below it does not jump.

### Example answer

```js
function addProjectCard(list, scroll) {
  const card = document.createElement('article');
  card.className = 'project-card';
  card.dataset.scroll = '';
  card.innerHTML = '<h2>New project</h2><p>A short, useful description.</p>';
  list.append(card);
  scroll.addScrollElements(card);
}
```

For an image, include its intrinsic dimensions: `<img src="project.jpg" width="1200" height="800" alt="...">`. This gives the browser an aspect ratio before the image finishes loading.

## Key takeaways

- Current v5 observes resize changes automatically in most cases.
- Use `addScrollElements` and `removeScrollElements` for dynamic targets where needed.
- Reserve media dimensions to reduce layout shifts.

## References

- [Official methods: resize and dynamic scroll elements](https://scroll.locomotive.ca/docs/documentation/methods)
- [MDN: width and height attributes for images](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img#attributes)
