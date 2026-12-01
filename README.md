# Two Halves of a Map
Two-player co-op map puzzle. Single page: `index.html`. Realtime multiplayer via Firebase Firestore.

## Setup (5 min)
1. https://console.firebase.google.com > Add project.
2. Build > Firestore Database > Create database.
3. Firestore > Rules: paste `firestore.rules`, Publish.
4. Project settings > Your apps > Web (</>) > copy the config.
5. Paste it into `FIREBASE_CONFIG` near the top of the script in `index.html`.
6. Open `index.html` (or deploy to GitHub Pages). Create a room on one device, Join on another.

Without a config it falls back to a browser-only demo DB (two tabs, same browser).
Firebase web config keys are safe to commit; security comes from the rules.
