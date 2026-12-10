# Chapter 031 — Build a Scroll-Story Landing Page

## Project goal

Build a short landing page with three story sections, one subtle decorative parallax layer, ordinary anchor navigation, and a reduced-motion-safe class transition. The content must remain readable if JavaScript fails.

## Plan before coding

Choose a simple story, such as a community garden: introduction, how it works, and how to join. Write the headings and paragraphs first. Identify one decorative shape that can move without carrying information.

## Markup

Use semantic sections and stable link targets:

```html
<header class="site-header">
  <a href="#top">Garden Notes</a>
  <nav aria-label="Main navigation">
    <a href="#how">How it works</a>
    <a href="#join">Join</a>
  </nav>
</header>

<main id="top">
  <section class="hero" data-scroll data-scroll-class="hero-seen">
    <span class="hero__shape" data-scroll data-scroll-speed="0.18" aria-hidden="true"></span>
    <h1>A garden grows when everyone helps</h1>
    <p>Neighbors share tools, seeds, and a little time outdoors.</p>
    <a class="button" href="#how" data-scroll-to>See how it works</a>
  </section>
  <section class="story" id="how">
    <h2>Start with a small patch</h2>
    <p>Choose a sunny space, prepare the soil, and plant what your neighbors enjoy.</p>
  </section>
  <section class="story" id="join">
    <h2>Join a weekend session</h2>
    <p>Bring gloves if you have them. Shared tools are available.</p>
  </section>
</main>
```

## Styles

```css
* { box-sizing: border-box; }
html { scroll-behavior: auto; }
body { margin: 0; color: #192719; font: 1rem/1.65 system-ui, sans-serif; }
.site-header { position: sticky; top: 0; display: flex; justify-content: space-between; padding: 1rem 5vw; background: #fff; z-index: 2; }
.site-header nav { display: flex; gap: 1rem; }
.hero, .story { min-height: 80vh; padding: clamp(2rem, 8vw, 8rem); }
.hero { position: relative; overflow: clip; background: #e8f1d9; }
.hero h1, .hero p, .hero a { position: relative; max-width: 14ch; }
.hero__shape { position: absolute; right: 10%; top: 20%; width: 15rem; aspect-ratio: 1; border-radius: 50%; background: #c3d98f; }
.story:nth-child(2) { background: #fff9e8; }
.story:nth-child(3) { background: #e7f0e9; }
section[id] { scroll-margin-top: 5rem; }
a:focus-visible { outline: 3px solid #173f91; outline-offset: 4px; }
.hero-seen .hero__shape { outline: 2px solid #53763c; }
@media (max-width: 40rem) { .site-header { align-items: flex-start; flex-direction: column; } .site-header nav { flex-wrap: wrap; } .hero__shape { width: 8rem; right: 4%; } }
@media (prefers-reduced-motion: reduce) { *, *::before, *::after { scroll-behavior: auto !important; transition-duration: 0.01ms !important; } }
```

The fixed content remains visible. The shape is explicitly decorative, and touch parallax remains off by default. Keep CSS `scroll-margin` matched to the header height.

## JavaScript

In your module entry, import the package and CSS, then create one instance:

```js
import LocomotiveScroll from 'locomotive-scroll';
import 'locomotive-scroll/dist/locomotive-scroll.css';

const scroll = new LocomotiveScroll();
```

This project uses the v5 API. Confirm the version in `package.json` before running the code.

## Exercises

1. Make the Join link point to the correct section.
2. Name two ways a visitor can reach the “How it works” section without a mouse.
3. Which element has parallax, and why is it safe to hide from assistive technology?

### Answers

1. Its `href="#join"` matches the `id="join"` section.
2. Tab to the link and press Enter; use a screen reader's link list or browser keyboard navigation. The regular anchor provides the destination.
3. The circle `.hero__shape` moves, and it is purely decorative with no information of its own, so `aria-hidden="true"` is appropriate.

## Challenge: personalize the story

Replace the garden text with a cause you care about. Add a fourth section and navigation link. Keep the parallax on one decorative element only and test reduced motion.

### Example solution notes

I chose a neighborhood book exchange. The new section has `id="donate"`, and the nav uses `href="#donate"`. I kept the cards and instructions static so readers can scan them quickly. The hero circle moves slowly on desktop, but remains still for touch and reduced-motion users.

## Completion checklist

- [ ] Page works and links navigate before JavaScript enhancement.
- [ ] There is one subtle parallax target.
- [ ] Layout works at narrow widths and browser zoom.
- [ ] Keyboard focus is visible.
- [ ] Reduced motion stops or simplifies movement.
- [ ] No content is hidden waiting for an animation.

## References

- [Official v5 usage](https://scroll.locomotive.ca/docs/getting-started/usage)
- [Official attributes](https://scroll.locomotive.ca/docs/documentation/attributes)
