MASHIA SOCIAL — SHARED FEED VERSION

Firebase Authentication is used for accounts. Firebase Cloud Firestore stores shared posts, likes and comments. Firebase Storage stores post photos/videos.

Complete SETUP-FIREBASE-SHARED-FEED.txt before testing. Publish firestore.rules and storage.rules in the Firebase console. Email/Password sign-in must be enabled and the GitHub Pages domain authorized.

Shared: posts, photo/video media, likes and comments.
Not yet shared: stories, direct messages, follows/follower counts and profile edits.

Never publish Firebase service-account keys or private server credentials. The hidden admin panel is only a UI and is not secure server-side admin authorization. Review the starter rules and add moderation, App Check and rate limiting before public launch.
