# Subcont Sticker Maker

- The app is a single page, `public/index.html`, deployed to Firebase Hosting
  (site `pwi2dev-subcont-sticker`) by GitHub Actions on every push to `main`.
- After adding or changing Tailwind classes in any `public/**/*.html`, run
  `npm run build:css` and commit `public/tailwind.css`.
- Shared data used by all of the owner's apps (COLORO colours, staff, borrow log)
  lives in Firestore. Read `DATA.md` before touching it or building an app
  that uses it.
- `firestore.rules` is NOT deployed by CI: it must be published by hand in the
  Firebase console (or with `firebase deploy --only firestore:rules`).
