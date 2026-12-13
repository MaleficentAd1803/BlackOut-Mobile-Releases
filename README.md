# BlackOut Mobile — Android Releases

Official Android APK releases for **BlackOut** (`https://blackout.plogi.xyz`), a real-time social party tracker.

> **Download latest APK:** [Releases](https://github.com/MaleficentAd1803/BlackOut-Mobile-Releases/releases/latest)

---

## Screenshots

| Sign In | Home & Live Party |
| :---: | :---: |
| <img src="screenshots/login.png" width="240" alt="BlackOut Sign In" /> | <img src="screenshots/home.png" width="240" alt="BlackOut Home" /> |

---

## Features

- **Live Party Floor:** Create private or public parties, invite friends, check in on arrival, and watch drinks, shots, beers, mixes, cigarettes, and party totals update in real time over Socket.IO.
- **Quick Log & 60s Shot Rounds:** Log shots (customizable drink menu), beers (`5dl` / `3dl` / `33cl`), longdrinks, cigarettes, and start or join 60-second shot rounds with haptic feedback.
- **Estimated BAC Tracker:** Live per-party BAC curve using Watson Total Body Water (with Widmark fallback) based on your private profile metrics. *Note: BAC values are rough mathematical estimates only and must never be used to decide if you are safe to drive.*
- **Memories (Photos & Videos):** Upload photos and videos during parties, react with emojis, and view them in a fullscreen gallery with video playback and native sharing.
- **Live Notification Controls:** Persistent Android notification while in an active party with **Open Party**, **+ Shot**, and **+ Beer** actions that open the drink/beer pickers directly.
- **Social & DMs:** Friend requests, user search, friend leaderboards, and real-time direct messages with typing indicators, read receipts, replies, and photo/video attachments.
- **XP, Levels & Collectibles:** 26 unlockable badges (Bronze, Silver, Gold), level progression, and global Hall of Fame leaderboards.
- **Admin Bartender NFC:** Tap-to-log, card writing, and signature verification for `application/blackout-card` NFC tags (visible to admin accounts).

---

## Requirements

- **OS:** Android 7.0 (API 24) or higher (tested on Android 15 / Samsung Galaxy S25)
- **Network:** Active internet connection to reach `https://blackout.plogi.xyz` and Firebase Authentication
- **Account:** BlackOut account (Email/Password or Google Sign-In)
- **Permissions requested by the app:**
  - `INTERNET` / `ACCESS_NETWORK_STATE` — API & Socket.IO real-time sync
  - `POST_NOTIFICATIONS` (Android 13+) — live party ongoing notification, shot rounds, DMs, and invites
  - `CAMERA` & `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` — uploading party memories, avatars, and DM media
  - `NFC` *(optional, hardware-dependent)* — admin Bartender tap-to-log and card writer

---

## Installation

1. Download `blackout-vX.Y.Z+N-release.apk` from the [Latest Release](https://github.com/MaleficentAd1803/BlackOut-Mobile-Releases/releases/latest).
2. Open the `.apk` file on your Android device.
3. If prompted, allow **Install unknown apps** for your browser or file manager.
4. Launch **BlackOut** and sign in.

---

## Known Limitations

- **Background Push Notifications:** While the app is open or connected, real-time notifications are delivered over Socket.IO and the active party notification stays pinned locally. Delivery of push notifications when the app is completely killed requires Firebase Cloud Messaging (FCM) device-token support on the backend (currently Web Push VAPID only).
