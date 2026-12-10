# Locomotive Scroll Notes

A beginner-friendly, hands-on learning path for Locomotive Scroll: setting it up, detecting elements as they enter the viewport, creating measured parallax effects, and integrating scroll interactions into real websites.

> **Version note:** Locomotive Scroll has more than one major API generation. The current v5 line is built on Lenis and has different setup and markup from the legacy v4 API. These notes identify the version used in each example. Do not combine v4 options and markup with v5 examples. Check the official documentation and release notes when matching the examples to a project.

## Who these notes are for

These notes are for learners who know basic HTML and CSS and are beginning to add scroll-driven interactions to websites. Basic JavaScript is useful for initialization and event examples, but the early chapters introduce the ideas gradually. React, Next.js, and Vue are covered later as optional integration paths.

## What you will learn

- Understand native browser scrolling, viewport entry detection, and the role of a scroll library.
- Install and initialize the correct Locomotive Scroll version in a small project.
- Use documented data attributes for in-view effects, parallax, progress, and scroll interactions.
- Keep scrolling usable with keyboard input, touch devices, and reduced-motion preferences.
- Update and clean up a scroll instance when page content or component lifecycles change.
- Debug common layout, framework, and version mismatch problems.
- Build a polished, responsive scroll-story page as a capstone.

## Before you begin

You will need a modern browser, a code editor, and a basic way to run a local web project. Familiarity with HTML elements, CSS selectors, and JavaScript variables/functions will help. You can study the first chapters without a framework or build tool.

Start with the version-selection chapter before copying code. Locomotive Scroll v4 and v5 have different APIs. The current official project describes v5 as built on Lenis; older tutorials may use v4-specific containers, options, and update methods.

## Chapter roadmap

