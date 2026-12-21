# Evrima Companion Public Testing Changelog

This changelog covers player-visible changes made during public testing. Internal development, QA and release-tooling changes are omitted unless they directly affect users.

## v0.9.20.66 — Stable — 21 December 2026

- Added optional **Enhanced Location Tracking**. Enable it once in **Map & overlays → Map controls**; the preference is remembered between sessions. After initial setup, Companion can attach to an already-running game.
- Uses fresh own-player movement data from the local game log in confirmed Gateway sessions, including official, unofficial and private servers where compatible logging is available. The existing Vulnona map, Prime Tracker and enabled location-sharing features receive the same calibrated position.
- Fixed map and Quick Bar lifecycle: clear live tracking on disconnect and hide automatic overlays when the game closes. Manual map use remains available.
- Logging remains enabled between sessions. **Disable / restore** removes the Companion-owned setting once the game is closed. Update and uninstall flows protect the configuration and its verified backup.
- Removed the experimental offline survey map from the release; the existing Vulnona map remains the live map.

**Notes:** Enhanced tracking is opt-in and does not require OCR. Verbose game logs can grow and may affect performance. If The Isle rewrites the configuration while Companion is closed, open Companion with the game closed once to prepare logging again. Standard tracking remains available if enhanced samples are unavailable. Public-server developer approval has not been established. Prime-zone accuracy still depends on matching Vulnona zone data.

## v0.9.20.65 — Stable — 20 December 2026

- Added Baryonyx to the playable roster and Dinosaur Guide for Evrima 0.22.198. Unverified statistics remain unknown.
- Updated Prime Tracker guidance for 75% adulthood, 100% full growth and the updated Prime, entomb and aging rules. Aging estimates are reference-only.
- Added an offline Gateway survey map; the existing live map remains available.
- Added the Messages interface for direct/group conversations and available shared channels, with reactions, replies, edits, typing indicators, read receipts, reporting and moderation notices. Access depends on account eligibility and service availability.
- Added protected local direct/group conversation history for faster reopening and background reconciliation, and responsive reaction feedback.
- Reduced unnecessary background network requests for account, Friends, private updates, announcements and bug-report refreshes, retaining automatic refresh and sharing controls.

**Known limitations:** The survey map is not a complete depiction of roads, buildings or all landmarks. Migration, mass migration and patrol tracking may remain inaccurate until matching Vulnona zone data is available. Messaging requires service access; the release does not make every channel available to every account.

## v0.9.20.64 — Stable — 24 November 2026

- Split account management and Friends into dedicated pages.
- Added automatic account, friend-request and Beta status synchronisation with background refresh fallback.
- Allow sign-in and recovery using a unique display name; shared names require the full username and four-digit tag.
- Improved password recovery with single-use, six-character developer-issued codes, 30-minute expiry, persistent reset notices and new recovery words after successful recovery.
- Added private account-data export downloads under **Privacy & Data**, available for 30 days.
- Improved bug-report reply checks and support for developer announcements.
- Improved same-species respawn detection and dinosaur-life, breadcrumb and Prime-run resets.
- Improved discovery of updated Vulnona Gateway map data and warnings about outdated Prime zone geometry.
- Retained v0.9.20.63 stability fixes.
- Windows executable properties now show the actual Companion version.

**Known limitation:** Migration, mass migration and patrol zone tracking may be inaccurate until updated Vulnona map data is available for the current game version.

## v0.9.20.63 — Stable — 24 November 2026

- Improved background account and update processing, worker cleanup and shutdown handling to address unexpected application crashes.
- Added local crash diagnostics.

## v0.9.20.61 — Stable — 24 November 2026

- Added client-side support for account-targeted Beta update discovery and integrity-checked downloads.
- Added automatic background checks for eligible private update offers, without requiring an app restart or manual refresh.
- Added a **(Beta)** version label for installations received through the Beta channel; Stable builds retain the existing version display.
- Retained the existing Stable update process and shared Friends, Party and map-sharing functionality.
- At the time of this release, Beta distribution required the matching service activation.

## v0.9.20.60 — Stable — 21 November 2026

