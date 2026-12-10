# Chapter 008 — Data Attributes and Markup

## Learning goals

You will learn what `data-*` attributes are, how Locomotive Scroll uses them to identify targets, and how to keep HTML meaningful while adding effects.

## What is a data attribute?

HTML lets authors attach custom data attributes whose names begin with `data-`. They are ordinary HTML attributes that tools and scripts can read. They do not create behavior by themselves. For example:

```html
<h2 data-scroll>Featured work</h2>
```

The browser will render the heading whether or not Locomotive Scroll is installed. The library reads the attribute and applies its documented behavior after initialization.

## A v5-marked element

The official v5 examples use `data-scroll` to opt an element into scroll effects. A speed value can request parallax:

```html
<figure class="hero-art" data-scroll data-scroll-speed="0.35">
  <img src="artwork.jpg" alt="Blue shapes layered over a pale background">
  <figcaption>Selected artwork</figcaption>
</figure>
```

`data-scroll-speed="0.35"` is an example of a deliberately restrained value. The meaning and supported range should be checked against the version you install. The figure and caption remain semantic content; the attribute is only an enhancement hint.

Use attributes only where there is a purpose. Adding `data-scroll` to every element can make the page harder to tune and can increase visual noise.

## Why not add old container attributes?

Many v4 tutorials wrap a page in `data-scroll-container` and divide it using `data-scroll-section`. These were removed in the v5 rewrite. With v5, follow the current docs instead of copying old wrappers. Unnecessary attributes are confusing to future readers, even if the browser ignores them.

## Inspect attributes in JavaScript

For learning, you can read the attribute yourself:

```js
const art = document.querySelector('.hero-art');
console.log(art.dataset.scrollSpeed); // "0.35"
```

Values in `dataset` are strings. Convert them if you perform numeric calculations:

```js
const speed = Number(art.dataset.scrollSpeed);
console.log(speed * 2); // 0.7
```

The library handles its own documented attributes; you usually do not need to manually read them.

## Markup quality checklist

- Keep meaningful headings, links, images, and controls semantic.
- Add useful alternative text to informative images.
- Do not put essential information only in a decorative animation.
- Use the attributes supported by the installed major version.
- Keep motion targets small and intentional.

## Exercises

1. Does `data-scroll` animate an element if Locomotive Scroll is not loaded?
2. What type does `element.dataset.scrollSpeed` return?
3. Should a v5 page add `data-scroll-section` because an old video uses it?

### Answers

1. No. It is just an HTML data attribute; JavaScript must load and initialize the library for its effect.
2. A string. Convert it with `Number(...)` when doing numeric calculations.
3. No. Use the version-specific current docs. The attribute belongs to older v4 patterns and was removed in v5.

## Challenge: mark up one thoughtful effect

Add one scroll effect to a decorative image on your practice page. Keep the image's alt text, caption, and surrounding content useful if the effect is absent.

### Example answer

```html
<figure data-scroll data-scroll-speed="0.25">
  <img src="lake.jpg" alt="A quiet lake beneath a tree-covered hill">
  <figcaption>A small detail from the trip.</figcaption>
</figure>
```

The effect is on the decorative figure as a whole, but the image has meaningful alt text and a caption. If the page is about a purely decorative background, use empty alt text (`alt=""`) instead of inventing information.

## Key takeaways

- Data attributes are metadata until a script acts on them.
- Use one purposeful target, not attributes everywhere.
- Match markup to the installed Locomotive Scroll version.

## References

- [MDN: HTML data attributes](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Use_data_attributes)
- [Official v5 quick start](https://github.com/locomotivemtl/locomotive-scroll#quick-start)
- [Official breaking changes](https://github.com/locomotivemtl/locomotive-scroll/releases)