| Chapter | Topic |
| --- | --- |
| [001 — Learning roadmap and prerequisites](chapters/001-learning-roadmap-and-prerequisites.md) | Goals, setup, and a sensible study order |
| [002 — How browser scrolling works](chapters/002-how-browser-scrolling-works.md) | Document flow, viewport, scroll position, and native behavior |
| [003 — What is Locomotive Scroll](chapters/003-what-is-locomotive-scroll.md) | Viewport detection, smooth scrolling, parallax, and trade-offs |
| [004 — Choose a version: v4 and v5](chapters/004-choose-a-version-v4-and-v5.md) | API generations and how to avoid mixing examples |
| [005 — Project setup](chapters/005-project-setup-html-css-javascript.md) | A small HTML, CSS, and JavaScript practice project |
| [006 — Installation, imports, and styles](chapters/006-installation-imports-and-styles.md) | Package installation and loading required CSS |
| [007 — Create your first scroll instance](chapters/007-create-your-first-scroll-instance.md) | Initialize the library with the selected version |
| [008 — Data attributes and markup](chapters/008-data-attributes-and-markup.md) | Declarative scroll behavior in HTML |
| [009 — Element detection and in-view](chapters/009-element-detection-and-in-view.md) | Detect when elements enter or leave the viewport |
| [010 — Toggle classes and reveal animations](chapters/010-toggle-classes-and-reveal-animations.md) | Trigger simple CSS transitions accessibly |
| [011 — Parallax and scroll speed](chapters/011-parallax-and-scroll-speed.md) | Create restrained depth effects |
| [012 — Trigger offsets and positions](chapters/012-trigger-offsets-and-positions.md) | Control when an effect begins and ends |
| [013 — Progress, direction, and velocity](chapters/013-scroll-progress-direction-and-velocity.md) | Understand scroll state for interaction design |
| [014 — Events, callbacks, and state](chapters/014-events-callbacks-and-state.md) | Respond to documented scroll events |
| [015 — Native and smooth scrolling](chapters/015-native-scrolling-and-smooth-scrolling.md) | Choose behavior that fits the site and users |
| [016 — Accessibility, keyboard, and reduced motion](chapters/016-accessibility-keyboard-and-reduced-motion.md) | Preserve comfortable, predictable navigation |
| [017 — Responsive, touch, and mobile](chapters/017-responsive-design-touch-and-mobile.md) | Adapt effects to different input modes and screen sizes |
| [018 — Links, anchors, and scroll-to](chapters/018-links-anchors-and-scroll-to.md) | Keep navigation and deep links working |
| [019 — Resize, refresh, and dynamic content](chapters/019-resize-refresh-and-dynamic-content.md) | Handle layout changes using the chosen version's API |
| [020 — Lifecycle, cleanup, and destroy](chapters/020-lifecycle-cleanup-and-destroy.md) | Prevent duplicate instances and stale listeners |
| [021 — CSS progress and custom properties](chapters/021-css-progress-and-custom-properties.md) | Connect scroll state to CSS when supported |
| [022 — Sticky, fixed, and overflow layout](chapters/022-layout-sticky-fixed-and-overflow.md) | Diagnose common CSS interactions with scrolling |
| [023 — Performance and motion design](chapters/023-performance-and-motion-design.md) | Limit work, avoid excessive effects, and measure results |
| [024 — Images, media, and lazy loading](chapters/024-images-media-and-lazy-loading.md) | Keep visual pages responsive and efficient |
| [025 — React integration](chapters/025-react-integration.md) | Initialize and clean up from component lifecycles |
| [026 — Next.js and server-side rendering](chapters/026-nextjs-and-server-side-rendering.md) | Load browser-only code safely |
| [027 — Vue integration](chapters/027-vue-integration.md) | Manage a scroll instance in Vue components |
| [028 — GSAP and other animation libraries](chapters/028-gsap-and-other-animation-libraries.md) | Coordinate animation tools without competing scroll systems |
| [029 — Debugging and common errors](chapters/029-debugging-and-common-errors.md) | Trace setup, CSS, runtime, and version issues |
| [030 — Testing with browser DevTools](chapters/030-testing-with-browser-devtools.md) | Inspect layout, performance, and accessibility behavior |
| [031 — Build a scroll-story landing page](chapters/031-build-a-scroll-story-landing-page.md) | Guided project for the core techniques |
| [032 — Build a portfolio case-study page](chapters/032-build-a-portfolio-case-study-page.md) | Apply scroll effects to a realistic content page |
| [033 — Migrate from v4 to v5](chapters/033-migrate-from-v4-to-v5.md) | Plan and verify a major-version migration |
| [034 — Production build and deployment](chapters/034-production-build-and-deployment.md) | Check assets, responsive behavior, and final quality |
| [035 — Exercises, challenges, and solutions](chapters/035-exercises-challenges-and-solutions.md) | Review tasks with answer keys |
| [036 — Glossary and quick reference](chapters/036-glossary-and-quick-reference.md) | Recall important terms and concepts |
| [037 — Final capstone project](chapters/037-final-capstone-project.md) | Combine the course skills in one polished page |

## How to study

1. Read Chapters 001–008 in order and build the smallest working example first.
2. Change one attribute or option at a time; observe what changes in the browser.
3. Complete each exercise before checking its answer, then try the challenge with different content.
4. Test with a keyboard, touch input, a narrow viewport, and reduced-motion preferences.
5. For framework chapters, keep the same version pinned and compare every API call with that version's official docs.

## Course completion

All **37 chapters** are complete. Each chapter uses beginner-friendly explanations and practical examples, then provides exercises, challenges, and answers. Version-specific examples identify the intended API generation. The course emphasizes current v5 while explaining legacy v4 differences and migration concerns.

The code samples are learning examples. Check the documentation for the exact installed Locomotive Scroll release before copying a version-sensitive API into a production project.

## Important practice

Scroll effects should support the content, not make it harder to read. Keep meaningful content in normal document flow, avoid trapping or hijacking scrolling, provide a reduced-motion option, and test keyboard and touch navigation. Use the least animation needed to communicate hierarchy or guide attention.

## Official references

- [Locomotive Scroll documentation](https://scroll.locomotive.ca/docs/)
- [Locomotive Scroll source repository](https://github.com/locomotivemtl/locomotive-scroll)
- [Official README](https://github.com/locomotivemtl/locomotive-scroll/blob/main/README.md)
- [Official releases and migration notes](https://github.com/locomotivemtl/locomotive-scroll/releases)

The exact API and supported options depend on the installed major version. Treat the documentation matching your installed version as the source of truth.