- Fixed Companion notification boxes not resizing correctly when messages contain more text.
- Fixed a notification timing issue that could cause a newer message to disappear prematurely.
- Fixed missing **friend online** alerts when an accepted friend comes online and has opted to show their presence.
- Updated the **Friends** list to check for incoming friend requests automatically, without having to press **Refresh**.
- Added notifications for incoming friend requests discovered while Companion is running.
- Friends and friend-request information now refresh automatically approximately every **15 seconds** while signed in.
- Added automatic **same-server friend grouping**: accepted friends on the same game server appear under **Map & overlays → Party & phone** without requiring a manual Party code.
- Added optional friend-position markers on the desktop and Second Screen maps, with **explicit, mutual consent**. Both friends must enable server and location sharing, and neither can be in Invisible Mode.
- Location sharing remains **off by default**. Only recent, verified live-game positions are eligible; manually entered, historical or stale coordinates are not shared through the account Friends system.
- Retained the existing manual Party-code system independently of automatic same-server Friends grouping.
- Existing account settings, Companion features and optional technical telemetry preferences remain available.

## v0.9.20.59 — Stable — 20 November 2026

- Redesigned the Companion's interface layout to make its growing set of features easier to navigate while retaining the existing Isle-inspired theme.
- Reorganised the sidebar into expandable **Dinosaur**, **Social**, and **Settings & help** menus, while keeping **Servers**, **Map & overlays**, and **Updates** easy to reach.
- Split **Map & overlays** into **Map controls**, **HUD & vitals**, **Party & phone**, and **Waypoints** tabs.
- Split **Settings** into **General**, **Hotkeys**, **Dinosaur**, **Maintenance**, and **Telemetry & privacy** tabs.
- Reworked the contents of existing pages with clearer headings, improved spacing, more consistent alignment and less unnecessary boxed text.
- Improved the **Server Browser** with better-organised filters and a clearer separation between current dinosaur vitals and saved profile details.
- Improved the **Dinosaur Guide** with better-organised species facts, diet information and characteristics.
- Improved **Dinosaur Life Memory** with clearer life details, growth information, playtime and history.
- Improved **Prime Tracker** with a more readable progress overview, growth estimates, condition information and manual-condition layout.
- Reorganised **Quick Bar** and **Survival Vitals** options so related controls are easier to find and use.
- Improved **Waypoint** management with clearer navigation, sharing, save and delete actions.
- Improved the presentation of **Party**, **Second Screen**, **Companion Accounts & Friends**, and privacy options.
- Refined **Settings**, **Updates**, and **Bug Reports** with more consistent controls, tables and information layouts.
- Preserved existing Companion features, saved settings, account options and optional telemetry preferences.

## v0.9.20.58 — Stable — 19 November 2026

- Added a new **Companion Account System**, allowing players to register with a username and password without needing an email address.
- Added unique four-digit username identifiers, persistent sign-in, account management and display-name changes.
- Added secure account recovery using four randomly generated recovery words.
- Added an optional first-launch account setup window with **Create Account**, **Sign In** and **Skip for now** options.
- Added a new **Friends System** with player search, friend requests, friend lists and the ability to remove or block other players.
- Added optional online presence sharing, allowing friends to see when you're online.
- Added **Invisible Mode** and individual privacy controls for sharing your current server and dinosaur.
- Added an in-app **Beta Programme**, allowing players to apply for beta access and submit feedback once approved.
- Added the ability to report inappropriate usernames directly through Companion.
- Added private privacy enquiries, allowing players to contact the developer and receive replies within the app.
- Added the ability to associate eligible previous bug reports and telemetry records with a Companion account.
- Added account deletion, local technical information viewing and JSON export options.
- Improved the **Quick Bar** so it automatically positions itself at the top centre of the primary display.
- Improved Quick Bar click-through behaviour so mouse input passes through to the game without the HUD taking focus.
- Improved compatibility with **Alt+Tab** when switching between Evrima and other applications.
- Improved account registration and recovery with a minimum password requirement of six characters.
- Fixed an issue where older saved settings could prevent the account creation window from appearing.
- Improved account session restoration and settings persistence between Companion restarts and updates.
- Existing Companion features and settings remain available, and creating an account does not change optional telemetry preferences.

## v0.9.20.57 — Stable — 24 September 2026

- Added compatibility with the current **Horde Testing** branch while retaining normal Stable-branch support.
- Updated current-dinosaur and local character-data detection for Horde Testing so dependent Companion features work correctly.
- Added **Oviraptor** support to playable-dinosaur detection and reference data.
- Updated Horde Testing server-name recognition.

## v0.9.20.56 — Stable — 19 September 2026

