# Chapter 028 — GSAP and Other Animation Libraries

## Learning goals

You will assign clear responsibilities to Locomotive Scroll and GSAP, avoid two libraries fighting over the same scroll, and connect a GSAP ticker using the documented v5 option.

## Give each tool one job

Locomotive Scroll v5 provides scrolling, element detection, parallax attributes, and scroll state. GSAP provides timelines and animation tools. They can work together, but avoid having two systems independently control the same property or override one another's scroll behavior.

A good first rule is: choose one source of truth for scroll state, then connect other animation logic to it. Begin with one small effect and confirm cleanup before expanding.

## Use GSAP as the ticker when needed

The v5 options documentation shows `initCustomTicker` and `destroyCustomTicker` for using an external animation ticker. Here is the official integration shape:

```js
import LocomotiveScroll from 'locomotive-scroll';
import { gsap } from 'gsap';

const scroll = new LocomotiveScroll({
  initCustomTicker: (render) => {
    gsap.ticker.add(render);
  },
  destroyCustomTicker: (render) => {
    gsap.ticker.remove(render);
  },
});
```

Use the callbacks as documented for your installed release. Do not also enable a second independent animation loop unless you have a specific integration plan. The paired destroy callback is important so the GSAP ticker does not keep calling a disposed instance.

## Avoid competing scroll controllers

If adding GSAP ScrollTrigger, follow the current Locomotive Scroll integration examples for syncing updates. Do not let both ScrollTrigger and another smooth-scroll system independently transform the page or intercept input. Decide which tool owns the scroll container and how updates are synchronized. Test anchors, fixed elements, reduced motion, and route cleanup.

For simple reveal states, Locomotive Scroll's own in-view class may be enough; do not add GSAP just because it is available.

## Exercises

1. What should `destroyCustomTicker` do?
2. Why should two libraries not both control the same element's transform?
3. Which official example should you consult before using ScrollTrigger with this library?

### Answers

1. Remove the Locomotive render callback from the GSAP ticker so the disposed instance stops receiving frames.
2. Their values can overwrite or compound unexpectedly, causing jitter or incorrect positioning.
3. The current Locomotive Scroll examples for GSAP / ScrollTrigger integration, matched to your installed version.

## Challenge: integrate one timeline

Create a short GSAP timeline for a decorative accent and keep the heading content visible. Use either an in-view state or a documented progress signal as the trigger. Do not let two systems write the same transform.

### Example answer

Use one `data-scroll` target to toggle a custom class, then let a CSS transition or a GSAP callback animate only the accent. If using GSAP ScrollTrigger, start from the official integration example and ensure its update loop and Locomotive ticker are connected exactly once. Destroy both systems and their listeners when leaving the page.

## Key takeaways

- Assign one owner to scroll state and one owner to each animated property.
- Pair custom ticker setup with teardown.
- Follow official integration examples for ScrollTrigger synchronization.

## References

- [Official v5 custom ticker options](https://scroll.locomotive.ca/docs/documentation/options#initcustomticker)
- [Official GSAP and ScrollTrigger examples](https://scroll.locomotive.ca/docs/examples)
- [GSAP documentation](https://gsap.com/docs/v3/)
