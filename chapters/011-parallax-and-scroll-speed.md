# Chapter 011 — Parallax and Scroll Speed

## Learning goals

You will add a parallax speed to one element, interpret positive and negative values, and choose settings that work well across devices.

## What parallax means

Parallax is the visual impression of depth created when foreground and background layers move at different rates. Locomotive Scroll v5 supports a declarative version through `data-scroll-speed`:

```html
<div class="poster" data-scroll data-scroll-speed="0.25">
  <img src="poster-art.jpg" alt="Abstract poster artwork in blue and orange">
</div>
```

The speed value is relative to the scroll container's size, rather than a fixed pixel distance. Small values such as `0.1` to `0.5` are a sensible starting range in the official guide. A negative value reverses the direction:

```html
<span data-scroll data-scroll-speed="-0.15">Slow reverse movement</span>
```

Avoid large values until you understand how they behave. A fast-moving element can leave its layout area, overlap text, or distract from the content.

## The geometry in simple terms

The element's movement is related to its progress through the viewport, the scroll container's height (or width for horizontal scrolling), and the speed you set. This means the same numeric speed can cover a different number of pixels on a taller viewport. It is designed to scale with the container, not act like `top: 10px`.

Start with one target and observe its entire journey into and out of view. If it looks like it jumps, check the surrounding layout, size of the image, and whether you copied an attribute from the correct version.

## Touch and reduced motion

In v5, parallax is disabled on touch devices by default to preserve more natural scrolling performance. You can opt in for one element with `data-scroll-enable-touch-speed`, but enabling it can make scrolling less smooth on lower-powered devices. Test on actual target devices.

The library also turns its parallax off when the user requests reduced motion, by default. Do not disable this setting just to force an effect to play.

```html
<!-- Default: speed effect is not forced on touch devices -->
<div data-scroll data-scroll-speed="0.2">Decorative art</div>
```

## Exercises

1. What does a negative speed value do?
2. Why is `0.2` a better starting test than `4`?
3. Is touch parallax enabled by default in current v5?

### Answers

1. It makes the element move in the opposite direction from a positive speed value.
2. Small changes are easier to inspect and less likely to move the element far from its layout or distract from reading.
3. No. It is disabled by default for touch devices; an opt-in exists, but should be tested carefully.

## Challenge: design a balanced hero

Add one decorative layer to your hero. Give it subtle parallax, and make sure the heading remains still and readable.

### Example answer

```html
<section class="hero">
  <div class="hero__shape" data-scroll data-scroll-speed="0.18" aria-hidden="true"></div>
  <h1>Design that tells a story</h1>
</section>
```

```css
.hero { position: relative; min-height: 80vh; overflow: clip; }
.hero__shape { position: absolute; width: 18rem; height: 18rem; right: 8%; top: 20%; border-radius: 50%; background: #d9e5ff; }
.hero h1 { position: relative; max-width: 12ch; }
```

`aria-hidden="true"` is suitable here only because the shape is decorative and communicates no information. The title stays in normal flow above it.

## Key takeaways

- `data-scroll-speed` adds relative parallax; small values are a good starting point.
- Negative speed reverses movement.
- Touch and reduced-motion behavior deserve deliberate testing.

## References

- [Official `data-scroll-speed` documentation](https://scroll.locomotive.ca/docs/documentation/attributes#data-scroll-speed)
- [Official options: touch speed and reduced motion](https://scroll.locomotive.ca/docs/documentation/options)