- Fixed breadcrumb trails clearing during ordinary coordinate updates within the same dinosaur life.
- Fixed Party/Friends maps so each member's current-position marker remains visible while their shared trail is retained.
- Party trail resets now propagate to connected Party members when a player dies/respawns or changes dinosaur.

## v0.9.20.55 — Stable — 19 September 2026

- Quick Bar can now show live **Health, Food and Water** alongside its existing selectable information.
- Fixed the map sidebar visibility option so hiding the sidebar no longer closes or strands the map.
- Map breadcrumb/trail history now resets when a dinosaur life ends because of death/respawn or a dinosaur change.

## v0.9.20.54 — Stable — 15 September 2026

- Added a **Dinosaur Guide** with quick-reference information for the current playable roster, including diet, growth information and useful species details.
- Added a bundled offline reference snapshot so the Dinosaur Guide remains useful without a live refresh.
- Added reference-data refresh/caching and automatic following of the dinosaur Companion currently detects.
- Added optional Growth/Prime milestone notifications.
- Added optional configurable low Food/Water notifications.
- Improved optional error telemetry so expected background Party reconnect/network outcomes are not reported as application errors.

## v0.9.20.53 — Stable — 11 September 2026

- Expanded Second Screen into Map, Dinosaur and Party tabs for phone/tablet use over the local network.
- Second Screen now shows live dinosaur details including species, growth, Prime ETA, session time, total dinosaur-life playtime, server and last-known information.
- Added phone/tablet controls for navigation and map pins without needing to tab back to the PC.
- Added navigation to Party members with direction and distance.
- Added optional Party separation warnings.
- Added shared Party pins and Party positions to Second Screen.
- Party state can now persist across Companion restarts until the player deliberately leaves or disbands the Party.
- Added privacy-safe optional error telemetry using coarse feature/error categories only.
- Added optional uninstall feedback with a separate uninstall reason record.
- During uninstall, players with existing telemetry can choose to keep their technical usage history or request its deletion. Retained installations are marked inactive rather than appearing as current users.

## v0.9.20.52 — Stable — 9 September 2026

- Added a central hotkey manager with persistent keybinds and duplicate/conflict warnings.
- Added a configurable emergency shortcut to hide or restore Companion overlays.
- Map sidebar, lock state, position and size now persist between sessions.
- Added configurable breadcrumb trails and last-known location recovery until fresh live coordinates are available.
- Added persistent personal map pins.
- Added waypoint navigation with direction and distance to the selected destination.
- Added automatic last-location markers when a tracked dinosaur life ends.
- Added an optional draggable Quick Bar for selected live information such as growth, Prime ETA, session time and server.
- Added sortable Server Browser columns with remembered ascending/descending order while keeping existing search, filters and favourites.

## v0.9.20.51 — Stable — 7 September 2026

- Fixed the main Companion window becoming stuck at maximised size after using the custom maximise control.
- Restore now reliably returns the window to its previous normal size, including after restarting Companion.
- Added automatic recovery for affected v0.9.20.50 installations that had already saved incorrect window dimensions.

## v0.9.20.50 — Stable — 4 September 2026

- Redesigned the main Companion interface around a persistent left-side navigation rail.
- Reduced visual clutter and unnecessary boxed sections across the app.
- Improved spacing, headings, controls and page structure for a more consistent layout.
- Reworked the Map page into clearer behaviour, appearance and position/setup sections.
- Improved the Servers and Dinosaur Profile layouts so they fit correctly at the default window size.
- Reworked waypoint editing to use the available space more effectively.
- Improved the custom title-bar controls and their alignment.
- Moved Support and Uninstall into Settings.
- Reworded technical or developer-oriented interface text into clearer player-facing language.

## v0.9.20.49 — Stable — 4 September 2026

- Added persistent **Dinosaur Life Memory** so a tracked dinosaur can continue across Companion and game sessions.
- Added total active playtime for the current dinosaur plus a separate current-session timer.
- Added **Where was I?** recovery for the last known species, server, growth, vitals and map position.
- Added more reliable new-life detection so normal reconnects do not unnecessarily reset a tracked dinosaur.
- Added a **Dinosaur Life** page with current-life details, archived history and personal statistics.
- Added crash-safe life tracking and optional AFK-aware playtime.
- Added optional local backup and restore for Companion settings and player-created data.
- Improved settings persistence, including automatic reopening of Survival Vitals when previously enabled.

## v0.9.20.48 — Stable — 1 September 2026

