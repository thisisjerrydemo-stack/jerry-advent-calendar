# Jerry's La La Land

This static site supports guest progress stored in the browser and optional Google or Microsoft sign-in for syncing progress across devices.

## Configure Firebase

1. Create a Firebase project and register a **Web app** in Project settings.
2. Copy its `apiKey`, `authDomain`, `projectId`, and `appId` into `firebase-config.js`. These web app settings are public client configuration; never put a service-account key or database password in this file.
3. In **Authentication → Sign-in method**, enable Google.
4. To enable Microsoft/Hotmail, register an app in Microsoft Entra ID that supports personal Microsoft accounts, create a client secret, then enable **Microsoft** in Firebase Authentication and enter the Entra client ID and secret. Use the redirect URL shown by Firebase when configuring the Entra app.
5. In **Authentication → Settings → Authorized domains**, add `thisisjerrydemo-stack.github.io`.
6. Create a Cloud Firestore database and publish the rules in `firestore.rules`.
7. Deploy the site to GitHub Pages.

Signed-in progress is stored at `userProgress/{Firebase Auth UID}`. The Firestore rules restrict each account to its own record. Existing guest progress on the device is copied into the account the first time that account signs in there. Guest progress remains local and does not sync.

When account sync is enabled, progress is uploaded to Firebase. Update the site's privacy notice if the storage behavior or provider configuration changes.
