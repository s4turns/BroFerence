# Changelog

Versions match the number shown in the app footer and in `README.md`.

> **Note:** releases up to March 2026 were numbered v2.1–v2.3 in this file while the app and
> README used the v1.x line. Those entries have been folded into the v1.x versions they
> actually shipped in, so this file now follows one sequence: v1.0 → v1.9 → v2.0 → v2.1.

---

## Unreleased

- **Screen share is far cheaper to send.** It captured at up to 60 fps and sent a fixed 4 Mbps
  to every viewer, each viewer being a separate encode. It now has two profiles, picked under
  Options → Screen Share. **Text** (the default) is up to 1080p at 30 fps with 3 Mbps per
  viewer, and gives up frame rate before resolution when bandwidth is short. **Motion** is 720p
  at 30 fps with 4 Mbps, and holds its frame rate. Above four peers each drops to 2 / 2.5 Mbps,
  and low-bandwidth mode caps both at 800 kbps (Text at 10 fps, Motion at 15). The capture size no longer follows the camera
  quality setting, so a 480p camera no longer blurs shared text. Switching profile mid-share
  retunes the live capture with no renegotiation.
- **The stats tooltip shows the screen share.** While someone presents, it adds Share and Share
  FPS rows read from the screen share's own connection. The existing rows are now labelled Cam and
  Cam FPS. Before, a presenter's tooltip only showed the camera, which drops to 15 fps while
  sharing, so it looked like the screen share was stuck at 15.
- **Camera budgets scale with the room.** Every peer used to get 1.5 Mbps at an uncapped frame
  rate. It is now 1.5 Mbps / 30 fps with up to 2 peers, 1 Mbps / 24 fps with 3–4, and 600 kbps /
  20 fps with 5 or more. Budgets are rebalanced as people join and leave. Mobile capture is capped
  at 30 fps, and while presenting the camera drops to 15 fps. The camera encoding logic that was
  copied in five places is now one function.
- **Tron is the default theme.** This only affects people who have never picked a theme.

## v2.6 — 2026-10-04

- **The header bar is about 40% shorter.** Most of its height was empty space inside the
  artwork's viewBox rather than padding. Cropping the viewBox to the letterforms takes the bar
  from roughly 100px to 57px. `sync-logo.py` matches on the new viewBox.
- **The join screen heading stays reachable.** When the form was taller than the window, centring
  pushed the top of it under the header where it could not be scrolled to. It now uses
  `align-items: safe center`.
- **A reconnecting user reclaims their session.** A dropped socket stays registered for up to
  `ping_interval + ping_timeout` (80s). Until then it held the user's nick, so they came back
  renamed, and `relay_to_peer()` sent their signaling to the dead socket. A register under a
  clientId that is already connected now evicts the old socket without the leave path, so the
  owner role, the presenter slot and the room survive the gap. A delayed sweep removes a room
  that an eviction emptied and nobody returns to. The client keeps its id in `sessionStorage`, so
  a reload counts as the same session; two tabs are still two participants.
- **A congested relay no longer reads as a peer dropping repeatedly.** On a saturated path ICE
  flips to `disconnected` for a second or two several times a minute and recovers on its own.
  The disconnect HUD now waits for 4s of continuous disconnection, still ahead of the 6s ICE
  restart. `failed` stays immediate.
- **A third relay, in Amsterdam.** It is added to the probe list and both ICE arrays. The deploy
  writes a third `allowed-peer-ip` line on the primary, and its credential comes from `.env` as
  `TURN3_PASSWORD`.
- **A relay outage no longer pins someone to a distant relay for the whole session.** The relay
  order is only cached in the tab when every relay answered the probe. A partial result still
  decides the current join but is not written, so the next join probes again.
- **The header logo tears all the time.** 13 independent scanline bands now run on their own
  short cycles with larger throws and a constant sub-pixel jitter, instead of two short bursts
  with three wide slices. All of it is still off under `prefers-reduced-motion`.
