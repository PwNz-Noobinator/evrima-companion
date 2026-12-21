# Evrima Companion FAQ

[Back to main README](../README.md)

## What is Evrima Companion?

**Evrima Companion** is an unofficial Windows companion app for **The Isle: Evrima**. It combines a server browser, live map tools, Survival Vitals, Prime Tracker, growth ETA estimates, a Dinosaur Guide, Party/Friends tracking, Messages, dinosaur profiles and a phone/tablet Second Screen.

It is a fan-made project and is not affiliated with, sponsored by or endorsed by Afterthought LLC or the developers/publishers of The Isle.

## Is Evrima Companion free?

Yes. Evrima Companion is proprietary freeware for personal, non-commercial use.

## Does Evrima Companion have a live map?

Yes. Companion integrates a desktop Vulnona map overlay and can feed it the current live Asset Location. Manual coordinates remain available as a fallback. The current Stable location path does **not** depend on OCR. From v0.9.20.66, optional enhanced tracking uses fresh local movement data. The experimental offline survey map is not included in this version.

## How do I enable automatic enhanced tracking?

Open **Map & overlays → Map controls** and select **Enable automatic tracking**. Review the one-time notice, and prepare the setting with The Isle closed. It is remembered for later sessions, so you can normally launch the game or Companion first. Tracking clears when you disconnect. To remove the persistent logging setting, choose **Disable / restore** and close The Isle if requested. If the game rewrites the setting while Companion is closed, open Companion with the game closed once. See [Live Map & Location Tools](MAP.md) for details.

## Does Evrima Companion track dinosaur growth?

Yes. **Survival Vitals** can read the active dinosaur's Growth, Health, Food and Water from Evrima's local character data when available. **Prime Tracker** observes growth changes over time and can estimate growth ETA.

## Why do Survival Vitals or the Quick Bar sometimes update late?

Companion reads dinosaur information from The Isle's local character data. The game does not always write fresh values immediately, so Health, Growth, Food, Water and related information can sometimes update with a noticeable delay.

Companion can only refresh those values after The Isle has written newer data; the delay is therefore not always something Companion can remove.

## What is the Dinosaur Guide?

The **Dinosaur Guide** provides quick-reference information for the current playable roster, including diet, growth information and useful species details. It includes an offline reference snapshot, can refresh cached reference information, and can automatically follow the dinosaur Companion currently detects.

## What is Prime Tracker?

Prime Tracker follows Prime-related progress during the current dinosaur life. It can automatically detect visits to known **Sanctuary, Migration, Mass Migration and Patrol Zone** locations using the same live coordinates as the map. Migration, mass migration and patrol tracking may be inaccurate until matching Vulnona map data is available for the latest game update.

## Does Evrima Companion work with friends?

Yes. **Party / Friends** lets players join a Party code and optionally share live map positions, individual trails, markers, shared pins and selected Survival Vitals data. It also supports navigation to Party members, optional separation warnings and persistent Party state across Companion restarts until the player deliberately leaves or disbands.

## Can I message friends in Companion?

The **Messages** page in v0.9.20.65 provides direct and group conversations, and shared channels when enabled for your account. An accepted Companion friendship is required to start a direct conversation; the recipient must have registered a chat device. The chat service is separate from optional telemetry. See [Messages](MESSAGES.md) for controls and privacy details.

## Do I need a Companion account?

No. From v0.9.20.58, creating an account is optional. You can register with a username and password without providing a personal email address. The first-launch prompt also offers **Skip for now**.

## How do the new online Friends features work?

Use **Friends** to find players by their full Companion username, send or accept friend requests, remove friends and block players. Friends can see your online status, server or dinosaur only when you choose to share that information. **Invisible Mode** is available, and all sharing is off by default.

The new Friends system is separate from the existing Party code feature, which continues to offer optional shared map positions, trails and vitals.

## What if I forget my Companion account password?

