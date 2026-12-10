# Chapter 003 — What Is Locomotive Scroll?

## Learning goals

You will learn the library's main jobs, when it can help, and when native browser behavior is enough.

## A helper for scroll interactions

Locomotive Scroll is a JavaScript library that adds tools for scroll-linked effects. In the current v5 line, the official documentation describes smooth scrolling through Lenis, viewport detection, parallax, progress, and element callbacks. It also aims to retain a native scrollbar and keyboard navigation. The exact options depend on the installed major and minor version.

Typical uses include:

- revealing a decorative image as it enters the viewport;
- moving a background image at a slightly different rate from page content;
- observing progress through an element;
- running a small callback when a section comes into view.

It does **not** replace HTML, CSS, or the browser's basic scroll model. It should not be used to hide essential text until an animation runs.

## The pieces working together

1. Your HTML identifies an element, often with a `data-scroll` attribute.
2. Locomotive Scroll observes the page and the element.
3. The library updates an effect or emits a signal.
4. Your CSS or JavaScript defines what the visitor sees.

Current v5 quick-start style:

```html
<main>
  <h1>Scroll effects should support the story</h1>
  <img
    src="mountain.jpg"
    alt="A mountain above a lake"
    data-scroll
    data-scroll-speed="0.5"
  >
</main>
```

```js
import LocomotiveScroll from 'locomotive-scroll';
import 'locomotive-scroll/dist/locomotive-scroll.css';

const scroll = new LocomotiveScroll();
```

The HTML attribute describes the effect. The imports and instance make the library available. The image's useful `alt` text remains important; an effect does not make visual information accessible by itself.

## Is smooth scrolling always better?

No. Smooth movement can make a designed page feel cohesive, but it can also feel sluggish, distract from reading, or make precise navigation harder for some visitors. Scroll animations can cost time on low-powered devices. For a simple article, documentation page, or form, native scrolling is often the better choice.

Ask these questions before installing a library:

1. What specific user problem does the effect solve?
2. Can CSS or a small `IntersectionObserver` do the job more simply?
3. Does the page remain usable with keyboard, touch, zoom, and reduced motion?
4. Does the extra dependency justify its download and maintenance cost?

## A progressive enhancement approach

Build content so it is present and readable before the animation starts. Then add a subtle effect to decoration. A visitor who has JavaScript disabled or a device that opts out should still be able to understand the page.

For example, do not begin an important paragraph with `opacity: 0` and rely on JavaScript to make it visible. If initialization fails, the paragraph could stay hidden. Prefer visible content by default; animate an optional accent, or use a CSS class added only after successful initialization.

## Exercises

1. List two interactions Locomotive Scroll can help with.
2. Is it necessary for a page containing only a heading, article text, and links? Explain.
3. In the markup example, identify the content, the instruction to the library, and the alternative text.

### Answers

1. Examples: viewport entry detection and a parallax movement; progress tracking and an element callback are also valid.
2. Usually no. Native scrolling is already suitable, and avoiding an unnecessary dependency keeps the page simpler.
3. The image and heading are content; `data-scroll` and `data-scroll-speed` declare the effect; `alt="A mountain above a lake"` describes the image to people who cannot see it.

## Challenge: decide whether to use it

Imagine a portfolio page with a large hero photo and three project cards. Write down one helpful scroll effect and one effect you should avoid.

### Example answer

Use a very small parallax shift on the decorative hero photo if it remains smooth and is disabled or reduced for people who request less motion. Avoid making each project card spin or slide a long distance; that would compete with reading and keyboard navigation.

## Key takeaways

- Locomotive Scroll is optional enhancement for scroll-related interactions.
- Keep real content available independently of animation.
- Test the result with the people and devices that will use it.

## References

- [Locomotive Scroll v5 documentation](https://scroll.locomotive.ca/docs/)
- [Official README and quick start](https://github.com/locomotivemtl/locomotive-scroll)
- [Official releases](https://github.com/locomotivemtl/locomotive-scroll/releases)
