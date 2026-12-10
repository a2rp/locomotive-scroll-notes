# Chapter 006 — Installation, Imports, and Styles

## Learning goals

You will add Locomotive Scroll to a small JavaScript project, import its stylesheet, and know where to look when an import fails. Examples here target the current v5 line.

## Install the package

In the terminal, move into the project folder that contains `package.json`. Then install the package:

```bash
npm install locomotive-scroll
```

This adds the dependency and updates the package files. Check the installed version with:

```bash
npm list locomotive-scroll
```

If the project is deliberately following the v5 chapters, use a v5 release and commit the lockfile. Never assume a tutorial's package version matches the one already in an older project.

## Import JavaScript and CSS

In a module file such as `main.js`, import the package and its base styles:

```js
import LocomotiveScroll from 'locomotive-scroll';
import 'locomotive-scroll/dist/locomotive-scroll.css';

console.log(typeof LocomotiveScroll);
```

The first line makes the constructor available to JavaScript. The CSS import includes library styles expected by its current setup. Many bundlers, including common Vite setups, understand CSS imports in JavaScript. If yours does not, follow the stylesheet-loading instructions for that tool.

Your HTML must load the module file:

```html
<script type="module" src="main.js"></script>
```

Do not import the same package twice from separate entry points unless you have a clear reason; duplicate initialization can produce confusing behavior.

## Common setup mistakes

- **`npm` cannot find `package.json`:** run the install command from the project root or initialize the project using your chosen toolchain.
- **Module not found:** make sure installation finished and the import spelling is exact.
- **CSS import fails:** confirm the package is installed and your bundler supports CSS imports; use the official CSS link/import method for your setup.
- **Nothing happens:** check the Console for errors, verify the entry script loaded, and inspect the HTML attributes in later chapters.
- **Using a CDN:** use the official documented bundle URL and its matching CSS. Do not mix a CDN script with package imports unless you know which instance is being used.

## Verify the installation

Start the local dev server, open the page, and check the Console. The page should still render. An installed library does not yet create an instance; Chapter 007 does that.

## Exercises

1. Which command installs the dependency in an npm project?
2. Why do we import the CSS as well as the JavaScript?
3. Where can you verify the installed version?

### Answers

1. `npm install locomotive-scroll`, run from the project root.
2. The package's stylesheet provides the base styles expected by the documented setup; JavaScript alone does not load CSS automatically.
3. Run `npm list locomotive-scroll` or inspect `package.json` and the lockfile.

## Challenge: diagnose a broken stylesheet

The browser says it cannot resolve `locomotive-scroll/dist/locomotive-scroll.css`. Write a short checklist before changing code.

### Example answer

1. Check the terminal is in the project that owns `package.json`.
2. Check `npm list locomotive-scroll` and reinstall if absent.
3. Verify the package's documented CSS path for the installed release.
4. Check the bundler terminal output and browser Console.
5. If the tool does not support CSS imports in JS, use the documented `<link>` alternative.

## Key takeaways

- Install in the right project and record the resolved version.
- Load both the module and documented CSS.
- Read the error message before changing multiple things at once.

## References

- [Official usage and CSS setup](https://github.com/locomotivemtl/locomotive-scroll/blob/main/packages/docs/docs/getting-started/usage.md)
- [Official Locomotive Scroll documentation](https://scroll.locomotive.ca/docs/)