- **Mobile layout for phones and tablets.** Touch-first devices get `html.mobile`, detected by
  user agent (including iPadOS, which reports itself as a Mac) or a coarse, hover-less pointer.
  `?layout=mobile|desktop` forces a layout and is remembered; `?layout=auto` clears it. The layout
  lives in `client/mobile.css`, scoped entirely under that class, so desktop is unchanged.
  Existing buttons are moved rather than duplicated, so every handler and every by-id state update
  keeps working.
  - Mic, camera, flip camera, chat, options and leave sit in a bottom dock, which becomes a rail
    on the right in landscape, where the header also collapses. The old fixed bar lived inside
    the local tile and vanished whenever another tile was spotlit.
  - The page uses `100dvh` and `viewport-fit=cover`, so it fits the visible height and clears the
    notch and home indicator.
  - Portrait grid: 1 fills the screen, 2 stack, then 2×2 and 2×3. Landscape: side by side, 2×2,
    3×2. Past six people the grid scrolls with fixed-shape tiles. Camera tiles crop to fill;
    screen tiles and the spotlit tile show the whole frame.
  - Each remote tile and screen tile gets a `⋯` button that opens its existing control strip as a
    labelled bottom sheet. Mute, hide video, volume and every moderator button appear there,
    including ones added later by `refreshModeratorControls()`. The volume row is hidden where
    `HTMLMediaElement.volume` is read-only (iOS). Tapping the signal bars shows the stats tooltip
    without spotlighting the tile.
  - Chat is a full-screen sheet sized from `visualViewport`, so its input stays above the
    on-screen keyboard. Options and the changelog open as bottom sheets. Lock Room and Share
    Screen move into Options; Share Screen is dropped where `getDisplayMedia` does not exist. The
    Video Quality row is hidden because mobile ignores it.
  - While connected, the status bar is hidden; on error it shows as a pill at the top.
- **Mobile extras.**
  - Flip between front and back camera. The old track is stopped first because iOS cannot open
    two cameras at once, and the previous camera is reopened if the switch fails.
  - A Screen Wake Lock is held during a call and re-acquired when the tab comes back.
  - When the tab becomes visible again, a camera or mic track that iOS ended while another app
    was in front is reopened and swapped onto every connection.
  - A photo picker in chat feeds the existing image path, since phones cannot practically paste
    an image.
- **Device switches respect mute.** Camera switching now goes through one
  `replaceLocalVideoTrack()`, which keeps a camera the user turned off turned off. The microphone
  switch does the same for mute. Both used to turn the new device on silently.

## v2.5 — 2026-09-08

- **Moderators and the owner can stop someone else's screen share.** Until now a share could only
  be ended by the person sharing it, so the mildest response to an unwanted screen — a private
  tab, a document nobody meant to show — was to kick them. The button appears on the sharer's
  camera tile and on their screen tile, and only while they are actually sharing. Permissions are
  the existing `can_act_on` rule, unchanged: the owner can stop anyone, a co-mod can stop anyone
  but the owner. It is a one-shot action, not a lock — the user is free to start a new share.
  Server-side it both notifies the target and releases the presenter slot, so every viewer's tile
  clears and everyone's share button re-enables rather than waiting on the target's client.
- **A glitch-cyberpunk wordmark replaces the plain text logo.** `[BROFERENCE]` is now drawn
  artwork in the header bar: geometric letterforms with a chromatic split, torn slices and
  scanlines, shaking and tearing in a short burst every few seconds and sitting still in between.
  It is inlined SVG rather than an image so it recolours with the theme, and it holds still
  entirely for anyone with `prefers-reduced-motion` set.
