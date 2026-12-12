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


## 5. Walkie-Talkie setup
The Walkie-Talkie page uses WebRTC for live audio and Firestore only for connection signaling.

1. In the same Firebase project, open **Authentication → Sign-in method** and enable **Anonymous** sign-in.
2. In Firestore, publish these rules for the signaling collection (this is a basic demo rule; it allows signed-in anonymous users to access signaling rooms, so use temporary room codes and do not treat it as a private production system):

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /walkieRooms/{roomId} {
      allow read, write: if request.auth != null;
      match /{candidateCollection}/{candidateId} {
        allow read, write: if request.auth != null;
      }
    }
    match /profiles/{userId} {
      allow read, create, update, delete: if request.auth != null
        && request.auth.uid == userId;
    }
  }
}
```

3. Paste the same Firebase Web App config into the `firebaseConfig` object in both `profile.html` and `walkie-talkie.html`.
4. Open the site over HTTPS on two devices. Device 1 taps **Create room** and shares the room code. Device 2 enters that code and taps **Join room**. Both users grant microphone permission. Once connected, hold the Talk button to speak.
5. For best connectivity across mobile networks, a production deployment should add a TURN relay service; the included public STUN server may not connect through every carrier or restrictive network.

Never add Firebase Admin credentials or service-account private keys to website files.
