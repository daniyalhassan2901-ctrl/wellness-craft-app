# Overview

Make Daniyal Fitness feel more polished and app-like without changing its existing pages, features, Firebase behavior, or data. Replace the translucent, blurred glass appearance with solid theme-aware surfaces, reduce expensive decorative effects, add restrained press feedback, and enable guarded offline app-shell support for previously loaded pages and static assets.

# Build order

1. Update shared design tokens and surface utilities so existing cards, controls, and navigation render as clean solid surfaces in light and dark themes. Keep the existing component structure, colors, routes, and content; reduce backdrop blur, heavy shadows, and broad decorative mesh effects.
2. Add lightweight tap/press feedback for interactive controls, with reduced-motion support and no feature or navigation changes.
3. Add generated PWA offline support using the project's Vite/TanStack setup. Keep the existing manifest and icons. Cache the app shell and static assets, and use network-first handling for previously visited pages. Firebase-backed data still requires an internet connection; do not add local data queues or change persistence.
4. Verify the production output, run the project checks, and inspect the app at desktop and mobile sizes in light and dark themes. Exercise the press feedback and confirm the offline app shell can reopen after an online visit; confirm Firebase data remains clearly network-dependent.

# Files likely involved

- `src/styles.css` — replace glass blur/transparency and heavy decorative styling with semantic solid surfaces, restrained shadows, and accessible interaction feedback.
- `src/components/glass-card.tsx`, `src/components/bottom-nav.tsx`, and `src/routes/__root.tsx` — align shared surfaces and page background with the updated tokens without changing layout.
- `vite.config.ts`, `package.json`, and the package lock — add and configure generated offline support.
- A small PWA registration wrapper under `src/lib/` — register only on eligible published hosts and keep development/editor previews free of service-worker registration.

# Technical details

- Preserve Firebase Authentication, Firestore structure, existing user data, and all current functionality; no database or auth changes are planned.
- Use `vite-plugin-pwa` with `generateSW`, `dist/client` output, no automatic registration, and a single registration wrapper. Use NetworkFirst for page navigations, CacheFirst only for same-origin hashed assets, exclude `/~oauth`, and do not use an HTML fallback. Do not register in dev, iframe, or Lovable preview contexts; support the `?sw=off` opt-out and remove only this app's matching stale `/sw.js` registration in refused contexts.
- Include the delegated preview hostname in the registration guard after checking the project's current URLs. Keep published custom domains eligible.
- Offline support is for app files and pages already loaded or visited; sign-in, Firebase reads/writes, and other network-backed features remain online-only. Do not queue or mirror user data locally.
- Keep the manifest-based install experience intact. Do not add install prompts or notifications, since those were not selected.
- Verify the generated worker is at `/sw.js`, its precache URLs do not incorrectly include `client/`, and check the production build and mobile/desktop appearance without changing user data.