- **Every theme gets its own aberration palette.** The split channels use dedicated
  `--logo-ghost-a`/`--logo-ghost-b` tokens instead of `--secondary`/`--danger`, which on amber,
  sunset and tron sit too close to `--primary` and collapsed the effect into a single blur. Tron
  gets the Grid's own cyan/orange opposition; corporate, the one light theme, drops the screen
  blending that would otherwise wash the mark out to white.

---

## v2.4 — 2026-09-08

The signaling default moves to WebSocket, and the reason it moves gets fixed at the same time.

- **WebSocket is the default transport.** The prejoin and Options selectors still offer `Auto`,
  `QUIC` and `WebSocket`, and QUIC is as supported as it was — but a client with no stored
  preference now starts on WSS instead of reaching for QUIC first. `broference-signaling-transport`
  is only ever written by an explicit choice, so anyone who picked a transport keeps it.
- **A QUIC peer that vanishes no longer hangs the room.** The server's receive loop for a
  WebTransport session blocks until something feeds it EOF, and the only reliable trigger was
  aioquic's `ConnectionTerminated` — which a `QuicConfiguration` with no idle timeout and no
  keepalive may never produce. A killed tab or a dropped UDP path therefore left the peer in the
  room: no `user-left`, no roster update, a tile that never cleared. The listener now sets an
  explicit 30s `idle_timeout` and PINGs each open session every 10s, so a live peer's ACK holds
  the connection open and a dead one times out. This is the QUIC counterpart of the WSS listener's
  `ping_interval=20`/`ping_timeout=60`, which is why the WebSocket path never had the bug.
- **A failed QUIC write ends the session.** `Peer.send()` swallowed every exception, so
  broadcasting to a dead peer could not surface the death either. Genuine failures now end the
  session; "already closed" stays quiet, since that case is handled where it is raised.
- **Smaller QUIC teardown fixes.** A `StreamReset` arriving before the signaling stream exists now
  ends the session instead of falling through into H3; `_end_session()` is idempotent and drops
  its peer reference rather than pinning a dead one for the life of the connection; and the
  session task is cleared when it finishes.
- **Closing a tab disconnects promptly.** There was no `pagehide` or `beforeunload` handler at all
  — on WSS the OS closing the TCP socket covered for it, but a QUIC session had nothing
  equivalent. The client now leaves the room on `pagehide`, and `QuicTransport.close()` ends its
  bidirectional stream before closing the session so the server gets a `stream_ended` it can act
  on immediately.
- **Housekeeping since v2.3.** A dropped peer's tile is held for 10s under a `DISCONNECTED`
  countdown instead of disappearing outright, and that HUD now also shows on local connection
  loss rather than only when someone else leaves. Scripts moved to `scripts/` and docs to
  `docs/`, and the linters are clean.

---

## v2.3 — 2026-08-29

Follow-up to v2.2, which shipped the QUIC signaling transport but only exposed the choice from
the in-call Options menu.

- **The signaling selector is on the prejoin screen.** It sits with the mic and camera pickers,
  so the transport can be chosen before joining instead of only after. Both selectors read and
  write the same `broference-signaling-transport` preference and update each other on change, so
  neither can drift out of step — the same pattern low-bandwidth mode already uses across the
  options menu and the prejoin controls. Where WebTransport is unavailable, the QUIC option is
  disabled in both.
- **QUIC handshake logging no longer floods the signaling log.** aioquic logs version
  negotiation, ALPN selection, and several "Duplicate CRYPTO data" lines per connection at INFO.
  Since it shares a log with the signaling server, every join added multiple lines of transport
  detail between the events worth reading. The `quic` and `http3` loggers are now capped at
  WARNING; genuine problems still appear.

---

## v2.2 — 2026-08-28

Signaling gains a second transport. Media is deliberately untouched: audio and video still ride
WebRTC/SRTP through the coturn relays, and the relay-only privacy model is unchanged.

