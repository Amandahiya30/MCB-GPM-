ERV Odo / Attendance - Android APK Source

Is ZIP me Android app project hai. APK banane ke liye PC/Android Studio ki zarurat nahi; GitHub Actions se mobile browser par build kiya ja sakta hai.

1) ZIP extract karke iske andar ki files/folders GitHub ke PRIVATE repository me upload karein (repository root par settings.gradle aur app folder hone chahiye).
2) GitHub repository > Actions > Build ERV Odo Attendance APK > Run workflow.
3) Build complete hone par workflow page ke Artifacts section se ERV-Odo-Attendance-APK.zip download karein.
4) ZIP extract karein aur app-debug.apk install karein. Android agar permission mange to allow karein.
5) App open karke gear/settings me Firebase email/password se Login & Sync karein. Apne phone ko pehla device rakhein; successful cloud sync ke baad hi doosre device par login karein.

Firebase Firestore Rules: FIREBASE_RULES.txt me hain. Firebase Console > Firestore > Rules me paste karke Publish karein. Is rule me har account sirf apne UID ke document ko access kar sakta hai.

Suraksha: GitHub repository PRIVATE rakhein. Firebase password kisi ko na bhejein. Pehle test entries se sync check karein; official records se pehle backup rakhein.

Note: APK build workflow ko chalane ke liye GitHub par source upload karna hoga. GitHub Pages/paid hosting ki zarurat nahi. Yeh APK web app ko Android WebView me chalata hai; internet Firebase sync ke liye chahiye, local records offline save ho sakte hain.
