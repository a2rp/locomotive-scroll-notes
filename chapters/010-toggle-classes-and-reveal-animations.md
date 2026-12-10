# Chapter 010 — Toggle Classes and Reveal Animations

## Learning goals

You will use an in-view class to style an element, create a restrained reveal, and avoid making essential content disappear if JavaScript fails.

## A class is a state hook, not an animation

Locomotive Scroll can add a class when an element enters its trigger area. CSS defines what the class changes. Without CSS, the class alone does not animate anything.

```html
<article class="story-card" data-scroll data-scroll-class="story-card-active">
  <h2>A small reveal</h2>
  <p>The content remains in the document and can still be read.</p>
</article>
```

```css
.story-card {
  transform: translateY(12px);
  transition: transform 400ms ease, border-color 400ms ease;
  border-left: 3px solid #aab4c5;
}

.story-card.story-card-active {
  transform: translateY(0);
  border-left-color: #3157a4;
}

@media (prefers-reduced-motion: reduce) {
  .story-card { transition: none; transform: none; }
}
```

This sample keeps the paragraph visible even before the in-view class arrives. It moves the card only a short distance and gives the state a non-motion cue through its border.

## Progressive enhancement

Avoid making important content start at `opacity: 0` and depend on JavaScript to become readable. A script error, delayed import, or disabled JavaScript can leave it invisible. Keep meaningful content available by default. If a design requires a hidden starting state, gate that state behind a class you add only after you know the animation system is ready, and test the failure path.

Also avoid animating every item in a long page with a dramatic delay. A visitor should not have to wait for content they came to read.

## Repeat or play once?

Without `data-scroll-repeat`, the in-view event is not repeated by default. Add that attribute when the effect should re-run on later entries. For a one-time entrance, leave it off. For a card that changes a small border color whenever revisited, repeat can be appropriate.

## Respect reduced motion

CSS can remove transitions when a person requests reduced motion. The library's v5 smooth-scroll and parallax behavior also respects its reduced-motion setting by default. Keep both layers in mind: the library's behavior and your own CSS transition are separate.

## Exercises

1. What makes the class-based example animate?
2. Why is `opacity: 0` on essential text risky as a default style?
3. What is the CSS media query used for reduced motion?

### Answers

1. The CSS `transition` animates the changed `transform` and border color after the library applies the class.
2. If initialization never happens, the text could remain invisible. The content should be understandable even when the enhancement fails.
3. `@media (prefers-reduced-motion: reduce) { ... }`.

## Challenge: reveal a decorative accent

Add an optional decorative line to a section. Have it grow when the section enters view; keep the section heading and paragraph visible throughout.

### Example answer

```html
<section class="chapter" data-scroll data-scroll-class="chapter-active">
  <span class="chapter-line" aria-hidden="true"></span>
  <h2>Chapter title</h2>
  <p>Information stays available whether or not the line animates.</p>
</section>
```

```css
.chapter-line { display: block; width: 2rem; height: 3px; background: #3157a4; transition: width 350ms ease; }
.chapter-active .chapter-line { width: 5rem; }
@media (prefers-reduced-motion: reduce) { .chapter-line { transition: none; } }
```

## Key takeaways

- Locomotive Scroll toggles a state; your CSS defines the visual change.
- Keep real content visible when the effect does not run.
- Motion should be short, optional, and reduced for users who request it.

## References

- [Official attributes: data-scroll-class and repeat](https://scroll.locomotive.ca/docs/documentation/attributes)
- [MDN: prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
