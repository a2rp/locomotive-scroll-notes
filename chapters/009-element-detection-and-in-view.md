# Chapter 009 — Element Detection and In-View State

## Learning goals

You will mark an element for viewport detection, recognize the default in-view class, and understand when the detection repeats.

## What does “in view” mean?

An element is in view when it intersects the visible area of its scroll container according to the configured trigger position. In Locomotive Scroll v5, add `data-scroll` to enable viewport detection:

```html
<section data-scroll>
  <h2>What happens when this enters the viewport?</h2>
</section>
```

By default, the element receives the CSS class `is-inview` while its trigger intersects the viewport. You can use the class in your stylesheet:

```css
[data-scroll] {
  outline: 2px solid transparent;
}

[data-scroll].is-inview {
  outline-color: #3867d6;
}
```

This first example adds an outline so you can see the state change. It is for learning, not necessarily a finished design.

## Choose a custom class

Use `data-scroll-class` if a project needs a more descriptive class name:

```html
<article data-scroll data-scroll-class="entered-viewport">
  <h2>New project</h2>
</article>
```

```css
.entered-viewport {
  border-color: #3867d6;
}
```

The class name is a CSS class, not a selector with a leading dot. The library applies and removes it as the element enters and leaves its trigger area.

## Repeat behavior

By default, in-view detection is not repeated after an element has entered. Add `data-scroll-repeat` when you want the detection to repeat as it leaves and re-enters:

```html
<div data-scroll data-scroll-repeat>
  This section can enter the in-view state more than once.
</div>
```

Use repeating behavior only when it improves the experience. Replaying a large animation every time a visitor scrolls a little can become tiring.

## How it relates to Intersection Observer

The browser's `IntersectionObserver` API can watch when a target enters or exits a root area. Locomotive Scroll v5 uses an observer-based strategy for detection. This is preferable to repeatedly checking every element on every scroll event for simple enter/leave behavior. You usually do not need to build your own observer for elements already managed by the library.

## Exercises

1. What attribute enables in-view detection?
2. What class is applied by default when the element is in view?
3. What does `data-scroll-repeat` change?

### Answers

1. `data-scroll`.
2. `is-inview`.
3. It requests repeated in-view detection when the element leaves and re-enters, instead of treating the first entry as the only one.

## Challenge: make a focus-safe in-view indicator

Add a small border or background change when a card enters the viewport. Do not hide the card before entry.

### Example answer

```html
<article class="project" data-scroll data-scroll-class="project-seen">
  <h2>Project Alpha</h2>
  <p>Readable content is present before any effect runs.</p>
</article>
```

```css
.project { border: 2px solid #c8ced8; transition: border-color 300ms ease; }
.project.project-seen { border-color: #3867d6; }
@media (prefers-reduced-motion: reduce) {
  .project { transition: none; }
}
```

## Key takeaways

- `data-scroll` opts an element into viewport detection.
- The default class is `is-inview`; `data-scroll-class` can name a custom state.
- Repeat detection only when repeated entry is useful.

## References

- [Official v5 attributes: detection and classes](https://scroll.locomotive.ca/docs/documentation/attributes)
- [MDN: Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
