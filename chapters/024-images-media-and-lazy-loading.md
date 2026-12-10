# Chapter 024 — Images, Media, and Lazy Loading

## Learning goals

You will provide useful image alternatives, reserve layout space, choose which images to lazy-load, and make parallax work with image crops.

## Give images dimensions

Image files often load after the page markup. Without dimensions or a reserved aspect ratio, the browser may shift content when the image arrives. Include intrinsic width and height:

```html
<img
  src="coast.jpg"
  width="1200"
  height="800"
  alt="Rocky shoreline beside blue water"
>
```

CSS can keep the image responsive without losing the ratio:

```css
img { display: block; max-width: 100%; height: auto; }
```

For a fixed crop, use a wrapper and `object-fit`:

```css
.image-frame { aspect-ratio: 4 / 3; overflow: hidden; }
.image-frame img { width: 100%; height: 100%; object-fit: cover; }
```

## Write useful alternative text

If an image conveys information, describe the relevant information concisely. If it is decorative and the same information is already present in nearby text, use `alt=""`. Do not write “image of” unless the distinction matters.

Parallax does not change the need for alt text. A screen reader does not infer a meaningful description from movement.

## Lazy-load thoughtfully

For images far below the initial viewport, native lazy loading can reduce early network work:

```html
<img src="gallery-03.jpg" width="1200" height="800" loading="lazy" alt="A red door in a stone wall">
```

Avoid lazy-loading the main hero image if it is expected to be visible immediately; delaying that image can make the initial page experience worse. Reserve dimensions whether or not an image is lazy-loaded.

## Parallax images

Apply parallax to a containing frame when you want the crop to remain clipped:

```html
<figure class="image-frame" data-scroll data-scroll-speed="0.2">
  <img src="coast.jpg" width="1200" height="800" alt="Rocky shoreline beside blue water">
</figure>
```

```css
.image-frame { aspect-ratio: 4 / 3; overflow: clip; }
.image-frame img { width: 100%; height: 100%; object-fit: cover; }
```

Test that the effect does not expose empty edges or cover text. Keep movement subtle and honor the library's touch and reduced-motion behavior.

## Exercises

1. What do `width` and `height` help the browser reserve before the image loads?
2. Should an image far below the fold usually be a candidate for `loading="lazy"`?
3. Should the main immediately visible hero image always be lazy-loaded?

### Answers

1. Its intrinsic aspect ratio and layout space, reducing unexpected layout shift.
2. Yes, it may be appropriate, especially on a long page.
3. No. Lazy-loading the main visible image can delay important content; choose based on the actual page and loading strategy.

## Challenge: make an image card stable

Build a responsive image card with dimensions, an appropriate alt value, and a small optional scroll effect. Check the card before and after the image loads.

### Example answer

```html
<figure class="image-frame" data-scroll data-scroll-speed="0.15">
  <img src="garden.jpg" width="1200" height="900" loading="lazy" alt="A narrow path through a green garden">
</figure>
```

```css
.image-frame { aspect-ratio: 4 / 3; overflow: clip; }
.image-frame img { width: 100%; height: 100%; display: block; object-fit: cover; }
```

If the image is the page's main hero image and visible immediately, remove `loading="lazy"`. If it is only decorative, use empty alt text instead.

## Key takeaways

- Reserve image space and use an accurate `alt` value.
- Lazy-load below-the-fold media, not automatically every image.
- Test parallax crops, touch behavior, and reduced motion.

## References

- [MDN: `<img>` attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img#attributes)
- [MDN: lazy loading](https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading)
- [Official Locomotive Scroll attributes](https://scroll.locomotive.ca/docs/documentation/attributes)
