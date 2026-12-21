# Evrima Companion v0.9.20.40 — Public Tester Bootstrap

This package is the temporary public bootstrap for Evrima Companion.

> [!IMPORTANT]
> **v0.9.20.40 is not the current Stable Companion.** After the first launch, go to **Updates → Check for updates** and install the newest Stable version before testing. Current Stable: **v0.9.20.66**.

## Install

1. Download `Evrima-Companion-v0.9.20.40-Public-Tester.zip` from the Assets section.
2. Before extracting, right-click the ZIP → **Properties**. If Windows shows **Unblock**, tick it and click **Apply**.
3. Extract the entire ZIP.
4. Run **`BUILD AND INSTALL EVRIMA COMPANION.cmd`**.
5. Wait for the local build and installation to finish.
6. Open **Updates → Check for updates** in Companion and install the newest Stable version.

**Python is not required.** The tester ZIP contains its own private build runtime.

## What Companion includes

Current Stable builds include:

- Redesigned interface with expandable sidebar menus, focused Map and Settings tabs, and clearer layouts inside each page.

- Official and Unofficial Evrima server browser.
- Saved dinosaur profiles.
- Dinosaur Guide with quick-reference diet, growth and species information plus offline reference data.
- Live desktop Vulnona Gateway map, optional enhanced tracking and waypoints.
- Survival Vitals HUD for Health, Growth, Food and Water.
- Prime Tracker with zone progress and growth ETA.
- Persistent Dinosaur Life Memory, active playtime, life history and last-known state/location recovery.
- Party location, selected vitals and shared-pin support.
- Optional Companion accounts with persistent sign-in, recovery words and account management.
- Online Friends with friend requests, blocking, online presence, Invisible Mode and privacy-controlled server/dinosaur sharing.
- Messages with direct/group conversations and available shared channels (subject to account access).
- Beta programme applications, username reporting and private privacy enquiries.
- Phone/tablet Second Screen with Map, Dinosaur and Party views over the local network.
- Built-in private bug reports and reply threads.
- Multiple interface languages and appearance settings.
- Optional privacy-minimised technical telemetry.
- Persistent map/navigation tools, Companion hotkeys, a top-centred click-through Quick Bar with selectable Health/Food/Water and other live information, and sortable Server Browser columns.
- Optional Growth/Prime milestone and low Food/Water notifications.
- Optional uninstall feedback and telemetry-retention/deletion choice during uninstall.

OCR is currently disabled in Stable because current map/location and Prime functionality uses the working non-OCR live location path.

## Current Stable — v0.9.20.66

**v0.9.20.66 is available through Companion's built-in Stable update channel.**

- Added optional **Enhanced Location Tracking**. Enable it once in **Map & overlays → Map controls**; the preference is remembered between sessions. After initial setup, Companion can attach to an already-running game.
- Uses fresh own-player movement data from the local game log in confirmed Gateway sessions, including official, unofficial and private servers where compatible logging is available. The existing Vulnona map, Prime Tracker and enabled location-sharing features receive the same calibrated position.
- Fixed map and Quick Bar lifecycle: clear live tracking on disconnect and hide automatic overlays when the game closes. Manual map use remains available.
- Logging remains enabled between sessions. **Disable / restore** removes the Companion-owned setting once the game is closed. Update and uninstall flows protect the configuration and its verified backup.
- Removed the experimental offline survey map from the release; the existing Vulnona map remains the live map.

**Notes:** Enhanced tracking is opt-in and does not require OCR. Verbose game logs can grow and may affect performance. If The Isle rewrites the configuration while Companion is closed, open Companion with the game closed once to prepare logging again. Standard tracking remains available if enhanced samples are unavailable. Public-server developer approval has not been established. Prime-zone accuracy still depends on matching Vulnona zone data.

### Previous release — v0.9.20.65

This release updates Companion for The Isle: Evrima **0.22.198**, adds the Messages interface and makes background refreshes more efficient.

