<div align="center">

# Evrima Companion

**A Windows companion app for The Isle: Evrima — live map tools, server browser, Survival Vitals, Prime Tracker, Dinosaur Guide, Party/Friends, Messages and Second Screen.**

[![Public Tester](https://img.shields.io/badge/Public%20Tester-v0.9.20.40-orange?style=flat-square)](https://github.com/PwNz-Noobinator/evrima-companion/releases/tag/v0.9.20.40)
[![Stable](https://img.shields.io/badge/Stable-v0.9.20.66-brightgreen?style=flat-square)](https://github.com/PwNz-Noobinator/evrima-companion)
[![Platform](https://img.shields.io/badge/platform-Windows-0078d4?style=flat-square&logo=windows)](https://github.com/PwNz-Noobinator/evrima-companion)
[![Downloads](https://img.shields.io/github/downloads/PwNz-Noobinator/evrima-companion/total?style=flat-square&label=release%20downloads)](https://github.com/PwNz-Noobinator/evrima-companion/releases)

**[Download](https://github.com/PwNz-Noobinator/evrima-companion/releases/tag/v0.9.20.40)** · **[Feature guides](#feature-guides)** · **[Changelog](CHANGELOG.md)** · **[Support](docs/SUPPORT.md)** · **[Privacy](PRIVACY.md)**

</div>

> [!CAUTION]
> ### Update after your first launch
> The GitHub download is the **v0.9.20.40 bootstrap**. The current Stable version is **v0.9.20.66**.
>
> After Companion opens, go to **Updates → Check for updates** and install the newest Stable version before testing. Do not evaluate or report current Companion behaviour while still on v0.9.20.40.

Evrima Companion brings the tools you are likely to want while playing **The Isle: Evrima** into one application. It is currently in public testing and is an unofficial fan-made project.

## What it does

| Feature | What it does |
|---|---|
| **Interface & navigation** | Expandable sidebar menus and focused Map, HUD, Waypoint, Settings and Social sections, with a cleaner layout throughout. |
| **Server Browser** | Browse Official and Unofficial Evrima servers with search, filters, favourites, ping and player counts. |
| **Dinosaur Profiles** | Keep per-server dinosaur details, growth, location, mutations, notes and Prime ETA when available. |
| **Dinosaur Guide** | Browse quick-reference diet, growth and species information for current playables, with an offline cache and current-dinosaur following. |
| **Live Map** | Desktop Vulnona Gateway map with optional automatic enhanced location tracking, manual coordinates, waypoints, sizing and opacity controls. |
| **Survival Vitals** | Compact Health, Growth, Food and Water HUD that follows the active dinosaur. |
| **Quick Bar** | Top-centred, click-through HUD for selected Health, Food, Water, Growth, Prime ETA, session time and server information. |
| **Prime Tracker** | Track Sanctuary, Migration, Mass Migration and Patrol visits and estimate growth ETA. |
| **Dinosaur Life Memory** | Track a dinosaur life across sessions with active playtime, last-known state/location, crash-safe recovery and history. |
| **Party** | Share live positions, trails, markers, shared pins and selected Survival Vitals with your group. |
| **Companion Accounts & Friends** | Separate Account and Friends pages, optional username-based accounts, account recovery, automatic friend updates, same-server grouping and privacy-controlled live map markers. |
| **Messages** | Direct and group conversations, shared chat channels, reactions and message reporting when available to your account. |
| **Community Features** | Beta programme applications, username reports, private privacy enquiries and downloadable account-data exports. |
| **Second Screen** | Use Map, Dinosaur and Party views on a phone or tablet over your local Wi-Fi/LAN. |
| **Bug Reports** | Private in-app reports with acknowledgements, developer replies and tester follow-ups. |
| **Languages & Appearance** | Multiple interface languages and configurable UI accent colour. |

> [!NOTE]
> **Some dinosaur information may update with a noticeable delay.** Features such as Survival Vitals and the Quick Bar depend on when The Isle writes fresh local character data, so Health, Growth, Food, Water and related values may not change instantly in Companion.

## Screenshots

> [!NOTE]
> The screenshots below show an earlier interface. v0.9.20.59 reorganises the sidebar and page layouts; screenshots will be refreshed separately.

### In-game overlays
[![Evrima Companion map overlay and Survival Vitals](docs/screenshots/evrima-companion-in-game-overlay.png)](docs/screenshots/evrima-companion-in-game-overlay.png)

### Server browser & dinosaur profile
[![Evrima Companion server browser and dinosaur profile](docs/screenshots/evrima-companion-servers.png)](docs/screenshots/evrima-companion-servers.png)

### Map controls
[![Evrima Companion map controls](docs/screenshots/evrima-companion-map.png)](docs/screenshots/evrima-companion-map.png)

## Download & install

**[Download Evrima Companion v0.9.20.40 — Public Tester](https://github.com/PwNz-Noobinator/evrima-companion/releases/tag/v0.9.20.40)**

1. Download `Evrima-Companion-v0.9.20.40-Public-Tester.zip` from the release Assets.
2. Before extracting, right-click the ZIP → **Properties**. If Windows shows **Unblock**, tick it and click **Apply**.
3. Extract the entire ZIP.
4. Run **`BUILD AND INSTALL EVRIMA COMPANION.cmd`**.
5. Wait for the local build and installation to finish.
6. When Companion opens, go to **Updates → Check for updates** and install the newest Stable version.
7. Confirm you are no longer running v0.9.20.40 before testing.

**Python is not required.** The bootstrap contains its own private build runtime.

### Requirements

- 64-bit Windows
- The Isle: Evrima for game-linked features
- A local network connection for Second Screen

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

OCR is currently **disabled and locked off** in Stable because the current live location and Prime paths no longer depend on it.

See the [changelog](CHANGELOG.md) for version-by-version details.

## Optional telemetry

Telemetry is **off by default**.

If you enable it, it helps us see how Evrima Companion is working on different PCs, which features are being used and where problems may be happening during public testing. That makes it easier to find issues that might otherwise go unnoticed and decide what needs attention.

It does **not** intentionally collect your map location, screenshots, Steam/EOS account, Party messages or personal files. Optional error telemetry is limited to coarse feature/error categories, and v0.9.20.54 avoids treating expected background Party reconnect/network outcomes as application errors. You can use **View exactly what is collected** before enabling telemetry and turn it off at any time.

From v0.9.20.48, telemetry uses a dedicated random per-machine installation UUID that is separate from Party/Friends identity. See [PRIVACY.md](PRIVACY.md) for the full technical details and retention periods.

## Feature guides

- [Live Map & Location Tools](docs/MAP.md)
- [Survival Vitals](docs/SURVIVAL_VITALS.md)
- [Prime Tracker](docs/PRIME_TRACKER.md)
- [Party / Friends](docs/PARTY.md)
- [Messages](docs/MESSAGES.md)
- [Second Screen](docs/SECOND_SCREEN.md)
- [Frequently Asked Questions](docs/FAQ.md)

## Updates

Installed Companion builds use the **Supabase Stable** update channel. Update packages are integrity-checked before installation. Approved Beta testers can receive eligible account-targeted updates; regular users remain on Stable.

The public v0.9.20.40 bootstrap predates newer required-update behaviour, so its first update may appear as a normal update rather than blocking use. **Accept the update to the newest Stable version.** Once on a newer Stable build, the current updater behaviour applies.

## Reporting problems

If Companion opens, use the built-in **Report Bug** page whenever possible. It creates a private project report and gives you a `BUG-XXXXXXXX` reference for replies and follow-up.

If the app cannot open or the bootstrap itself fails, see [Support](docs/SUPPORT.md).

Feature ideas can be posted through GitHub Discussions. Keep security-sensitive information, private diagnostics, passwords and tokens out of public issues or discussions.

## Windows security

Current tester builds are not yet signed with the project's future trusted code-signing certificate. SmartScreen or Smart App Control may therefore warn or block the software depending on the Windows configuration.

Using **Unblock** on the downloaded ZIP does not disable Windows security protections. Do not disable Defender, SmartScreen or Smart App Control solely to run Companion. See [Tester build guide](docs/TESTER_BUILD.md).

## Project information

- [Public testing changelog](CHANGELOG.md)
- [Tester build guide](docs/TESTER_BUILD.md)
- [Support](docs/SUPPORT.md)
- [Privacy](PRIVACY.md)
- [Security](SECURITY.md)
- [Third-party notices](docs/THIRD_PARTY_NOTICES.md)
- [Licence](LICENSE)

Evrima Companion is proprietary freeware for personal, non-commercial use under the repository [LICENSE](LICENSE). Third-party components retain their own licences and terms.

Evrima Companion is an unofficial fan-made utility and is **not affiliated with, sponsored by or endorsed by Afterthought LLC or the developers/publishers of The Isle**.
