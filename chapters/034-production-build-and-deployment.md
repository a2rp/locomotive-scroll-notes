# Chapter 034 — Production Build and Deployment

## Learning goals

You will prepare a scroll-enhanced page for production, check the built assets, and test the deployed version with the same care as the local version.

## Keep the installation reproducible

Commit `package.json` and the package manager lockfile. Use the same package manager in development and CI. Avoid unbounded upgrades during the release process; review Locomotive Scroll and Lenis changes deliberately.

For an npm project, a typical workflow is:

```bash
npm ci
npm run build
```

`npm ci` installs from the lockfile in a clean environment. The build command depends on your framework or bundler. Read the project's `package.json` scripts rather than assuming every project uses the same command.

## Check the production output

- Confirm the library JavaScript and CSS are included in the build.
- Check that code splitting does not delay initialization unexpectedly.
- Confirm asset URLs work from the deployment path or subdirectory.
- Test a hard refresh on nested routes.
- Check console and network errors on the deployed origin.
- Verify anchors, sticky layout, image loading, and footer access.

## Performance and accessibility before launch

Profile a realistic scroll on a lower-powered device. Keep large images compressed and correctly sized. Ensure reduced motion is respected, keyboard focus remains visible, and content stays readable if initialization fails. Avoid enabling touch parallax globally without device testing.

## Deployment checklist

1. Use the exact package and lockfile that passed local testing.
2. Run the production build and fix warnings that indicate broken assets or code.
3. Test the deployed URL, not only a development server.
4. Check desktop, phone, keyboard, and reduced-motion behavior.
5. Keep a rollback path if scroll interactions block navigation.

## Exercises

1. Which file makes an npm installation reproducible?
2. Why should you test the deployed site after a successful local build?
3. Should you automatically lazy-load the visible hero image?

### Answers

1. The lockfile (for example, `package-lock.json`) records resolved package versions.
2. Deployment paths, caching, asset URLs, server rendering, and route behavior can differ from local development.
3. No. Loading the main visible image lazily can delay it; choose based on the page's loading strategy.

## Challenge: release checklist for your project

Write a five-line checklist and run it against your deployed page. Include one input method besides a mouse and one motion preference.

### Example answer

```text
Production build succeeds from the lockfile.
Nested page loads its JavaScript and CSS without 404s.
Keyboard can reach every nav link and focus stays visible.
Reduced motion turns off smooth movement and parallax.
Phone layout stays readable and the footer remains reachable.
```

## Key takeaways

- Build with the committed lockfile and verify release scripts.
- Test the real deployed URL and all essential navigation.
- Include performance, keyboard, touch, and reduced-motion checks.

## References

- [npm ci documentation](https://docs.npmjs.com/cli/v11/commands/npm-ci)
- [Locomotive Scroll v5 documentation](https://scroll.locomotive.ca/docs/)