- **Signaling over QUIC, with WebSocket as the fallback.** The signaling channel can now run as
  WebTransport over HTTP/3 on UDP 8767, alongside the existing WSS listener on 8765. Both feed
  the same message router, so a QUIC peer and a WebSocket peer share a room with no difference
  in behaviour. Options &rarr; Signaling picks `Auto` (try QUIC, fall back), `QUIC` (force, and
  fail loudly rather than downgrade), or `WebSocket`. The status bar reports what is actually
  carrying the session, since Auto would otherwise be opaque.
- **Fallback is the common path, not an edge case.** Networks that block outbound UDP, and
  Safari and iOS which have no WebTransport at all, land on WebSocket — which is exactly the
  pre-existing behaviour. A failed QUIC attempt puts it on a five-minute cooldown so reconnects
  do not pay the handshake timeout every time, and a QUIC session that dies within ten seconds
  of opening is treated as unhealthy and pinned to WebSocket for the retry.
- **Transport-neutral server internals.** The signaling server keyed its client registry and
  room membership directly on the `websockets` protocol object and called `.send()` on it in 43
  places. Those now hold a `Peer` wrapper that both transports implement, so the message router,
  `broadcast_to_room`, and every handler are unchanged. Sends no longer raise, which removes the
  case where one dead socket aborted a whole room broadcast.
- **Fixed a signaling connection that could never reconnect.** `connectSignalingServer()`
  resolved only on a `registered` reply and rejected only on a socket error, so a channel that
  opened and then closed cleanly settled neither way. The `await` inside the reconnect loop
  waited forever and the client never came back without a manual refresh. It now also settles on
  an early close and on a timeout — which is what makes the QUIC fallback safe.
- **The message pump no longer swallows errors.** `JSON.parse` and the message switch ran
  unguarded inside an async handler, so any throw became an unhandled rejection that dropped the
  message after it had already mutated state. Both are now caught and logged.

Deploy note: UDP 8767 is optional. With it closed the app works exactly as it did in v2.1.

---

## v2.1 — 2026-08-19

Follow-up audit of the "never prompted for mic/cam" reports. v2.0 fixed one cause; these are
the rest, including a regression v2.0 introduced.

- **Safari and iOS were never prompted — caused by v2.0.** WebKit only surfaces the permission
  prompt while the click that opened the prejoin screen still counts as user activation, and
  any `await` before `getUserMedia` spends it. v2.0 awaited `enumerateDevices()` first to decide
  which kinds to ask for, which silently cost WebKit its prompt entirely. `getUserMedia` is now
  the first thing called, with nothing awaited ahead of it; the device probe moved to the
  failure path, where activation no longer matters. Chromium is unaffected either way, which is
  why Chrome-only testing missed it.
- **In-app browsers are detected.** Rooms travel by invite link, and a link opened inside
  Instagram, Facebook, TikTok, or WeChat gets camera and mic denied with no prompt and no way
  for the user to grant it. `isInAppBrowser()` recognises the common webview user agents and the
  prejoin screen explains to reopen in Safari or Chrome. Joining still works for listening.
- **Unanswered prompts now say where to look.** Chrome downgrades the prompt to a small
  address-bar icon for users who habitually block, and a dialog behind another window is easy to
  miss. If the request has not settled after four seconds the notice names the padlock/camera
  icon. The timer is cleared as soon as the request settles.
- **Blocked is distinguished from dismissed** via `navigator.permissions.query()`, called only
  *after* a refusal so it can never reintroduce the activation bug. A standing block gets
  unblock instructions; a dismissed prompt is told to reload. Firefox and Safari throw on the
  descriptor, so it degrades to the block wording.
- **Insecure origins are named** as the reason devices are unavailable, rather than presenting
  as a silent failure.

---

## v2.0 — 2026-08-19

- **Fixed invisible tile buttons.** Volume and hide controls on video tiles render and respond
  correctly.
- **Dev environment matches prod**, serving on 443/8765 instead of 8443/8766.
- **Screen share waits for the presenter slot** before broadcasting, instead of sending into a
  slot the server has not granted.
