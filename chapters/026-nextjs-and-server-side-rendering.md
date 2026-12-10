# Chapter 026 — Next.js and Server-Side Rendering

## Learning goals

You will keep browser-only initialization out of the server render, load Locomotive Scroll in a Client Component, and destroy it during cleanup.

## Server and client code are different

Next.js App Router pages and layouts are Server Components by default. Browser APIs and lifecycle effects belong in Client Components. Even a Client Component can be prerendered to HTML, so code that reads `window` while the module is being evaluated can still fail during server rendering.

Load the global stylesheet in the app's root layout:

```tsx
// app/layout.tsx
import 'locomotive-scroll/dist/locomotive-scroll.css';

export default function RootLayout({ children }) {
  return <html lang="en"><body>{children}</body></html>;
}
```

Create a small Client Component that dynamically imports the package inside `useEffect`:

```tsx
'use client';

import { useEffect } from 'react';

export default function ScrollEffects() {
  useEffect(() => {
    let cancelled = false;
    let scroll;

    import('locomotive-scroll').then(({ default: LocomotiveScroll }) => {
      if (cancelled) return;
      scroll = new LocomotiveScroll();
    });

    return () => {
      cancelled = true;
      scroll?.destroy();
    };
  }, []);

  return null;
}
```

Render `<ScrollEffects />` once in the part of the app that owns the scroll page. The `cancelled` flag handles the case where the component unmounts before the dynamic import resolves. For production TypeScript, type the instance using the package's exported types or a local type appropriate to the installed release.

Put `data-scroll` markup in the Server Component or Client Component that owns the content. The HTML can be rendered on the server; only the library setup needs the browser.

## Avoid common mistakes

- Do not access `window` at the top level of a server-rendered module.
- Do not add `'use client'` to every file; isolate the interactive boundary.
- Do not initialize the instance in a render function.
- Ensure the component is rendered only once per scroll experience.
- Test client-side route changes and cleanup.

## Exercises

1. Which directive marks a file as a Client Component?
2. Why is the import inside `useEffect` in this example?
3. What does the `cancelled` flag prevent?

### Answers

1. `'use client'` at the top of the file, before imports.
2. It defers loading and instance creation until the client effect runs, avoiding browser-dependent evaluation during the server render.
3. It prevents a late-resolving dynamic import from creating an instance after the component has unmounted.

## Challenge: route navigation test

Navigate from the scroll page to another route and back. Check that the Console has no “window is not defined” error and that callbacks do not duplicate. If an instance is owned by a route-level component, confirm its cleanup runs on route change.

### Example answer

Keep the `<ScrollEffects />` component next to the route content that owns its scroll instance. The effect returns `scroll.destroy()`, and the dynamic import checks `cancelled` before construction. If the whole site shares one scrolling instance, move ownership to a persistent layout instead and initialize only once.

## Key takeaways

- Next.js separates server rendering from browser-only effects.
- Keep the client boundary small and initialize in a lifecycle effect.
- Handle asynchronous import completion and route cleanup.

## References

- [Next.js Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js `use client` directive](https://nextjs.org/docs/app/api-reference/directives/use-client)
- [React `useEffect`](https://react.dev/reference/react/useEffect)