Open **Account → Recover account** and use the four recovery words shown when you created your account. A unique username is sufficient; if your name is shared, enter the full username with its four-digit tag. If developer-assisted recovery is needed, contact the developer privately. An issued six-character code is single-use and expires after 30 minutes. Save the new recovery words after a successful recovery. Never share passwords or recovery words.

## How do I request my account data?

Sign in and open **Privacy & Data** to submit a data access enquiry. Once the developer has prepared an export, use **Download account data** in the same account within 30 days. Additional records or redactions may require manual review.

## Can I use it on my phone or tablet?

The Companion itself runs on Windows, but **Second Screen** runs in a normal browser over the same local Wi-Fi/LAN. It provides dedicated **Map, Dinosaur and Party** views, including live dinosaur information, Party positions, saved/shared pins and navigation controls.

## Does Evrima Companion need OCR?

No. OCR is currently **disabled and locked off** in Stable. Current map-location and Prime functionality uses the working non-OCR live location path.

## Why does Companion ask about telemetry?

Telemetry is optional and **off by default**. If you enable it, it helps us see how Companion is working on different PCs, which features are being used and where problems may be happening during public testing.

It does **not** intentionally collect your map location, screenshots, Steam/EOS account, Party messages or personal files. Optional error telemetry uses coarse feature/error categories rather than detailed user content, and v0.9.20.54 avoids treating expected background Party reconnect/network outcomes as application errors.

You can use **View exactly what is collected** before enabling telemetry and turn it off again at any time. When uninstalling, users with existing telemetry can choose whether to keep the technical usage history or request its deletion.

See [PRIVACY.md](../PRIVACY.md) for the full details.

## Does Evrima Companion need Python installed?

No. The temporary public tester/bootstrap package contains its own private build runtime for the initial local build. It does not require a separate Python installation or add Python to the user's Windows PATH.

## Where do I download Evrima Companion?

