# Chapter 032 — Build a Portfolio Case-Study Page

## Project goal

Create a portfolio case-study page with a clear reading order, a sticky contents list on wide screens, responsive project imagery, and one carefully chosen scroll effect.

## Plan the information

Before styling, write these sections: project summary, problem, process, result, and next project. Use headings and real content so the document works as an article even without JavaScript.

## Example markup

```html
<header class="case-header">
  <a href="/work">Back to work</a>
  <h1>Making a local library easier to use</h1>
  <p>Role: design and front-end · Year: 2026</p>
</header>

<div class="case-layout">
  <nav class="case-toc" aria-label="Case study sections">
    <a href="#problem">Problem</a>
    <a href="#process">Process</a>
    <a href="#result">Result</a>
  </nav>
  <main>
    <figure class="case-image" data-scroll data-scroll-speed="0.12">
      <img src="library.jpg" width="1400" height="900" alt="A bright reading room with shelves along one wall">
      <figcaption>The reading space after the redesign.</figcaption>
    </figure>
    <section id="problem"><h2>The problem</h2><p>Readers could not quickly find events or opening hours.</p></section>
    <section id="process"><h2>The process</h2><p>We tested clearer labels and a shorter path to key details.</p></section>
    <section id="result"><h2>The result</h2><p>Visitors can now reach hours, events, and contact details from the first screen.</p></section>
  </main>
</div>
```

## Example CSS

```css
.case-header, .case-layout { width: min(72rem, 90vw); margin-inline: auto; }
.case-header { padding-block: 5rem 2rem; }
.case-layout { display: grid; grid-template-columns: 12rem minmax(0, 1fr); gap: 3rem; }
.case-toc { position: sticky; top: 1rem; align-self: start; display: grid; gap: 0.75rem; }
.case-image { aspect-ratio: 14 / 9; overflow: clip; margin: 0 0 3rem; }
.case-image img { display: block; width: 100%; height: 100%; object-fit: cover; }
main section { padding-block: 2rem; }
main section[id] { scroll-margin-top: 2rem; }
@media (max-width: 48rem) { .case-layout { grid-template-columns: 1fr; } .case-toc { position: static; display: flex; flex-wrap: wrap; } }
```

This example uses native `position: sticky`. The scroll effect is only on the large image, not on the text or navigation. If the parallax crop causes empty edges, remove it or give the image enough overscan.

## Add the v5 setup

After installing and importing Locomotive Scroll v5 and its stylesheet, initialize one instance at page startup. In a React/Vue app, use the component lifecycle and destroy the instance when the page owner is removed.

## Exercises

1. Why does each section need a unique `id`?
2. What CSS property keeps the image crop inside its frame?
3. Which screen size changes the contents list from sticky to static?

### Answers

1. The contents links use fragment URLs such as `#process` to find the matching section.
2. `overflow: clip` on the frame clips the content; `object-fit: cover` crops the image within its area.
3. At the example's `48rem` breakpoint, the layout becomes one column and the contents list becomes static.

## Challenge: include motion as optional detail

Add a second decorative detail, but do not add movement to every section. Test a reduced-motion preference and make sure the image's meaning is still conveyed by its alt text and caption.

### Example solution notes

I added a static colored rule beside the result heading rather than another parallax target. The page now has one moving image and one static accent. Under reduced motion, the image remains in its natural position and the story can still be followed.

## Completion checklist

- [ ] The document has a clear reading order.
- [ ] Contents links point to real headings.
- [ ] Sticky navigation works with the actual scroll root.
- [ ] Image has dimensions, alternative text, and a stable crop.
- [ ] Effects remain subtle and optional.

## References

- [Locomotive Scroll v5 docs](https://scroll.locomotive.ca/docs/)
- [MDN: position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
