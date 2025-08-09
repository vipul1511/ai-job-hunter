# Deployment guide (high level)

## Prereqs
- Node.js (14+)
- Firebase CLI (`npm i -g firebase-tools`)
- Flutter (for mobile)
- A Google Cloud project and Firebase project

## Steps (high level)
1. Create GitHub repo and push this monorepo.
2. Configure Firebase project: `firebase use --add`
3. In `web/` set NEXT_PUBLIC_FIREBASE_* env vars in `.env.local`.
4. In `functions/` set env vars via `firebase functions:config:set openai.key="..." gmail.client_id="..."` or use `.env` locally (do not commit).
5. Deploy functions: `firebase deploy --only functions`
6. Deploy web hosting: `firebase deploy --only hosting`
7. Mobile: open `mobile/` in Flutter, add google-services files for Android/iOS, run on device/simulator.

Security: Do OAuth client verification for Gmail scopes before going public. Review Terms of Service where automation/scraping is used.
