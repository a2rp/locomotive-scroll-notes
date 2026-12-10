# Chapter 027 — Vue Integration

## Learning goals

You will initialize Locomotive Scroll after Vue renders the component DOM, store the instance, and destroy it when the component unmounts.

## Use Vue lifecycle hooks

Vue's `onMounted` hook runs after the component's DOM tree has been created and inserted. `onUnmounted` is the place to clean up manually created side effects. A dynamic import inside `onMounted` keeps browser-oriented setup on the client:

```vue
<script setup>
import { onMounted, onUnmounted } from 'vue';

let scroll;
let cancelled = false;

onMounted(async () => {
  const { default: LocomotiveScroll } = await import('locomotive-scroll');
  if (!cancelled) scroll = new LocomotiveScroll();
});

onUnmounted(() => {
  cancelled = true;
  scroll?.destroy();
});
</script>

<template>
  <main>
    <h1 data-scroll data-scroll-speed="0.2">A Vue page</h1>
    <section><h2>Details</h2><p>Readable content stays in the page.</p></section>
  </main>
</template>
```

Import the package CSS once from your application entry or the global stylesheet entry supported by your build tool:

```js
import 'locomotive-scroll/dist/locomotive-scroll.css';
```

The `cancelled` flag handles unmounting while the dynamic import is unresolved. In TypeScript, add the appropriate instance type from the installed package.

## Keep one owner

Do not initialize the library from a template expression or a reactive watcher that runs for every content change. Keep ownership in one component. If several pages share one instance, move it to a persistent application-level owner and plan how dynamic scroll targets are registered.

## Exercises

1. Which hook runs after Vue inserts the component DOM?
2. Which hook is used for cleanup?
3. Why does the example use a dynamic import?

### Answers

1. `onMounted`.
2. `onUnmounted`.
3. It keeps browser-only package initialization in client lifecycle code and handles projects that also render on the server.

## Challenge: mount/unmount safely

Render this component conditionally, toggle it off and on, and confirm there is only one active instance each time. Check for duplicated callbacks and Console errors.

### Example answer

The component owns a single `scroll` variable. Its `onUnmounted` hook calls `destroy()`. The `cancelled` flag prevents a delayed import from creating an orphaned instance after unmount. If callbacks are also registered manually, remove them in the same hook.

## Key takeaways

- Mount after DOM exists; destroy on unmount.
- Use one clear owner for the instance.
- Account for asynchronous imports and server rendering.

## References

- [Vue Composition API lifecycle hooks](https://vuejs.org/api/composition-api-lifecycle.html)
- [Locomotive Scroll methods](https://scroll.locomotive.ca/docs/documentation/methods)
