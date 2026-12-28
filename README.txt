MASHIA SOCIAL — AUTH VERSION

This version adds Firebase Authentication:
- Create an account with display name, email and password
- Log in
- Send password reset email
- Log out

IMPORTANT SETUP:
1. In Firebase Console, open project mashia-social-v1.
2. Authentication > Get started.
3. Sign-in method > enable Email/Password > Save.
4. Authentication > Settings > Authorized domains: make sure your GitHub Pages domain is listed (for example, yourname.github.io).
5. Upload/replace the website files in your GitHub Pages repository.

NOTES:
- The Firebase web config is public client configuration; never publish service-account JSON or private server keys.
- This version uses Firebase Authentication only. Posts, stories, likes, comments and demo chats are still saved in this browser/device only; they are not shared between users.
- Firebase Authentication does not make the feed a shared social network. Cloud Firestore and Storage plus secure security rules are needed for shared posts, profiles and media.
- Use a strong password and do not share it with anyone.
