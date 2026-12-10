# Chapter 001 — Learning Roadmap and Prerequisites

## What you will learn

By the end of this chapter, you will know what to install, what to learn first, and how to practice Locomotive Scroll without copying code blindly. This chapter does not require you to know animation libraries.

## What is Locomotive Scroll?

Locomotive Scroll is a JavaScript library for scroll-related behavior. Depending on the version, it can help detect when an element enters the viewport, create a parallax effect, and provide smooth scrolling. The current v5 documentation describes a library built on Lenis; older v4 tutorials use a substantially different API. We will label code by version throughout these notes.

Scrolling itself is already built into the browser. A library is an optional helper. Use it only when it improves the experience or makes an interaction easier to maintain.

## What you should know first

You can learn the course in order, but these basics will make the examples easier:

1. **HTML:** headings, sections, links, images, classes, and `data-*` attributes.
2. **CSS:** selectors, layout, `transform`, transitions, media queries, and focus styles.
3. **JavaScript:** variables, functions, imports, events, and basic debugging.
4. **Browser tools:** opening DevTools, reading the Console, and refreshing a page.

If you are new to JavaScript, pause at the code and identify the inputs, outputs, and event flow before continuing.

## A useful mental model

Think of a scroll effect as three separate pieces:

1. **Markup** identifies the element that should participate.
2. **The library** observes scroll position or viewport entry.
3. **CSS or JavaScript** changes appearance or behavior in response.

For example, this v5-style markup asks the library to move one element at half the normal scroll speed:

```html
<p data-scroll data-scroll-speed="0.5">A gentle parallax example</p>
```

That attribute alone does not install the library. The project must also import the package, its CSS, and initialize it. Exact behavior can depend on the installed release and device settings, so run the example in your own project.

## Prepare a tiny practice page

Create a folder and add `index.html`, `styles.css`, and `main.js`. Start with ordinary scrolling and content:

```html
<main>
  <section class="intro">
    <h1>My first scroll page</h1>
    <p>We will add one effect only after the page works without it.</p>
  </section>
  <section class="story">
    <h2>Second section</h2>
    <p>Put enough real content here to make the page scroll.</p>
  </section>
</main>
```

```css
body { margin: 0; font: 1rem/1.6 system-ui, sans-serif; }
section { min-height: 100vh; padding: 3rem; box-sizing: border-box; }
.intro { background: #e8f0ff; }
.story { background: #f4efe8; }
```

Open the page and confirm that it scrolls with the browser before adding a library. This baseline helps you notice if a future change breaks ordinary navigation.

## The course path

- Chapters 002–008 explain browser scrolling, version choice, setup, and the first instance.
- Chapters 009–024 teach detection, motion, navigation, accessibility, layout, and performance.
- Chapters 025–030 cover framework integration and debugging.
- Chapters 031–034 guide projects and production checks.
- Chapters 035–037 provide review material, a glossary, and a capstone.

## Exercises

1. In your own words, explain the difference between browser scrolling and a scroll library.
2. Find one element in your starter page that could reasonably receive a scroll effect. Name one element that should stay still.
3. Open DevTools and locate the Console. Refresh the page and check whether an error appears.

### Answers

1. The browser already moves the document and handles keyboard/touch input. A library adds optional observations or motion behavior on top of that.
2. A decorative image or a short section heading may receive a subtle effect. Navigation controls, long paragraphs, and essential instructions should usually remain easy to read and reach.
3. With the starter files above, the Console should show no page errors. A missing file or typo may create an error; read the first error and check its filename and line.

## Challenge: write your learning goal

Make a one-sentence goal and a small completion checklist for your page.

**Example answer:** “I will create a three-section portfolio page with one subtle parallax image, working keyboard navigation, and a reduced-motion alternative.” Checklist: page works without JavaScript; links work; effect is subtle; mobile layout is readable; reduced motion is respected.

## Key takeaways

- Build a working page before adding scroll behavior.
- Know whether a tutorial targets v4 or v5 before pasting its code.
- Keep essential content readable and navigable without animation.

## References

- [Locomotive Scroll documentation](https://scroll.locomotive.ca/docs/)
- [Official repository and quick start](https://github.com/locomotivemtl/locomotive-scroll)
