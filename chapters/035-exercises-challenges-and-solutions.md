# Chapter 035 — Exercises, Challenges, and Solutions

Use this review after Chapters 001–034. Try each question before reading its answer. Examples target current Locomotive Scroll v5 unless a question explicitly compares v4 and v5.

## Quick exercises

### 1. What does `data-scroll` do?

A. Installs the npm package.  
B. Marks an element for viewport detection.  
C. Adds a CSS transition automatically.

**Answer:** B. The package must already be loaded and initialized; CSS defines any visual transition.

### 2. In what file should you check the installed version?

**Answer:** Check the package file and lockfile, or run `npm list locomotive-scroll` in the project.

### 3. Which class is applied by default while a target is in view?

**Answer:** `is-inview`. Use `data-scroll-class` for a custom class name.

### 4. What does `data-scroll-speed="-0.2"` indicate?

**Answer:** A low-magnitude parallax movement in the reverse direction. It is relative to the scroll container, not a 0.2-pixel distance.

### 5. Does v5 require `data-scroll-container`?

**Answer:** No. It is a legacy v4 attribute and is no longer required in v5.

### 6. How do you make a link reach a section without JavaScript?

**Answer:** Use a real anchor such as `<a href="#contact">Contact</a>` and a matching `id="contact"` on the destination.

### 7. What method stops the library's current instance and associated events?

**Answer:** `scroll.destroy()`. Remove any custom listeners your code registered as part of cleanup too.

### 8. Should touch parallax be turned on for every element by default?

**Answer:** No. Current v5 disables it on touch devices by default. Only opt in after testing real devices and performance.

## Short code challenges

### 9. Add an in-view border to a card

**One answer:**

```html
<article data-scroll data-scroll-class="card-visible">Project details</article>
```

```css
article { border: 2px solid #ccd2df; }
article.card-visible { border-color: #3157a4; }
```

### 10. Create an element progress bar

**One answer:**

```html
<div class="meter" data-scroll data-scroll-css-progress></div>
```

```css
.meter { transform: scaleX(var(--progress, 0)); transform-origin: left; height: 4px; background: #3157a4; }
```

The progress variable tracks this element's own scroll range, not the full document.

### 11. Add a fixed-header gap to a target

**One answer:**

```css
section[id] { scroll-margin-top: 5rem; }
```

Measure the actual header and verify that the gap does not get added twice by another offset.

### 12. Clean up in React

**One answer:**

```jsx
useEffect(() => {
  const scroll = new LocomotiveScroll();
  return () => scroll.destroy();
}, []);
```

## Larger challenge: audit a page

Audit your own project. For every scroll effect, answer:

1. What user-facing purpose does it serve?
2. Does the content work without it?
3. Does it match the installed major version?
4. Does it work by keyboard, touch, and anchor navigation?
5. What happens with reduced motion?
6. Have you measured performance on a realistic device?

### Example answer

“Only the hero artwork has a subtle parallax effect. It decorates the introduction; the heading and CTA remain in normal flow. The project uses v5.1, real anchor links, and the default reduced-motion behavior. Touch parallax remains disabled. I checked keyboard focus and recorded a mobile performance trace.”

## Answer-checking rule

Several design challenges have more than one good solution. A strong answer states the intended behavior, uses the API for the installed version, preserves ordinary navigation, and includes a test for accessibility or performance.

## References

- [Official attributes](https://scroll.locomotive.ca/docs/documentation/attributes)
- [Official methods and options](https://scroll.locomotive.ca/docs/documentation/methods)
- [Official examples](https://scroll.locomotive.ca/docs/examples)
