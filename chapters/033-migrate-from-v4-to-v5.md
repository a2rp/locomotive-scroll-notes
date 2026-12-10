# Chapter 033 — Migrate from v4 to v5

## Learning goals

You will audit a v4 project, understand important v5 changes, plan a migration safely, and test the result instead of attempting a blind version bump.

## Why this migration needs a plan

v5 is a rewrite built on Lenis. It changes scroll behavior and removes or replaces some v4 APIs. First identify the exact v4 version and list every constructor option, markup attribute, custom scrollbar style, callback, and framework integration in the project.

Do the migration on a branch. Keep the original lockfile and a working build so you can compare behavior.

## Important differences

| v4 pattern | v5 direction |
| --- | --- |
| `data-scroll-container` and `data-scroll-section` | No longer required in v5 |
| `data-scroll-sticky` | Use native CSS `position: sticky` |
| Custom scrollbar | Use the native scrollbar |
| ModularJS integration | Use documented native custom events |
| `data-scroll-direction` | Use the v5/Lenis scroll callback when direction data is needed |
| `data-scroll-target` | Revisit the interaction and use the current documented attributes/methods |
| `data-scroll-delay` | Absent in early v5; reintroduced in current v5.1 with updated semantics |

This is not the entire migration guide. Check the current official release notes and migration documentation before changing a production project.

## Migration workflow

1. Create a migration branch and record the current version.
2. Search the codebase for `data-scroll-`, constructor options, and instance methods.
3. Update the package and lockfile in isolation.
4. Replace old setup and markup with v5 docs; remove obsolete attributes.
5. Recreate sticky behavior with CSS and replace custom scrollbar assumptions.
6. Update event integrations and framework lifecycle cleanup.
7. Test anchors, in-view timing, parallax, touch, reduced motion, and custom containers.
8. Compare screenshots and performance before merging.

## Check for subtle timing changes

In current v5.1, triggers on parallax elements follow their displayed position. In v5.0 they followed natural layout positions, and a deprecated compatibility option existed during transition. Read the release notes for the exact version; this can change when an element becomes in view even if its HTML looks unchanged.

## Exercises

1. Does a v5 project need `data-scroll-container`?
2. What should replace v4 sticky markup?
3. Is the `data-scroll-delay` story identical across every v5 release?

### Answers

1. No. It was removed in v5.
2. Use CSS `position: sticky` and verify its containing block and overflow behavior.
3. No. It was absent from early v5 and reintroduced in the current v5.1 line with updated behavior.

## Challenge: migration audit

Write a short checklist of all v4-specific features in a sample project. Mark each as remove, replace, or verify against current docs.

### Example answer

```text
data-scroll-container / data-scroll-section — remove for v5
data-scroll-sticky — replace with CSS sticky
custom scrollbar CSS — remove and verify native scrollbar design
data-scroll-call — migrate listener to documented custom event shape
data-scroll-delay — check installed v5 minor release and current semantics
React mount code — initialize in an effect and destroy during cleanup
```

## Key takeaways

- Treat v4-to-v5 as a migration, not a package-only update.
- Audit all attributes, options, methods, and integrations.
- Validate behavior against the exact current release.

## References

- [Official migration documentation](https://scroll.locomotive.ca/docs/documentation/migration-guide)
- [Official v5 release notes](https://github.com/locomotivemtl/locomotive-scroll/releases)
- [Official attributes reference](https://scroll.locomotive.ca/docs/documentation/attributes)
