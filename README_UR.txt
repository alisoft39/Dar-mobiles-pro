DAR MOBILES PRO — FIRST CLOUD BUILD

Files:
- index.html: web/PWA-ready single page app. Host it on HTTPS (Firebase Hosting, GitHub Pages with a custom HTTPS domain, or another static host).
- firestore.rules: security rules for owner/staff access.

FIREBASE SETUP (one time):
1. Firebase Console > Authentication > Sign-in method > Email/Password ON.
2. Firestore Database > Rules: replace existing rules with firestore.rules and click Publish. Do not use open test rules.
3. Firebase Console > Project settings > General > Your apps: ensure the Web app config matches the config in index.html.
4. Authentication > Settings > Authorized domains: add the HTTPS domain where you host this app.
5. Upload index.html to your HTTPS hosting.

FIRST OWNER:
1. Open hosted website, enter name/email/password and click Create Owner Account.
2. Sign in is remembered on that browser. Owner Shop ID is the owner's Firebase UID.
3. Owner Join Code is generated at registration and shown in the settings page for the owner. Keep both private; share only with trusted staff.

STAFF:
1. Staff opens same HTTPS site, enters name/email/password plus Owner Shop ID and Join Code, then Register as Staff.
2. Staff signs in with their own email/password.

IMPORTANT:
- Cloud sync currently stores the full inventory state in one Firestore document. Keep an eye on Firestore's 1 MiB document limit; a larger shop should migrate to separate collection documents.
- First owner registration uploads the existing demo/sample inventory if this is a fresh browser. Delete demo entries before live business use.
- This is a development build. Test with sample data and a second device/account before using real shop accounts.
- Camera barcode scanning in a normal browser requires HTTPS and browser support. Android APK uses the existing native Google ML Kit scanner bridge.
