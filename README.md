# Quick Chat · Un ratito juntos

A small, mobile-first, bilingual English/Spanish chat for family and friends. Supports text and compressed inline photos.

## Use it

Open https://marruffo.github.io/quick-chat/ on your phone. Enter a shared room word and your display name, then tap **Join chat / Entrar**. Friends use the same word. No sign-up. Rooms ignore capitals and accents; spaces and other punctuation become dashes.

## Ephemeral, not confidential

- No timed deletion or fading: received messages stay in memory for the entire room visit. Leaving clears the conversation and shows News; Return goes to the join form. Reloading starts at the join form; closing discards the page. No history is fetched. The visible feed keeps the latest 150 entries, so heavy traffic may push older text/photos off sooner.
- Messages and photos live only in page memory; the app writes no messages to storage, a database, or logs. Only room and display name are remembered in localStorage.
- MQTT clean sessions, QoS 0, retain false, no offline send queue; retained incoming messages are ignored. Offline messages can be lost and are not replayed. New visitors only see new messages.
- The public broker is outside our control: it and other subscribers may record traffic. Clearing the screen here cannot delete someone else's screenshots or copies.
- HTTPS and WSS encrypt transport, but this is **not end-to-end encrypted**. A room word is not a password; anyone can join, read, impersonate a name, or send messages. Never use for pastoral care, counseling, emergencies, or confidential information.

## Technical notes

One index.html, no build step, no backend account. mqtt.js 5.10.4 loads from jsDelivr. Uses wss://broker.emqx.io:8084/mqtt and quickchat/v1/<sanitized-room>. Automatic reconnect every 2 seconds; subscription restores before sending is enabled. Public service availability is not guaranteed; some networks block port 8084. Online only. No infrastructure fallback is configured.

Text is rendered with textContent, never HTML. Display names are capped at 40 characters and messages at 500. Oversized, malformed and retained packets are ignored. An approximate live count is shown, including yourself (never below 1 while in the room). Presence uses a separate room /presence topic, a 20-second heartbeat, join announcements with immediate peer responses, non-retained MQTT Last Will leave notifications, and a 90-second stale window checked every 5 seconds. Explicit Leave publishes a leave notification before disconnecting. Abrupt departures or sleeping phones can take roughly 90–95 seconds to disappear if the broker will is delayed. Counts represent connected browser sessions, not verified people; multiple tabs count separately. Public-broker presence is best effort and can be spoofed. noindex/nofollow/noarchive requests search engines not to index the page; this is not access control.

## Hosting

GitHub Pages: deploy from main, / (root). Edit index.html and commit to update. No payments, other service accounts, analytics, or message storage.

## Manual test checklist

Use two independent browser sessions in the same fresh room: send both ways; check delivery in 1–2 seconds and that messages remain past 60 seconds. Counts should reach 2, then 3 with a third session, and drop on Leave. Reload should clear messages and reset the join screen; Leave should clear messages and open News; Return should restore the join screen; a fresh solo room should show 1. Test at 390px width and on real iPhone Safari and Android Chrome. Reconnect after a network interruption.

## Photos / Fotos

Tap the orange + button (Photo / Foto), then Library / Galería or Camera / Cámara. A normal image picker and an optional environment-camera capture input are provided; exact choices depend on the phone/browser. Check the preview and tap Send photo. Photos and text are sent separately (no captions).

Client-side canvas compression strips metadata and converts to JPEG: longest edge at most 1280px, quality reduced from 0.82 down to 0.46, then dimensions reduced if needed. Transparent images get a white background; animations become a still frame. Fine detail may soften. Unsupported formats (including HEIC on some browsers) get a friendly error; try JPEG/PNG. Source files are limited to 25 MB and 50 megapixels.

Base64 image data is capped at 145,000 characters and the entire UTF-8 MQTT photo JSON payload at 150,000 bytes (roughly 150 KB, including base64 overhead). Broker limits and reliability are outside our control. Incoming packets over 150,000 bytes are ignored. Photo packets use the same room message topic, QoS 0 and retain false. The sender waits up to 10 seconds for its own broker echo before clearing the in-memory preview. On timeout/disconnect the preview remains for a manual retry; the same message ID prevents duplicate display. An echo confirms broker round-trip, not delivery to every participant. Reload/Leave clears the preview too. No files are uploaded to a storage service.

Keep photos casual, not confidential: the broker and anyone in the room can copy them. Compression is not encryption.

### Photo test checklist
Send a JPEG from one of two sessions and confirm it appears inline in both. Verify a text message alongside it, outgoing payload below 150,000 bytes, retention past 60 seconds, reload/Leave clearing, and 390px layout. Test real-device camera/library behavior separately.

## Warm full-screen interface

