# Shared data (for all apps)

The COLORO colour library, the staff list and the borrow/return log live in
**Firebase Firestore**, in the project `subcont-sticker-maker-d6cf4`. Any app
can use them by initializing Firebase with the config below. Firebase is now
the master copy. The Google Sheet "COLORO ALL SEASON" is only the source the
data was first imported from.

## Firebase config

```js
const FIREBASE_CONFIG = {
  projectId: 'subcont-sticker-maker-d6cf4',
  appId: '1:959449520061:web:1c8ed4ade1ac22ab4964d4',
  storageBucket: 'subcont-sticker-maker-d6cf4.firebasestorage.app',
  apiKey: 'AIzaSyDVcPXTN_gW5YZpMYdzbBHUg9wLIaGTyGM',
  authDomain: 'subcont-sticker-maker-d6cf4.firebaseapp.com',
  messagingSenderId: '959449520061'
};
```

This config is not a secret: it only identifies the project. Access is
controlled by `firestore.rules`.

## Collections

| Collection | Document ID | Fields | Who can read | Who can write |
|---|---|---|---|---|
| `coloro_colors` | `<code>-<season>`, e.g. `127-42-32-S122` | `code` (e.g. `127-42-32`, some end in ` EVG`), `drawerLocation` (e.g. `AURA`), `season` (e.g. `S122`), `nfcUid`, `lastUpdated`, `updatedAt` (timestamp) | Anyone | Admins |
| `staff` | lower-case name, e.g. `aristo` | `name`, `department`, `nfcUid`, `updatedAt` | Admins | Admins |
| `borrow_log` | `<yyyymmddThhmmss>-<action>-<code>-<person>` | `timestamp` (timestamp or null), `timestampText` (as typed in the sheet), `action` (`BORROW` or `RETURN`), `code`, `person`, `drawerLocation`, `createdAt` | Admins | Admins, add-only (entries can't be edited or deleted) |
| `shared_config` | `teams`, `processes`, `suppliers` | `list` (names, 1–200), `updatedAt` | Anyone | Anyone (whole list replaced on each change) |
| `shared_config` | `model_profiles` | `profiles` (1–100 models: name, article prefixes, sizes, columns, and `examples` = saved blocks with component, process and supplier only), `updatedAt` | Anyone | Anyone (whole list replaced on each change) |
| `shared_config` | `team_colors` | `colors` (map TEAM NAME → `#rrggbb`, up to 200), `updatedAt` | Anyone | Anyone (whole map replaced on each change) |
| `admins` | the admin's Firebase Auth UID | none | the user themself | nobody from an app (add by hand in the Firebase console) |

**Never put techpack details in `shared_config`** (article codes, materials,
colours, quantities, pictures): anyone with the link can read it. The sheet
itself stays in the user's browser.

The same colour can appear in more than one season, so there is one
`coloro_colors` document per colour per season.

## Apps using this data

- **Subcont Sticker Maker** (`public/index.html`): suggestions and auto-correct
  in the PROCESS COLOR cell, and inside brackets in the MATERIAL cell, written
  as `NAME/CODE` (e.g. `AURA/127-42-32`, or `MATERIAL NAME (AURA/127-42-32)`).
  It caches the colours in the browser (re-read at most every 6 hours) and
  bakes them into the Offline Bundle. Until `coloro_colors` has data, it reads
  the Google Sheet instead.

## Reading the colour library in a new web app

```html
<script src="https://www.gstatic.com/firebasejs/11.6.0/firebase-app-compat.js"
  integrity="sha384-4DnN3LMk363cZnO0ZZ+46dvN6+1On5ODUbq/68J4ZeSDAghncVXodw2jecSmTyAe"
  crossorigin="anonymous"></script>
<script src="https://www.gstatic.com/firebasejs/11.6.0/firebase-firestore-compat.js"
  integrity="sha384-OWv+RYFfLxKnRm2S6RYMcxn1Un3vxC0dbSWy7XC9DKsJGGHMWBCbDV27k62l/2XK"
  crossorigin="anonymous"></script>
<script>
  firebase.initializeApp(FIREBASE_CONFIG); // config above
  const db = firebase.firestore();

  // All colours, live: runs again whenever the library changes
  db.collection('coloro_colors').orderBy('drawerLocation').onSnapshot((snap) => {
    const colours = snap.docs.map((d) => d.data()); // [{ code, drawerLocation, season, ... }]
    console.log(colours.length, 'colours');
  });

  // One season
  db.collection('coloro_colors').where('season', '==', 'S122').get();
</script>
```

If the app's hosting sends a Content-Security-Policy, allow
`https://www.gstatic.com` in `script-src` and `https://*.googleapis.com` in
`connect-src`.

Reading `staff` or `borrow_log`, or writing anything, needs the user signed
in with Firebase Auth (Google) as an admin. See `public/admin/import.html`
for a working example of Google sign-in and the admin check. If an app should
let ordinary staff record borrows, `firestore.rules` must be changed first.

## Admin setup (one time)

1. **Deploy the rules:** in the Firebase console, open *Firestore Database → Rules*,
   paste the contents of `firestore.rules`, and click *Publish*. (Or run
   `firebase deploy --only firestore:rules`.)
2. **Turn on Google sign-in:** *Authentication → Sign-in method → Google → Enable*.
3. **Authorize the site:** *Authentication → Settings → Authorized domains → Add domain*:
   `pwi2dev-subcont-sticker.web.app`.
4. **Make yourself admin:** open
   `https://pwi2dev-subcont-sticker.web.app/admin/import.html`, sign in, and copy
   the user ID it shows. In *Firestore Database*, start a collection `admins` and
   add a document with that ID (no fields). Reload the page.
5. **Import:** click *Load from Google Sheet*, check the preview, then *Import into
   Firebase*. Running it again is safe: colours and staff are updated, and
   borrow-log entries already in Firebase are skipped. Nothing is ever deleted.

## Testing the rules

The rules were tested with the Firestore emulator (anonymous, signed-in and admin
access for every collection, plus the existing `shared_config` documents). To
test changes locally, run the Firebase emulators and open
`http://localhost:<port>/admin/import.html?emulator=1`.
