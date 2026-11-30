# Nexa

Nexa is an independent peer-to-peer messaging app with its own brand. It does not connect to or impersonate WhatsApp.

## Included
- Local profile and private Nexa ID
- Direct peer-to-peer text chat via PeerJS/WebRTC data channels
- Browser voice/video calling with WebRTC
- Local chat history and text status updates
- Responsive web layout and PWA install metadata

## Important behavior
There is no user account server or central message history. Both people must be online; exchange Nexa IDs manually. Messages are saved on the sender's device and delivered live to the connected peer. Calls need camera/microphone permission and HTTPS. PeerJS's public signaling broker is used for initial peer discovery; media and data flow peer-to-peer.

Run locally: `python3 -m http.server 8080 --directory outputs`, then visit `http://localhost:8080`.

## Install

The site is a Progressive Web App. On Android Chrome, open the published site, open the browser menu, and choose **Install app** or **Add to Home screen**. A signed native APK still requires Android packaging/signing tools.