- **Restart warning.** A deploy broadcasts a 60-second countdown to everyone in a call before
  containers go down (`SIGUSR1` to the signaling server; `update-vps.sh` waits out the same
  grace period). The dev redeploy does the same.
- **The room owner is the sole E2EE key authority**; keys are regenerated when ownership
  changes.
- **IRC bridge reconnects reliably** — connects to the hostname its certificate covers, and
  registers under a nickname and realname the network's bot check accepts.
- **Join without a mic or camera.** Devices are now requested individually instead of as a
  single `getUserMedia({video, audio})` call. That call is all-or-nothing: a missing or busy
  camera rejected the whole request, so a user with a working microphone got nothing — and
  because Chrome fails fast for a device that does not exist, no permission prompt ever
  appeared, which is why it looked like the app never asked. The client now probes which
  device kinds exist, tries `audio+video` → `audio` → `video`, and keeps whatever the browser
  hands over.
- **Joining with no devices actually works.** The old fallback claimed you could still join,
  then re-ran the same failing request and stopped at "Failed to join room". A participant
  with no tracks also produced an offer with zero m-lines, so they would have received
  nothing even if they had got in; receive-only transceivers are now added for any kind that
  cannot be sent. A peer who sends no media never fires `ontrack` either, so nothing put them
  in the grid — they now get an avatar tile on connect and can be moderated like anyone else.
- **Prejoin explains itself.** Distinguishes a missing device, blocked permission, a device
  held by another app, and a non-HTTPS origin, and says how to fix each. Controls for absent
  devices are disabled and labelled rather than silently inert, and empty device dropdowns
  read "No microphone detected" instead of rendering blank.
- **Automatic reload after a restart.** When the countdown expires the client polls the origin
  and reloads the moment it answers again. It cannot reload on the spot: the containers are
  going down as the countdown ends and the rebuild takes a couple of minutes, so an immediate
  reload only lands on a connection error. Previously the countdown just left everyone on a
  dead socket with a banner telling them to rejoin by hand. After ten minutes without an
  answer the client stops and says so, rather than reloading into an error page and hiding a
  broken deploy.
- **Fixed stale pages after a deploy.** nginx sent no cache headers for HTML, so browsers
  heuristically cached `app.html` and kept showing the previous build — including the old
  version number in the corner — even after a successful update. The `?v=<commit>`
  cache-busting only ever covered the assets *referenced by* app.html, never app.html itself.
  HTML is now served `no-cache`, which also stops the auto-reload from picking a cached page
  back up.
- **Chat button no longer boxes its own icon.** `.room-info span` was written for bare spans
  sitting directly in the header, but `.room-info` now holds only the chat button, so the rule
  was giving the icon wrapper the button's own border, padding, and background — a second box
  inside the button. It also squared off the notification badge's border radius. Scoped to
  `.room-info > span`, in the base rule and both breakpoint overrides.

---

## v1.9 — 2026-08-18

- **Screen share gets its own tile.** A share no longer replaces the sharer's camera. It rides
  a dedicated send-only peer connection and joins the grid as a separate tile, so people see
  the face and the screen at once.
- **Screen audio is separate.** Desktop audio travels with the screen tile and has its own
  volume and mute, so muting someone's screen no longer mutes their voice. Replaces the old
  mic/desktop mixer, which only existed because there was a single audio sender.
- **One presenter at a time**, tracked server-side and released automatically if the presenter
  leaves or crashes.
- **End-to-end encryption covers screen connections**, not just the camera mesh.
- **Camera is throttled while presenting** — roughly 400 kbps at half resolution, since camera
  plus screen to every peer is a lot of relayed uplink.
- **SVG icons throughout** — around 80 emoji replaced with inline stroke icons that inherit
  each theme's colour.
- **"AI Noise Suppression" renamed to "Noise suppression."** It never used a model; it is a
  DSP noise gate.

