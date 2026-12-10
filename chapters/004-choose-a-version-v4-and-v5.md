# Chapter 004 — Choose a Version: v4 and v5

## Learning goals

By the end, you can tell which Locomotive Scroll API a code sample uses, choose a version for a project, and avoid mixing incompatible snippets.

## Why the version matters

Locomotive Scroll v5 is a substantial rewrite built on Lenis. Old tutorials often target v4. Some ideas are similar, but setup, markup, scrolling internals, and available attributes differ. A code sample can look plausible and still do nothing if it belongs to another major version.

The v5 rewrite removed or changed several v4 features, including `data-scroll-container`, `data-scroll-section`, `data-scroll-sticky`, `data-scroll-direction`, `data-scroll-target`, the ModularJS integration, and the custom scrollbar. **Version detail:** `data-scroll-delay` was absent in early v5 releases, but the current v5.1 docs reintroduced it with updated behavior. This is a good example of why migration advice must be checked against the exact installed release. For sticky layouts, v5 guidance is to use CSS `position: sticky`.

| Concern | Legacy v4 tutorials | Current v5 line |
| --- | --- | --- |
| Core approach | Locomotive's earlier scroll implementation | Built on Lenis |
| Typical setup | Often passes an element and options to the constructor | Quick start uses `new LocomotiveScroll()` |
| Container/section attributes | Common in examples | Not required; removed in v5 |
| Sticky effect | May use a library attribute | Use CSS sticky positioning |
| Delay/trailing motion | v4 delay behavior | Absent in early v5; available again with updated behavior in current v5.1 |
| Scrollbar | Some setups use a custom scrollbar | Native scrollbar |
| Migration | Keep old APIs only if staying on v4 | Follow the official migration guide |

This table is a guide, not a full API reference. The installed package's version is the final clue.

## Check the version in a project

For an npm project, inspect `package.json` or run:

```bash
npm list locomotive-scroll
```

Example package entry:

```json
{
  "dependencies": {
    "locomotive-scroll": "^5.1.1"
  }
}
```

The version range means npm may install a compatible later v5 release; your lockfile records the resolved version. For repeatable deployments, commit the lockfile and use the same package manager consistently.

## Compare the markup

A v5 quick-start example can be as small as:

```html
<main>
  <h1 data-scroll data-scroll-speed="0.3">A gentle movement</h1>
</main>
```

A legacy v4 tutorial may wrap content in elements like these:

```html
<div data-scroll-container>
  <section data-scroll-section>
    <h1 data-scroll data-scroll-speed="0.3">A legacy v4 example</h1>
  </section>
</div>
```

Do not add the legacy container simply because an old article has it. For v5, follow the current docs and keep the markup appropriate to that release. If maintaining an existing v4 site, use the v4 documentation and do not partially migrate attributes.

## Choosing for new work

For a new learning project, use the current stable package version shown by the official release page, then pin and record it. If your project already uses v4, first assess the cost of a migration: inspect all attributes, constructor options, callbacks, CSS, and integrations. Major upgrades should be tested in a branch, not improvised by changing one import.

## Exercises

1. A tutorial has `data-scroll-section` and `data-scroll-sticky`. Which API generation is it likely written for?
2. Your package file says `locomotive-scroll: "^5.1.1"`. Should you copy a v4 constructor with an `el` and `smooth` option without checking the v5 docs?
3. Where can you verify the exact resolved package version?

### Answers

1. It is likely a v4 tutorial. These attributes are listed among v5 removals/changes.
2. No. Check the documentation for the installed version and adapt the example rather than combining APIs.
3. Check the package manager lockfile; `npm list locomotive-scroll` can also show the installed tree.

## Challenge: label a snippet

Given this code, write a note that tells a teammate what to check before using it:

```html
<div data-scroll-container>
  <div data-scroll data-scroll-speed="2">Artwork</div>
</div>
```

### Example answer

“This markup includes a legacy container convention. Before using it, confirm the project uses the matching v4 release. For v5, remove old-only markup and follow the current v5 documentation. Keep the decorative speed value modest and test the page with reduced motion and touch input.”

## Key takeaways

- Major version is part of the example; check it before copying code.
- v5 is built on Lenis and removes several v4-specific attributes.
- Pin and record the version used in a project.

## References

- [Official v5 documentation](https://scroll.locomotive.ca/docs/)
- [Official v5 release notes and breaking changes](https://github.com/locomotivemtl/locomotive-scroll/releases)
- [Migration guide](https://scroll.locomotive.ca/docs/documentation/migration-guide)
