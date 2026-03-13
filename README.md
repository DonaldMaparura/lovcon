# 🐓 LovCon — Roadrunner Farm Manager

## Step 1 — Firebase Setup (5 min)
1. Go to https://console.firebase.google.com → Create Project
2. **Authentication** → Get Started → Enable **Email/Password**
3. **Firestore Database** → Create database → Start in test mode
4. **Project Settings** → Add Web App → Copy the `firebaseConfig` object

## Step 2 — Add Your Config
Open `index.html`, find `YOUR_API_KEY` and replace the entire config block:
```js
const firebaseConfig = {
  apiKey: "PASTE_HERE",
  authDomain: "PASTE_HERE",
  projectId: "PASTE_HERE",
  storageBucket: "PASTE_HERE",
  messagingSenderId: "PASTE_HERE",
  appId: "PASTE_HERE"
};
```

## Step 3 — Push to GitHub
```bash
git init
git add .
git commit -m "LovCon farm app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/lovcon.git
git push -u origin main
```

## Step 4 — Deploy on Netlify
1. Go to https://app.netlify.com
2. **Add new site** → **Import an existing project** → Connect GitHub
3. Select your repo → click **Deploy site**
4. Done! Live at `https://your-site.netlify.app` ✅

## Firestore Security Rules
In Firebase Console → Firestore → Rules tab, paste:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /farms/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```