---

## v1.8 — 2026-05

- Migrated to broference.cam; TURN realm updated to match
- fail2ban jails for SSH, nginx, and TURN, with log volumes mounted from the containers
- iptables hardening — INPUT DROP policy, rate-limited SSH, DOCKER-USER WebSocket flood
  protection
- Setup scripts genericised — hostname and paths auto-detected, no hardcoded values

---

## v1.7 — 2026-04-26

- Gravatar support, hashed client-side and broadcast peer-to-peer
- Nickname persistence in localStorage, auto-filled on return
- Video quality selector (480p / 720p / 1080p), persisted across sessions
- Options menu consolidation — invite, DEFCON, and bug report moved into the options panel
- Room name shown in the tab title
- Dual coturn relay, replacing the Metered.ca dependency with a second self-hosted server

---

## v1.6 — 2026-04-01

- Per-participant hide video, disabling inbound track decoding to save CPU/GPU
- DEFCON button to kill all video feeds at once
- Screen share audio mixer with independent mic and desktop sliders
- Hardware codec preference — H.264 → VP9 → AV1 → VP8
- Corporate theme
- Noise suppression off by default
- PBKDF2-HMAC-SHA256 room password hashing, 260k iterations
- XSS hardening — all user strings sanitized before DOM insertion
- Fixed stats monitoring interval leak on reconnect
- Fixed null crash when stopping screen share from the browser's own UI

---

## v1.5 — 2026-03-25

- Low Bandwidth Mode — 480p/15fps with capped bitrates, auto-enabled on mobile
- Moderator succession — the role transfers automatically when a moderator leaves
- iOS/Safari fix — zero relay candidates now falls back to direct P2P
- WebSocket reconnect no longer drops healthy peers
- Prejoin defaults — microphone on, camera off
- Prejoin ON/OFF labels on the mic, camera, and low bandwidth buttons
- UI cleanup — chat, invite, and bug report moved to the header

---

## v1.4 — 2026-03-25

- **ICE restart on disconnect.** WebRTC `connectionState: disconnected` was never recovered —
  Firefox, Safari, and mobile often stay there rather than moving to `failed`, so a restart
  was never triggered and calls silently died after long sessions. A restart is now attempted
  after 6 seconds, with removal only after 30 seconds if recovery fails.
- **WebSocket auto-reconnect** with exponential backoff (2s → 4s → 8s, capped at 30s). The
  local camera/mic stream is preserved and peer connections are re-established after
  rejoining. Intentional disconnects (leave, kick, ban) still fully clean up.
- **Fixed username showing as "User" after reconnect** — a persistent `knownUsernames` map now
  survives peer teardown.
- **Cache-busting for static assets** — `update-vps.sh` stamps the git commit hash onto asset
  URLs on every deploy.
- Signal bars with RTT and packet-loss stats on each video tile
- TURN relay-first ICE strategy with P2P fallback; fixed the responder not switching off
  relay-only after TURN failure
- Fixed ICE restart storm with throttle, backoff, and a retry limit
- Fixed moderator promotion so the role is actually transferred

---

## v1.3 — 2026-02-18

- Microphone device selector, switchable live, supporting NVIDIA Broadcast / RTX Voice
- Fixed scratchy audio caused by `Math.exp` in the audio worklet hot path
- Fixed outgoing audio distortion and glitchy mobile audio

---

## v1.2 — 2026-02

- Noise suppression — adjustable noise gate with live mic level visualization
- Per-user volume controls
- Theme selector — five themes
- Screen share with audio
- End-to-end encryption — AES-GCM-256, moderator-controlled

---

## v1.1 — 2026-02

- Multi-domain SSL certificate auto-discovery
- On-demand IRC bridge
- Dynamic hostname detection in the update script

---

## v1.0 — 2026-01

- Initial release — multi-participant video, TURN server, IRC bridge, Matrix UI