- Improved telemetry installation identity so different PCs remain separate and updates retain continuity more reliably.
- Kept telemetry identity separate from Party/Friends identity.
- Added safer upgrade handling for existing telemetry installations.
- Added release-package safeguards to prevent local identity or settings data from being included in public builds.

## v0.9.20.47 — Stable — 28 August 2026

- Disabled OCR in Stable while the current non-OCR live location system is in use.
- Fixed Party connection status so disconnected sessions no longer remain incorrectly shown as connected.
- Expanded built-in bug reports with Survival Vitals and Prime Tracker diagnostic information while excluding map coordinates.

## v0.9.20.46 — Stable — 28 August 2026

- Improved Prime zone recognition for different zone shapes and route layouts.
- Survival Vitals and Party now show ETA to 75% growth while below 75%, then switch automatically to full-growth ETA.

## v0.9.20.45 — Stable — 28 August 2026

- Connected Prime Tracker directly to the live non-OCR location system.
- Manual map-coordinate changes no longer count toward Prime progress.

## v0.9.20.44 — Stable — 28 August 2026

- Fixed stale Growth and Prime ETA values remaining on Dinosaur Profiles after a dinosaur had died or left.
- Improved active-dinosaur detection so old character data is not mistaken for the current dinosaur.
- Prime progress now handles dinosaur-life changes more reliably while preserving valid progress across ordinary reconnects and restarts.

## v0.9.20.43 — Stable — 28 August 2026

- The desktop map can remain open after The Isle closes.
- Added optional full-growth Prime ETA to Survival Vitals, Party and Dinosaur Profiles.
- Added startup notifications for available Stable updates, including a **Not now** option for non-required updates.
- Improved telemetry consent persistence so normal updates do not repeatedly ask for permission.
- Added optional privacy-minimised feature-use telemetry for major Companion features.
- Resolved or closed built-in bug reports are now read-only.
- Improved emergency rollback handling for safer update recovery.

## v0.9.20.42 — Development Candidate — 27 August 2026

This development candidate introduced the main systems later published and refined in the v0.9.20.43+ Stable releases.

- Added **Prime Tracker** for the current dinosaur life.
- Added automatic tracking for Sanctuary, Migration, Mass Migration and Patrol Zone visits using live map coordinates.
- Added persistent Prime progress and growth-rate-based ETA estimates.
- Added brief Prime progress notifications.
- Added live Prime-zone data refresh with a bundled Gateway fallback.
- Added optional technical telemetry, disabled by default, with a clear consent screen and payload viewer.
- Added **My reports & replies** for private in-app bug-report conversations.
- Added support for future required updates when a release is marked mandatory.

## v0.9.20.40 — 25 August 2026

- Added persistent **Lock / Unlock** controls to Survival Vitals.
- Survival Vitals now remembers its position, size and lock state between sessions.
- Added user resizing while unlocked.
- Added **Refresh** and **Close** controls with reopen support from Companion.
- Improved Survival Vitals reliability when game data is temporarily unavailable.

## v0.9.20.39 — 25 August 2026

- Redesigned Survival Vitals as a compact HUD with clearer Health, Growth, Food and Water information.
- Added click-through behaviour while locked and dragging while unlocked.
- Improved automatic game-resolution handling for the location system used at the time.
- Reduced unnecessary background work and improved live HUD updating.
- Improved overlay session cleanup and diagnostics.

## v0.9.20.38 — 25 August 2026

- Added **Survival Vitals**.
- Added automatic Health, Growth, Food and Water monitoring from Evrima's local character data.
- Added a compact standalone vitals window.
- Added automatic active dinosaur/server detection.
- Added solo use with optional Party/Friends vitals sharing.
- Corrected the Dinosaur Profile health value.

## v0.9.20.36 — 24 August 2026

- The desktop map can now be closed without closing Evrima Companion.
- After closing the map manually, Companion no longer immediately reopens it during the same game session.

## v0.9.20.35 — 24 August 2026

- Improved update discovery across the available Companion update sources.
- Added integrity checks for supported update downloads.
- Expanded licence, privacy, Credits and third-party documentation.
- Simplified the update download progress display.

## Current distribution

GitHub currently provides the initial **v0.9.20.40 public tester/bootstrap** package. Once Companion is installed, normal Stable updates are delivered through the built-in update system.

The long-term distribution target remains a normal prebuilt Windows installer signed with a trusted code-signing certificate.