- Added **Baryonyx** to the playable roster and Dinosaur Guide. Unverified species statistics are shown as unknown.
- Updated Prime Tracker's guidance for adulthood at 75% growth, full growth at 100%, entombing, the fourth Prime mutation and post-growth aging. Aging guidance is an estimate, not a live age or Prime-status measurement.
- Introduced an experimental offline survey map in v0.9.20.65; it is no longer included from v0.9.20.66.
- Added a **Messages** page with direct and group conversations, available shared chat channels, replies, edits, reactions, typing indicators, read receipts and message reporting. Messaging requires sign-in and is subject to service availability and account eligibility.
- Improved conversation reopening with protected local direct/group history, faster local reaction feedback and background synchronisation. The chat service remains authoritative.
- Reduced unnecessary background network requests for account, Friends, update, announcement and bug-report refreshes while retaining automatic updates and privacy controls.

**Prime Tracker notice:** Migration, mass migration and patrol tracking may still be inaccurate until matching Vulnona zone data is available. Live location tracking, Survival Vitals and growth estimates remain subject to the existing local-data limitations.

Approved Beta testers can receive eligible private updates. The existing Friends, Party and map-sharing features remain available.

### Previous release — v0.9.20.64

v0.9.20.64 introduced the following account and stability improvements, retained in v0.9.20.65.

This release brings together the compatibility improvements and stability fixes from the recent development builds.

- Separate **Account** and **Friends** pages, with automatic account, friend-request and Beta status updates.
- Sign in and recover using your username alone when it is unique. If several accounts share a name, use the full username including its four-digit tag.
- Improved account recovery, including developer-issued single-use recovery codes valid for 30 minutes, persistent reset notices and replacement recovery words after a successful reset.
- Request and download account data privately through **Privacy & Data**.
- Improved background processing, shutdown stability, bug-report reply checks and dinosaur-life tracking.
- Updated Prime Tracker map-version discovery and warnings when older zone data is used.
- Correct version information in Windows executable properties.

**Prime Tracker notice:** Migration, mass migration and patrol tracking may be inaccurate following the latest Evrima update until matching Vulnona map data is available. Live location tracking, Survival Vitals and growth estimates remain available, subject to the existing local-data limitations.

Approved Beta testers can receive eligible account-targeted update offers. Stable and Beta installations continue to use the same Friends, Party and map-sharing features.

### Earlier release — v0.9.20.63

Improved background account and update checks, worker cleanup and application shutdown to address unexpected crashes. Added local crash diagnostics to assist troubleshooting.

### Earlier release — v0.9.20.60

v0.9.20.60 fixed several problems with **notifications and Friends**. Notifications now adjust to longer messages, and an older notification timer no longer cuts short a newer message. Accepted friends can trigger an online alert when they have enabled online visibility, while incoming friend requests appear automatically without a manual refresh. At the time of v0.9.20.60, signed-in clients checked Friends information roughly every **15 seconds**; v0.9.20.65 reduces background polling.

**Friends on the same server** are now grouped automatically under **Map & overlays → Party & phone**, without requiring a Party code. Friends' map positions can also appear on the desktop map or Second Screen, but **both people must explicitly enable server and live location sharing**, and neither may use Invisible Mode. Location sharing is **off by default**; only recent, verified live-game positions are eligible. The existing manual Party system remains available.

v0.9.20.59's interface redesign and previous Companion functionality remain included.

## Optional telemetry

Telemetry is off by default. If enabled, it helps us see how Companion works across different PCs, which features are being used and where technical problems may be happening during public testing.

It does not intentionally include map coordinates, screenshots, Steam/EOS identity, Party messages or personal files. Optional error telemetry is limited to coarse feature/error categories, and v0.9.20.54 avoids treating expected background Party reconnect/network outcomes as application errors. The current payload can be inspected inside Companion before enabling it.

## Windows security

The tester build is currently unsigned. SmartScreen or Smart App Control may warn or block it depending on the Windows configuration.

Using Windows **Unblock** does not disable Defender, SmartScreen or Smart App Control. Do not disable Windows security protections solely to run Companion.

## Reporting bugs

If Companion opens, use the built-in **Report Bug** page whenever possible. If the bootstrap fails before Companion can open, see `docs/SUPPORT.md` in the repository.

## Checksum

A SHA-256 checksum file is provided as a separate Release asset.

Evrima Companion is an unofficial fan-made utility and is **not affiliated with, sponsored by or endorsed by Afterthought LLC or the developers/publishers of The Isle**.
