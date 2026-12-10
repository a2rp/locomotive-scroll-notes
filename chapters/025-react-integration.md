# Chapter 025 — React Integration

## Learning goals

You will create one Locomotive Scroll instance from a React effect, keep a reference to it, and destroy it when the owning component unmounts.

## Treat the library as an external system

React renders and updates the DOM. Locomotive Scroll is an external library that attaches behavior to that DOM. React's `useEffect` is a natural place to synchronize with an external system after the component is mounted. Its cleanup function should undo the setup.

```jsx
import { useEffect } from 'react';
import LocomotiveScroll from 'locomotive-scroll';
import 'locomotive-scroll/dist/locomotive-scroll.css';

export default function ScrollExperience() {
  useEffect(() => {
    const scroll = new LocomotiveScroll();

    return () => {
      scroll.destroy();
    };
  }, []);

  return (
    <main>
      <h1 data-scroll data-scroll-speed="0.2">A React page</h1>
      <section>
        <h2>Project details</h2>
        <p>Content is rendered by React and remains in the document.</p>
      </section>
    </main>
  );
}
```

The empty dependency array means this effect is associated with this component's mount/unmount cycle. If the effect uses changing props or state, include those dependencies and expect React to clean up and set up again when they change.

## Development Strict Mode

In React development Strict Mode, React may run an extra setup-cleanup cycle to help reveal missing cleanup. That is expected. If this causes multiple effects or errors, make the setup and cleanup symmetrical; do not silence the behavior with a global “already initialized” flag that prevents a legitimate remount.

## Let React own the markup

Use JSX to render elements and attributes. Avoid manually changing React-managed DOM with `innerHTML` or replacing nodes after render. If content changes, let React update it; then consult the library's documented dynamic-element behavior if necessary.

## Exercises

1. Which React hook is used in the example to initialize the library?
2. Why does the returned cleanup call `destroy()`?
3. What should you do if props used by the effect can change?

### Answers

1. `useEffect`.
2. It releases the library instance and associated resources when the component is removed or the effect re-runs.
3. Include the reactive values in the dependency list and make cleanup symmetrical so the old instance is destroyed before a new one is created.

## Challenge: support an enabled prop

Add an `enabled` prop. Create an instance only when enabled and destroy it when disabled or when the component unmounts.

### Example answer

```jsx
function ScrollExperience({ enabled }) {
  useEffect(() => {
    if (!enabled) return;

    const scroll = new LocomotiveScroll();
    return () => scroll.destroy();
  }, [enabled]);

  return <main><h1 data-scroll>Content stays visible</h1></main>;
}
```

## Key takeaways

- Initialize in an effect and destroy in its cleanup.
- Expect development Strict Mode to test cleanup.
- Keep React responsible for rendering its own DOM.

## References

- [React `useEffect` reference](https://react.dev/reference/react/useEffect)
- [Locomotive Scroll methods](https://scroll.locomotive.ca/docs/documentation/methods)
