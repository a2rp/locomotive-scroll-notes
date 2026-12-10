# Chapter 037 — Final Capstone Project

## Goal: build an accessible project story

Create a small portfolio case-study page using the skills from this course. It will include semantic content, real anchor navigation, one in-view state, one restrained parallax image, a local progress indicator, reduced-motion styling, and lifecycle cleanup.

## Step 1: set up the project

Use a module-based app with the current Locomotive Scroll v5 package and its stylesheet. Confirm the installed version. Do not copy legacy v4 container markup.

```bash
npm install locomotive-scroll
```

## Step 2: write meaningful HTML

```html
<header class="site-header">
  <a href="#top">Field Notes Studio</a>
  <nav aria-label="Case study navigation">
    <a href="#problem">Problem</a>
    <a href="#result">Result</a>
  </nav>
</header>

<main id="top">
  <section class="hero" data-scroll data-scroll-class="hero-entered">
    <p class="eyebrow">Case study · 2026</p>
    <h1>Making neighborhood events easier to find</h1>
    <p>We helped a local center make its schedule clear on every screen.</p>
    <a href="#problem" data-scroll-to>Read the case study</a>
  </section>

  <section class="case-section" id="problem">
    <h2>The problem</h2>
    <p>Event details were scattered across flyers and social posts.</p>
    <figure class="case-art" data-scroll data-scroll-speed="0.16" data-scroll-css-progress>
      <img src="community-room.jpg" width="1400" height="900" alt="A bright community room set up with chairs for a public meeting">
      <figcaption>A shared room prepared for a neighborhood meeting.</figcaption>
    </figure>
  </section>

  <section class="case-section" id="result" data-scroll data-scroll-call="result-entered">
    <h2>The result</h2>
    <p>Visitors can see dates, location, and access details in one place.</p>
    <p id="case-status">The story is ready to read.</p>
  </section>
</main>
```

The anchor links work as ordinary browser links. The image has dimensions and useful alternative text. The parallax is decorative and intentionally subtle.

## Step 3: style layout and motion

```css
* { box-sizing: border-box; }
body { margin: 0; color: #202735; font: 1rem/1.65 system-ui, sans-serif; }
.site-header { position: sticky; top: 0; z-index: 2; display: flex; justify-content: space-between; gap: 1rem; padding: 1rem 5vw; background: white; }
.site-header nav { display: flex; gap: 1rem; }
.hero, .case-section { padding: clamp(2rem, 8vw, 8rem); min-height: 70vh; }
.hero { background: #e8effa; transition: border-color 300ms ease; border-top: 4px solid transparent; }
.hero-entered { border-top-color: #3157a4; }
.hero h1 { max-width: 13ch; }
.case-section:nth-of-type(2) { background: #f6f2e9; }
.case-section:nth-of-type(3) { background: #edf4ed; }
.case-art { max-width: 52rem; margin: 2rem 0; overflow: clip; }
.case-art img { display: block; width: 100%; height: auto; }
.case-art figcaption { padding-top: 0.5rem; }
section[id] { scroll-margin-top: 5rem; }
a:focus-visible { outline: 3px solid #173f91; outline-offset: 4px; }
@media (max-width: 40rem) { .site-header { flex-direction: column; } .site-header nav { flex-wrap: wrap; } }
@media (prefers-reduced-motion: reduce) { .hero { transition: none; } }
```

## Step 4: initialize and clean up

```js
import LocomotiveScroll from 'locomotive-scroll';
import 'locomotive-scroll/dist/locomotive-scroll.css';

const controller = new AbortController();
const status = document.querySelector('#case-status');

window.addEventListener('result-entered', () => {
  status.textContent = 'You have reached the result section.';
}, { signal: controller.signal });

const scroll = new LocomotiveScroll();

export function cleanupCaseStudy() {
  controller.abort();
  scroll.destroy();
}
```

The custom listener and the library instance have separate cleanup. In a framework, call this cleanup from its lifecycle hook and ensure the module is loaded only on the client where required.

## Step 5: test the finished page

1. Follow every link with a keyboard and check visible focus.
2. Test anchor targets with the sticky header.
3. Enable reduced motion and confirm the image stops moving while content stays readable.
4. Test a narrow viewport and a touch device.
5. Inspect Console and Network for errors.
6. Record a performance trace and remove any effect that causes distracting or slow movement.

## Exercises

1. Which page content is allowed to move in the sample?
2. What keeps the custom event listener from surviving cleanup?
3. Why do we use real fragment links even though `data-scroll-to` is present?

### Answers

1. Only the case image has parallax. The text, heading, navigation, and controls remain steady.
2. `controller.abort()` removes the listener registered with its signal.
3. The `href` provides the real navigation target and works as the browser's native link behavior; the data attribute enhances it.

## Final challenge: make it your own

Replace the subject with a real or imagined project. Add one section and a matching link, choose one optional motion effect, and fill out this review:

```text
My effect helps the reader by:
The page still works without JavaScript because:
The effect behaves under reduced motion by:
I verified keyboard and touch behavior by:
The installed Locomotive Scroll version is:
```

### Example answer

```text
My effect helps the reader by adding depth to the single project image.
The page still works without JavaScript because headings, paragraphs, and anchors are normal HTML.
The effect behaves under reduced motion by staying at the natural position.
I verified keyboard and touch behavior by tabbing through links and testing on a phone.
The installed Locomotive Scroll version is 5.1.x, recorded in the lockfile.
```

## You have completed the course

You now have a repeatable process: understand the native page, choose the correct library version, add the smallest useful effect, test accessibility and performance, and clean up the instance when its owner is removed.

## References

- [Locomotive Scroll documentation](https://scroll.locomotive.ca/docs/)
- [Attributes](https://scroll.locomotive.ca/docs/documentation/attributes)
- [Methods](https://scroll.locomotive.ca/docs/documentation/methods)
- [Official examples](https://scroll.locomotive.ca/docs/examples)
