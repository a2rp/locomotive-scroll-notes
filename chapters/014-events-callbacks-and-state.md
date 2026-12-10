# Chapter 014 — Events, Callbacks, and State

## Learning goals

You will use a named custom event for an element entering view, listen for progress events, and cleanly separate event data from presentation.

## Element entry event with `data-scroll-call`

In v5, an element can request a named custom event when it becomes visible:

```html
<section data-scroll data-scroll-call="story-section">
  <h2>Our story</h2>
</section>
```

Listen for that event in JavaScript:

```js
window.addEventListener('story-section', (event) => {
  const { target, way, from } = event.detail;
  console.log('section event', target, way, from);
});
```

The official attribute guide documents `target`, `way`, and `from` in the event detail. Inspect these values in the version you are using before building logic around them. The example logs the values for learning; production code should update only what it needs.

## Progress event for one element

Use `data-scroll-event-progress` to request a custom event carrying an element's progress from 0 to 1:

```html
<article data-scroll data-scroll-event-progress="card-progress">
  <h2>Progress through this card</h2>
</article>
```

```js
window.addEventListener('card-progress', (event) => {
  const { target, progress } = event.detail;
  console.log(target, progress);
});
```

For a CSS-only effect, `data-scroll-css-progress` exposes a `--progress` CSS variable on the target; see Chapter 021. Avoid adding both approaches unless you need both.

## Avoid doing too much in a callback

Scroll-related events can happen often. Good callback work is small: update one property, set a state value, or start a short effect. Avoid rebuilding a large part of the page, making a network request on every event, or writing long Console logs.

If an event listener is registered in a component or runs more than once, remove it during cleanup. Otherwise a single scroll event may call duplicate handlers. Framework chapters show lifecycle patterns.

## Exercises

1. What attribute names the custom entry event?
2. Which two fields does the progress example read?
3. Name one kind of work to avoid inside a frequent scroll callback.

### Answers

1. `data-scroll-call`.
2. `target` and `progress`.
3. Examples: rebuilding a large DOM subtree, making repeated network requests, or logging every frame.

## Challenge: update a small status message

When a section enters view, update a status line with a concise message. Do not use an alert dialog.

### Example answer

```html
<p id="scroll-status" aria-live="polite">Keep reading.</p>
<section data-scroll data-scroll-call="chapter-visible">
  <h2>Chapter section</h2>
</section>
```

```js
const status = document.querySelector('#scroll-status');
window.addEventListener('chapter-visible', () => {
  status.textContent = 'Chapter section is in view.';
});
```

Use a polite live region sparingly. Announcing every section on a long page could overwhelm screen-reader users; for a real interface, consider whether the status is necessary at all.

## Key takeaways

- `data-scroll-call` and `data-scroll-event-progress` connect markup to named events.
- Event details are version-specific; inspect the documented payload.
- Keep callbacks small and remove listeners when their owner is removed.

## References

- [Official attributes: scroll call and progress events](https://scroll.locomotive.ca/docs/documentation/attributes)
- [Official examples](https://scroll.locomotive.ca/docs/examples)
