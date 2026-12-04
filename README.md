# Quick Chat · Un ratito juntos

A small, mobile-first, bilingual English/Spanish chat for family and friends.

## Use it

Open https://marruffo.github.io/quick-chat/ on your phone. Enter a shared room word and your display name, then tap **Join chat / Entrar**. Friends use the same word. No sign-up. Rooms ignore capitals and accents; spaces and other punctuation become dashes.

## Ephemeral, not confidential

- Each received message fades at 29.5 seconds and is removed at 30 seconds. Background tabs clean up on return. Reloading or leaving clears the screen. No history is fetched.
- Messages live only in page memory; the app writes no messages to storage, a database, or logs. Only room and display name are remembered in localStorage.
- MQTT clean sessions, QoS 0, retain false, no offline send queue; retained incoming messages are ignored. Offline messages can be lost and are not replayed. New visitors only see new messages.
- The public broker is outside our control: it and other subscribers may record traffic. Disappearing here cannot delete someone else's screenshots or copies.
- HTTPS and WSS encrypt transport, but this is **not end-to-end encrypted**. A room word is not a password; anyone can join, read, impersonate a name, or send messages. Never use for pastoral care, counseling, emergencies, or confidential information.

## Technical notes

One index.html, no build step, no backend account. mqtt.js 5.10.4 loads from jsDelivr. Uses wss://broker.emqx.io:8084/mqtt and quickchat/v1/<sanitized-room>. Automatic reconnect every 2 seconds; subscription restores before sending is enabled. Public service availability is not guaranteed; some networks block port 8084. Online only. No infrastructure fallback is configured.

Text is rendered with textContent, never HTML. Display names are capped at 40 characters and messages at 500. Oversized, malformed and retained packets are ignored. Feed capped at 150 messages to limit memory; heavy traffic may remove older messages sooner. A roster is deliberately omitted: anonymous public-broker presence is not dependable. noindex/nofollow/noarchive requests search engines not to index the page; this is not access control.

## Hosting

GitHub Pages: deploy from main, / (root). Edit index.html and commit to update. No payments, other service accounts, analytics, or message storage.

## Manual test checklist

Use two independent browser sessions in the same fresh room: send both ways; check delivery in 1–2 seconds, fade/removal after 30 seconds, reload clears messages, and a new one-person room works. Test at 390px width and on real iPhone Safari and Android Chrome. Reconnect after a network interruption.
