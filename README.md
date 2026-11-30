# Nexa

Nexa is an independent chat app prototype with email/password screens, peer-to-peer messages and audio/video calls, status, channels, settings, notifications, and a mobile-friendly installable web app.

## Run

Open the GitHub Pages site over HTTPS. On first visit, create an account with email and password. Use **Copy Nexa ID** to share your connection ID, then **Add contact** to connect to another user. Both people must be online at the same time for messages and calls.

## Current limitations

This build avoids Supabase and has no hosted authentication or application database. Accounts, password hashes, settings, channels, statuses, and chat history are stored only in that browser. They do not sync between devices. Channels and statuses are device-local. Incoming notifications work only while the app is open in a background tab with browser permission; true push delivery needs a server. PeerJS's public signaling broker helps peers find each other; messages and call media go directly between peers. Group chat, file/media sharing, and end-to-end encryption are not implemented.

Install on Android from Chrome's menu with **Install app**. This installs the PWA; it is not a signed native APK.