Use the official [GitHub Releases](https://github.com/PwNz-Noobinator/evrima-companion/releases) page. The current public GitHub package is the **v0.9.20.40 bootstrap**.

After the first launch, go to **Updates → Check for updates** and install the newest Stable version before testing. The current Stable version is **v0.9.20.66**.

## What changed in v0.9.20.66?

**v0.9.20.66 is available through Companion's built-in Stable update channel.**

- Added optional **Enhanced Location Tracking**. Enable it once in **Map & overlays → Map controls**; the preference is remembered between sessions. After initial setup, Companion can attach to an already-running game.
- Uses fresh own-player movement data from the local game log in confirmed Gateway sessions, including official, unofficial and private servers where compatible logging is available. The existing Vulnona map, Prime Tracker and enabled location-sharing features receive the same calibrated position.
- Fixed map and Quick Bar lifecycle: clear live tracking on disconnect and hide automatic overlays when the game closes. Manual map use remains available.
- Logging remains enabled between sessions. **Disable / restore** removes the Companion-owned setting once the game is closed. Update and uninstall flows protect the configuration and its verified backup.
- Removed the experimental offline survey map from the release; the existing Vulnona map remains the live map.

**Notes:** Enhanced tracking is opt-in and does not require OCR. Verbose game logs can grow and may affect performance. If The Isle rewrites the configuration while Companion is closed, open Companion with the game closed once to prepare logging again. Standard tracking remains available if enhanced samples are unavailable. Public-server developer approval has not been established. Prime-zone accuracy still depends on matching Vulnona zone data.

## What changed in v0.9.20.65?

This release updates Companion for The Isle: Evrima **0.22.198**, adds the Messages interface and makes background refreshes more efficient.

- Added **Baryonyx** to the playable roster and Dinosaur Guide. Unverified species statistics are shown as unknown.
- Updated Prime Tracker's guidance for adulthood at 75% growth, full growth at 100%, entombing, the fourth Prime mutation and post-growth aging. Aging guidance is an estimate, not a live age or Prime-status measurement.
- Introduced an experimental offline survey map in v0.9.20.65; it is no longer included from v0.9.20.66.
- Added a **Messages** page with direct and group conversations, available shared chat channels, replies, edits, reactions, typing indicators, read receipts and message reporting. Messaging requires sign-in and is subject to service availability and account eligibility.
- Improved conversation reopening with protected local direct/group history, faster local reaction feedback and background synchronisation. The chat service remains authoritative.
- Reduced unnecessary background network requests for account, Friends, update, announcement and bug-report refreshes while retaining automatic updates and privacy controls.

**Prime Tracker notice:** Migration, mass migration and patrol tracking may still be inaccurate until matching Vulnona zone data is available. Live location tracking, Survival Vitals and growth estimates remain subject to the existing local-data limitations.

Approved Beta testers can receive eligible private updates. The existing Friends, Party and map-sharing features remain available.

## What changed in v0.9.20.64?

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

## What changed in v0.9.20.63?

Background account and update checks, worker cleanup and shutdown handling were improved to address unexpected crashes.

## What changed in v0.9.20.60?

v0.9.20.60 improves notifications and the Friends system. Notification boxes expand to fit their text; friend online notifications now appear for accepted friends who share online presence; and incoming friend requests update without needing to press **Refresh**. At the time of v0.9.20.60, signed-in Companion checked Friends status approximately every 15 seconds; v0.9.20.65 reduces background polling.

Accepted friends playing on the same server are grouped automatically under **Map & overlays → Party & phone**. This does not require a Party code. To see each other's live map markers, **both players must enable server sharing and live map-position sharing** in Friends, and neither may be Invisible. Map sharing is **off by default**, and only recent, verified live-game coordinates are eligible. The existing manual Party system remains separate.

## How do I enable automatic friend map markers?

Sign in to Companion, open **Friends**, and enable **Share current server with accepted friends** and **Share live map position with accepted friends on my server**. Each friend must enable the same options and turn off Invisible Mode. You must both be playing on the same server. The shared marker appears on the desktop and Second Screen map when a fresh, verified location is available.

Being friends or sharing online status alone does **not** enable map-position sharing.

## What changed in v0.9.20.59?

v0.9.20.59 redesigns the Companion's layout. **Servers**, **Map & overlays**, and **Updates** remain easy to reach, while the sidebar now groups other features into expandable **Dinosaur**, **Social**, and **Settings & help** menus.

Inside **Map & overlays**, the controls are separated into **Map controls**, **HUD & vitals**, **Party & phone**, and **Waypoints** tabs. **Settings** has its own General, Hotkeys, Dinosaur, Maintenance, and Telemetry & privacy tabs. Dinosaur Guide, Dinosaur Life, Prime Tracker, server profiles, account features and bug reports also have cleaner layouts.

The redesign keeps the existing visual theme and Companion functionality. Existing settings and optional telemetry choices are preserved.

## What changed in v0.9.20.58?

v0.9.20.58 adds optional Companion accounts, an online friends system, privacy-controlled presence sharing, beta applications, username reports and private privacy enquiries. The Quick Bar now sits at the top centre of the primary display and passes mouse clicks through to the game.

The Horde Testing and Oviraptor support added in v0.9.20.57 remains available.

## Why is the GitHub download older than Stable?

The GitHub v0.9.20.40 package is the temporary bootstrap/build kit. Normal application updates are delivered through Companion after installation, so the large bootstrap ZIP does not need to be rebuilt for every Stable release.

## Is Evrima Companion digitally signed?

Not yet. The current public testing route is temporary while trusted code signing for the intended normal Windows installer is being prepared. Do not disable Microsoft Defender, SmartScreen or Smart App Control solely to run Companion.

See [TESTER_BUILD.md](TESTER_BUILD.md) for details.

## How do I report a bug?

If Companion opens, use the built-in **Report Bug** page. Successful reports receive a `BUG-XXXXXXXX` reference and support developer replies and tester follow-ups.

If Companion cannot start or the temporary build kit fails before the app opens, see [SUPPORT.md](SUPPORT.md).

## Where can I see recent changes?

See the [public testing changelog](../CHANGELOG.md).
