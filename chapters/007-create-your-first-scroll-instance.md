# Chapter 007 — Create Your First Scroll Instance

## Learning goals

You will initialize Locomotive Scroll v5 once, place the code in the right file, and recognize common timing and duplicate-instance mistakes.

## Create an instance

After installing the package and importing its stylesheet, create an instance in your module entry file:

```js
import LocomotiveScroll from 'locomotive-scroll';
import 'locomotive-scroll/dist/locomotive-scroll.css';

const locomotiveScroll = new LocomotiveScroll();
```

This is the current official quick-start shape. It uses the v5 constructor shown in the current docs. Older v4 examples often pass a scroll element and legacy options; do not paste those options into this v5 example.

The variable stores a reference to the created instance. Keeping that reference is useful for later methods or cleanup. A variable name such as `scroll` also works:

```js
const scroll = new LocomotiveScroll();
```

Choose a descriptive name and use it consistently.

## Make sure the HTML is ready

An imported JavaScript module runs after the browser has parsed the module script element. If you place the module script in the document head, the browser's module behavior is deferred by default. The key practical rule is: make sure the elements you intend to observe exist when initialization runs, and follow the chosen version's documented behavior.

For a simple page:

```html
<main>
  <h1 data-scroll data-scroll-speed="0.3">A little motion</h1>
  <p>Ordinary text remains easy to read.</p>
</main>
```

If the file is not loaded, inspect the Network panel for `main.js`. If the module loads but initialization throws, read the first error in the Console and verify both imports.

## Initialize once

Avoid creating an instance every time a scroll event fires or every time a button is clicked. A second instance may attach additional listeners or duplicate work. In a plain page, initialize once when the page starts. In a framework, create the instance at the correct component lifecycle point and destroy it during cleanup; framework examples come later.

## Quick verification checklist

1. `locomotive-scroll` appears in the installed dependency tree.
2. The main JavaScript file is loaded as a module.
3. The package CSS import resolves.
4. There is one instance initialization.
5. The Console has no initialization error.
6. At least one supported element has the documented markup.

## Exercises

1. What does `new LocomotiveScroll()` do in the quick-start example?
2. Should initialization happen inside a `scroll` event handler?
3. You see “LocomotiveScroll is not defined” after using an import. What should you inspect first?

### Answers

1. It constructs and stores a library instance, which can observe the page and apply supported behavior.
2. No. Create one instance at the correct startup/lifecycle point, not once per scroll event.
3. Inspect whether the module script is loaded as `type="module"`, whether the import path resolves, and whether the variable name is spelled consistently.

## Challenge: add a safe startup message

Add a message after initialization that helps you confirm it ran. Do not print on every scroll frame.

### Example answer

```js
const locomotiveScroll = new LocomotiveScroll();
console.info('Locomotive Scroll instance created');
```

This log is for development. Remove noisy diagnostics before shipping, or keep only useful debug output behind your project's development checks.

## Key takeaways

- Keep one instance reference.
- Use the constructor from the documentation matching your installed version.
- Diagnose missing modules and initialization failures separately.

## References

- [Official quick start](https://github.com/locomotivemtl/locomotive-scroll#quick-start)
- [Official usage guide](https://github.com/locomotivemtl/locomotive-scroll/blob/main/packages/docs/docs/getting-started/usage.md)
