# Mobix POS

Single-page point of sale for a mobile phone shop, with Firebase sign-in and Firestore sync.

## Files
- `public/index.html`: the app
- `firestore.rules`: each account can reach only its own shop
- `firebase.json`, `.firebaserc`: Firebase Hosting and project settings

## Firebase setup (once)
1. Authentication > Sign-in method: enable **Email/Password**.
2. Firestore Database: create the database.

## Deploy
    npm install -g firebase-tools
    firebase login
    firebase deploy

## Notes
- Use one till for selling at a time.
- Cashier, manager and admin levels are enforced by the app, not by Firestore rules.
- The Firebase web config in the app is not a secret. The rules protect the data.
