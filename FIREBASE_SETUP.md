# Firebase setup for Nexora Profile Management

The website is hosted as a static GitHub Pages site. The profile page includes Firebase Authentication (email/password) and Cloud Firestore code, but it will not connect until you create your Firebase project and add its Web App config.

## 1. Create a Firebase project
1. Open https://console.firebase.google.com/ and create a project.
2. In Project settings, add a Web App.
3. Copy the Firebase Web App configuration.
4. In this repository, open `profile.html` and replace the four `YOUR_...` placeholders in `firebaseConfig` with the values from Firebase Console.

The Firebase web config is intended for browser apps. Never paste an Admin SDK private key or service-account JSON into GitHub.

## 2. Enable sign-in
In Firebase Console → Authentication → Sign-in method, enable **Email/Password**.

## 3. Create Firestore
In Firebase Console → Firestore Database, create a database. Then open the Rules tab and publish:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /profiles/{userId} {
      allow read, create, update, delete: if request.auth != null
        && request.auth.uid == userId;
    }
  }
}
```

These rules ensure each signed-in user can access only their own profile document.

## 4. Publish and test
After committing the config, open the site's `profile.html` page, create a test account, save a name and phone number, then sign out and sign back in to confirm the data reloads.

GitHub Pages may take a few minutes to publish commits. Do not collect real users' information until Authentication and Firestore Rules are configured and tested.
