# Chapter 005 — Project Setup with HTML, CSS, and JavaScript

## Learning goals

You will build a tiny page that scrolls normally, understand the role of the three starter files, and prepare a safe place to add the library in the next chapters.

## Keep the first project small

For the early lessons, use a basic project with three files:

```text
scroll-practice/
├── index.html
├── styles.css
└── main.js
```

`index.html` contains the content and loads the styles and script. `styles.css` defines layout and appearance. `main.js` contains behavior. Keeping these roles separate makes mistakes easier to find.

Create `index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Scroll Practice</title>
    <link rel="stylesheet" href="styles.css">
    <script type="module" src="main.js"></script>
  </head>
  <body>
    <main>
      <section class="panel panel--intro">
        <h1>Scroll Practice</h1>
        <p>Start with a page that works before adding an animation library.</p>
        <a href="#details">Read the next section</a>
      </section>
      <section class="panel panel--details" id="details">
        <h2>Details</h2>
        <p>Use real content so the page has a reason to scroll.</p>
      </section>
    </main>
  </body>
</html>
```

Create `styles.css`:

```css
* { box-sizing: border-box; }
body { margin: 0; font: 1rem/1.6 system-ui, sans-serif; color: #172033; }
.panel { min-height: 100vh; padding: clamp(2rem, 7vw, 7rem); }
.panel--intro { background: #e8f0ff; }
.panel--details { background: #f4efe8; }
a:focus-visible { outline: 3px solid #173f91; outline-offset: 4px; }
```

Create `main.js`:

```js
console.info('Practice page loaded');
```

The `type="module"` attribute allows JavaScript `import` statements. We will use it when installing Locomotive Scroll. At this stage, the log simply confirms that the script loaded.

## Run and inspect the page

Open the HTML through a local development server if you have one. Module loading is more reliable through a local server than by opening a file directly. If your editor provides a local-server extension, use it; otherwise use the development server for the toolchain you already know.

Check these basics before proceeding:

- the browser shows both sections;
- the page scrolls with a wheel, trackpad, or keyboard;
- the “Read the next section” link moves to the Details heading;
- DevTools Console has no missing-file or JavaScript errors;
- the layout remains readable when the browser is narrow.

## Why we start with native scrolling

This working baseline helps separate project setup problems from library problems. If the link already fails, adding a scroll library will make debugging harder. Save a copy or commit this baseline before adding dependencies.

## Exercises

1. Change the two panel background colors and reload.
2. Add a third section with an `id` and a link to it.
3. Temporarily rename `styles.css`, reload, then restore it. What changes? What appears in the Console or Network panel?

### Answers

1. The page should keep its layout but use the new colors.
2. Example: `<a href="#contact">Contact</a>` and `<section id="contact">...</section>`. The fragment in `href` must match the section ID exactly.
3. The page loses its styles and the browser reports a failed stylesheet request, usually in the Network panel or Console. Restore the original name and verify the request succeeds.

## Challenge: add a content card

Add a card with a heading, short paragraph, and link. Make sure the card still looks understandable if the CSS is disabled.

### Example answer

```html
<article class="card">
  <h2>Project one</h2>
  <p>A short description of the project and the problem it solves.</p>
  <a href="#details">See project details</a>
</article>
```

The heading, paragraph, and link form meaningful content without animation. Styling can improve hierarchy, but should not be required to discover the information.

## Key takeaways

- Keep HTML, CSS, and JavaScript responsibilities clear.
- A module script supports modern `import` syntax.
- Verify native scrolling, links, keyboard access, and Console output first.

## References

- [MDN: HTML script element and module scripts](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script#module)
- [MDN: Responsive web design basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