The single-room flow now uses a warm off-white/salmon palette inspired by the supplied reference: large friendly join typography, rounded inputs, orange primary controls, orange own-message bubbles with white text, neutral incoming bubbles with sender names above, and small local receipt timestamps. The chat fills the viewport: slim room/count/status bar, scrolling conversation, and bottom composer. There are no contact lists, conversation lists, filters, unread badges, voice messages, or saved conversations. Privacy guidance is on the join screen under Casual chats only.

Layout uses 100dvh with visualViewport height adjustment for mobile keyboards, iPhone safe-area CSS insets on all sides, and large touch targets. Timestamps are local arrival times, not verified send times. They are not stored.

## Typing indicator

Typing events go to quickchat/v1/<room>/typing (non-retained, QoS 0). Only a session ID, display name and active flag are sent—not drafts or message contents. Active announcements are throttled to once per 2.5 seconds. A 4-second pause, blur, send, leaving, or hiding the page sends a stop where possible; receivers expire stale typing after 6.5 seconds (checked every 750ms). Typing text is rendered safely with textContent and cleared on leaving/reload. It is best effort on the same public broker and is not proof someone is present.

### Redesign verification checklist

At 390px, inspect join/chat, including simulated 44px top and 34px bottom safe areas. Exchange text and a JPEG between two sessions; check own/incoming colors, sender names and timestamps. Check count, real typing show/clear on silence/send, no horizontal overflow, and leave/reload clearing. Native iPhone/Android keyboard and camera testing is still recommended.

## iPhone keyboard layout hardening

The app root now follows visualViewport height, width, offsetTop and offsetLeft, listening to viewport resize AND scroll (plus window resize/orientation and focus changes). This keeps the conversation/composer inside the actually visible viewport when Safari pans while opening its keyboard. The feed shrinks in flex layout, keeps the latest messages visible when composing, and drops the home-indicator bottom padding while a software keyboard is detected. Sending restores focus with preventScroll. The viewport also requests interactive-widget=resizes-content where supported; Safari may ignore that hint.

There are **no form elements anywhere**: joining and sending use explicit button handlers. The chat textarea has no form/name/required wrapper, uses autocomplete=off, and the hidden join inputs are disabled while chatting. Enter in a message remains a normal newline; use the orange send button to send. The whole-composer focus ring replaces the rectangular textarea outline.

### Safari native accessory limitation

The Previous/Next/Done (checkmark) accessory strip belongs to Safari, not the page. Removing form wrappers/autofill hooks is a best-effort cleanup, not a promise that Safari will hide it. The W3C Editing Group discussion records that web content currently has no supported opt-out: https://github.com/w3c/editing/issues/545 . A website cannot honestly guarantee removing this native row; the owner must confirm the result on the actual iPhone/iOS version. No private APIs, hidden-keyboard hacks, or contenteditable substitution were added.

Automated checks can validate no-form markup, viewport event wiring, 390px widths, simulated keyboard height/offset changes and console errors. They do not emulate Safari's real keyboard, address bar animation, accessory strip, or native iPhone camera behavior.


## Sender names, colors, and joins

Every incoming text/photo bubble has a darker, larger 14px sender label. Own bubbles retain the original orange/white design. Other display names map deterministically (NFC, trimmed, lowercase) to a 12-color warm pastel palette, with no color storage or shared state. Identical names share colors across devices; a finite palette can repeat for different names, so always use the visible name as identification, not color alone. Names are not authenticated. Named presence packets produce a bilingual join line once when that session is newly observed; heartbeats do not spam the feed. Older clients without named presence cannot produce a named join line. The 150-entry memory cap includes system join lines.

## News after Leave / Noticias al salir

Leave still disconnects MQTT and clears text, photos, typing, and presence, then opens a separate News view. Return to Quick Chat / Volver a Quick Chat restores the usual join screen without reconnecting automatically.

The view fetches Google News US (NATION) then World (WORLD), US English RSS topics, client-side through https://api.rss2json.com/v1/api.json?rss_url= (public no-key endpoint). It shows up to 10 headlines per section, source names and approximate elapsed time when available; story links open a new tab with noopener/noreferrer. These are English headlines with bilingual interface labels. No chat contents, room word or display name are sent to the news service. Nothing new is stored.

This is best-effort on free third-party public services: availability, CORS, quotas, RSS changes, freshness and converter caching are outside the app’s control. No account, API key, paid plan, server, analytics, or service fallback is configured. After 12 seconds a stalled load fails gracefully. Partial/complete failure shows friendly bilingual text and Retry; Return always works, including offline. It fetches only when News opens or Retry is tapped.

The feature is isolated in the `newsView` closure, `#news` section and scoped `#news` CSS. To remove it, remove those blocks and restore `$('leave').onclick=leave`. The app currently intentionally uses a light color scheme; no dark mode existed or was added.

Test on iPhone: multiple names and consecutive text/photo messages; stable colors after reload; own orange bubbles; join lines and count; typing; camera/library; keyboard showing/hiding and rotation; Leave opens News, US before World, story in new tab, Return restores join. Simulate offline news to check Retry and Return.
