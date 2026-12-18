# Connect the Secret Santa wheel to Firebase

The wheel uses Firebase Realtime Database so every phone sees the same remaining names. The app stores the shared draw at `draws/secret-santa-wheel`. Anyone who can open the public wheel can see and change that draw, including resetting it; these rules grant access only to that single path.

## One-time Firebase setup

1. In the [Firebase Console](https://console.firebase.google.com/), create a project.
2. In Project settings, add a Web app. No Analytics setup is needed. Copy its web config values.
3. In the project, open **Build → Realtime Database** and create a database. Choose a location. Start in locked mode.
4. Open the database **Rules** tab and replace the rules with the contents of [database.rules.json](./database.rules.json), then publish.
5. In [index.html](./index.html), replace the five `YOUR_...` values in `firebaseConfig` with values from the Web app config and your Realtime Database URL:
   - `apiKey`
   - `authDomain` (usually `<project-id>.firebaseapp.com`)
   - `databaseURL` (shown in the Realtime Database console)
   - `projectId`
   - `appId`
6. Commit the updated `index.html`. GitHub Pages will publish it from the `main` branch.
7. Reload the wheel on every phone. Once the status says the shared wheel is connected, a pick or reset will update all connected phones.

The Firebase web config and API key are intended to be included in browser code. Never put a Firebase service-account key or private credential in this file.

## Limits and access

The database rules are public for this one wheel so friends do not need accounts. Anyone with the page can spin or reset it. Firebase's no-cost Realtime Database plan currently includes 1 GB stored and 10 GB/month downloaded; Firebase may stop serving the database if a no-cost quota is exceeded. See [Firebase usage and billing](https://firebase.google.com/docs/database/usage/billing).
