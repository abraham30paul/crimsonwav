# CrimsonWAV: GitHub + Firebase + Vercel

This static, separate-file version uses Firebase Authentication and Cloud Firestore. Sign-up creates an account; each user's records and settings are stored under that user's Firebase UID. The seven sections are Overview, Artists, Music Catalogue, Releases, Distribution, Royalties, and Analytics & Reports.

## A. Create and configure Firebase

1. Open [Firebase Console](https://console.firebase.google.com/) and create a project.
2. In Project Overview, click **Add app** → **Web**. Register the app and copy the Firebase config object.
3. Open **Build → Authentication → Get started → Sign-in method**. Enable **Email/Password**.
4. Open **Build → Firestore Database → Create database**. Choose a region and start in production mode.
5. In Firestore **Rules**, paste the rules from `firestore.rules` and click **Publish**.
6. In Authentication **Settings → Authorized domains**, add your Vercel production domain after deployment.

## B. Add your Firebase web config

Open `app.js` on GitHub and find `const firebaseConfig` near the top. Replace the six `PASTE_...` values with the matching values copied from Firebase → Project settings → Your apps → SDK setup and configuration → Config. Keep the quote marks and commas.

```js
const firebaseConfig = {
  apiKey: 'YOUR_API_KEY',
  authDomain: 'YOUR_PROJECT_ID.firebaseapp.com',
  projectId: 'YOUR_PROJECT_ID',
  storageBucket: 'YOUR_PROJECT_ID.firebasestorage.app',
  messagingSenderId: 'YOUR_MESSAGING_SENDER_ID',
  appId: 'YOUR_APP_ID'
};
```

Use the exact values Firebase gives you. The web config is visible in browser code; access is controlled by Authentication and Firestore Rules. Never put a Firebase service-account private key in these files.

## C. Save the files in GitHub

Create a clean GitHub repository named `crimsonwav`. Upload these files at the repository root—not inside `src`:

```text
crimsonwav/
  index.html
  styles.css
  app.js
  firestore.rules
  README.md
```

If reusing the earlier Vite repository, delete its old `package.json`, `src` folder, and Vite config files. This version has no npm build step.

On GitHub, use **Add file → Upload files**, drag in all five files, then click **Commit changes**.

## D. Deploy on Vercel

1. In Vercel choose **Add New → Project** and import the GitHub repository.
2. Set **Framework Preset** to **Other**.
3. Leave **Build Command** blank.
4. Set **Output Directory** to `.`.
5. Click **Deploy**.
6. Copy the production domain Vercel gives you. In Firebase Authentication → Settings → Authorized domains, add the domain without `https://`.
7. Commit the final `app.js` with your Firebase config to GitHub if you had not added it yet. Vercel redeploys each new commit automatically.

## E. First use

Open the Vercel site, choose **Create an account**, and sign up with email and a password of at least six characters. A private Firestore workspace is created for that account. The initial sample records are added automatically. Sign in again from any browser to access that account's cloud data.

## Firestore data paths

```text
users/{your-auth-uid}/records/{record-id}
users/{your-auth-uid}/settings/profile
```

The rules allow a signed-in account to access only paths containing its own UID. This starter uses one private workspace per login; shared multi-role label access still needs a membership/role model.
