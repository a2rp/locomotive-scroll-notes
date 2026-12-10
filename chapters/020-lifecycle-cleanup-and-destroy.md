# Chapter 020 — Lifecycle, Cleanup, and Destroy

## Learning goals

You will start and stop a Locomotive Scroll instance, destroy it when its page or component is removed, and clean up listeners that you added yourself.

## Why cleanup matters

A long-running page may mount and unmount views. If each visit creates a new scroll instance without cleaning the old one, duplicate observers and listeners can accumulate. The result may be repeated callbacks, excess work, or stale references.

The v5 instance starts automatically by default. Its documented `destroy()` method removes the instance and its associated events:

```js
const scroll = new LocomotiveScroll();

// When this page or app view is permanently removed:
scroll.destroy();
```

Do not destroy it after every scroll event. Destroy it when the owner of the instance is finished.

## Stop and start deliberately

The instance exposes `stop()` and `start()`. These can pause or resume library scrolling for a specific interaction. The docs also describe `autoStart: false` when you need to decide when the animation loop starts:

```js
const scroll = new LocomotiveScroll({ autoStart: false });
requestAnimationFrame(() => scroll.start());
```

Avoid stopping page scrolling for long periods or in response to a focus event without a clear reason. Always provide a path that restores normal movement.

## Remove your own event listeners

`destroy()` cleans up the library instance, but your custom event listeners are your responsibility. An `AbortController` offers a simple way to remove a group of listeners:

```js
const controller = new AbortController();

window.addEventListener('chapter-visible', handleChapter, {
  signal: controller.signal,
});

function cleanup() {
  controller.abort();
  scroll.destroy();
}
```

For a one-page script that lives as long as the document, explicit teardown may not be needed until navigation or replacement. For React/Vue components, return cleanup from the framework lifecycle hook.

## A safe ownership pattern

The function that creates the instance should also provide a way to destroy it:

```js
function mountScrollPage() {
  const scroll = new LocomotiveScroll();
  const controller = new AbortController();

  window.addEventListener('chapter-visible', handleChapter, {
    signal: controller.signal,
  });

  return () => {
    controller.abort();
    scroll.destroy();
  };
}
```

This makes ownership explicit. Only call the returned function once for that mounted page.

## Exercises

1. What does `destroy()` remove?
2. Does `destroy()` automatically remove a custom listener your code added to `window`?
3. When is `stop()` appropriate?

### Answers

1. The Locomotive Scroll instance and its associated library events.
2. No. Remove your own listener or abort its signal during cleanup.
3. For a temporary, deliberate pause that has a clear, timely resume path; do not use it to trap a visitor.

## Challenge: return a cleanup function

Wrap initialization in a function that returns cleanup. Add one custom listener and ensure both the listener and library instance are disposed.

### Example answer

```js
function createScrollExperience() {
  const scroll = new LocomotiveScroll();
  const controller = new AbortController();
  const onVisible = () => console.info('A section entered view');

  window.addEventListener('section-visible', onVisible, {
    signal: controller.signal,
  });

  return function cleanup() {
    controller.abort();
    scroll.destroy();
  };
}
```

## Key takeaways

- One lifecycle owner should create and destroy the instance.
- `destroy()` cleans library resources; clean your own listeners separately.
- Use `stop()` and `start()` carefully so the page never becomes trapped.

## References

- [Official methods: destroy, start, and stop](https://scroll.locomotive.ca/docs/documentation/methods)
- [Official options: autoStart](https://scroll.locomotive.ca/docs/documentation/options#autostart)
- [MDN: AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
