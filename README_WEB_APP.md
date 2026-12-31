# ERV Odo / Attendance

Mobile-friendly offline-first web app for GPM and MCB attendance and odometer records.

## Firebase cloud sync
1. In Firebase Authentication, enable Email/Password and create the account you will use.
2. In Firestore Database > Rules, replace the old broad authenticated-user rule with the rules in `FIREBASE_RULES.txt`, then Publish.
3. Host this app on a trusted HTTPS host. Keep the repository private because the starter includes employee names and mobile numbers.
4. Open the app, tap the gear icon, enter the Firebase Authentication email and password, and tap **Login & Sync**.
5. On the laptop, open the same hosted app and sign in using the same Firebase account. Both devices use the same cloud document.

Firebase web configuration is included in `index.html`. The API key is a client identifier, not a password; Firestore Rules and Authentication protect the data. Never share your Firebase account password.

## Important
- This is a Progressive Web App (PWA), not a native APK. It can be installed from a supported browser after HTTPS hosting. APK packaging is a separate step.
- First successful login on a device with no cloud document uploads that device's local starter data. Use the phone as the first device to initialize the shared data. Then log in on the laptop.
- Once cloud data exists, other devices download it. Avoid making simultaneous edits on multiple devices while the first sync is still starting.
- Local offline edits are saved on the device; they are uploaded when the device is online and the app next saves data. Do not clear browser data before confirming cloud sync.
- Test with non-critical entries before relying on the app for official records.
