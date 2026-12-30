MASHIA SOCIAL — UPGRADE PACKAGE

Included
- Existing Firebase email/password sign-in and password reset
- Shared Firestore feed and text-only, photo, video, or mixed posts
- Cloudinary uploads (kept; no Firebase Storage migration)
- Startup logo animation
- Profile name, bio, avatar upload, and post history
- Follow/unfollow, friend requests, and notifications
- People search by exact email address
- Comment panel and likes
- Settings screen with local mute/block controls

IMPORTANT SETUP
1. Make a backup of your current deployed files.
2. Replace the site's index.html with this package's index.html.
3. In Firebase Console → Firestore Database → Rules, publish firestore.rules.
4. Cloudinary is already configured in index.html:
   cloud name: x70fpy9e
   unsigned preset: Mashia_social
5. Keep your existing manifest.json, service worker, and icon files. They are not
   replaced by this package.
6. Test with two separate accounts: sign up, publish text and media posts, like,
   comment, edit profile, follow, send/accept a friend request, and check notifications.

LIMITATIONS / TEST NOTES
- The app is a client-side Firebase web app. Firestore rules are essential.
- Mute/block controls are currently stored in this browser/device's local storage;
  they are not yet synchronized across devices and are not a server-side access ban.
- Follow/friend workflows are a first implementation, not a complete production
  social graph. Friend acceptance is recorded on the request; mutual friendship
  lists and follower counts should be expanded before a public launch.
- Notifications are in-app records; push notifications are not configured.
- Live streaming remains excluded (as previously requested) to avoid paid services.
- Firestore may request composite indexes for queries. Follow the Firebase Console
  index link if one appears.
- Do not put Firebase Admin credentials or Cloudinary API secrets in this file.
