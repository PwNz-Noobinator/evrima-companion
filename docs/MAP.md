# Evrima Companion Live Map & Location Tools

[Back to main README](../README.md)

Evrima Companion includes desktop map and live-location tools for **The Isle: Evrima**, built around the Vulnona Gateway map.

From v0.9.20.59, open **Map & overlays** from the sidebar. Its **Map controls**, **HUD & vitals**, **Party & phone**, and **Waypoints** tabs keep map configuration, overlay settings, sharing and saved destinations in separate sections.

## Live map location

Companion can take the player's live Asset Location and hand it directly to the map without relying on OCR. The same verified location path is also used by Prime Tracker so map movement and Prime-zone detection stay in sync.

Manual coordinates and standard tracking remain available as fallbacks.

## Enhanced Location Tracking — v0.9.20.66

1. Open **Map & overlays → Map controls** and find **Enhanced Location Tracking**.
2. Choose **Enable automatic tracking** and review the one-time logging notice. If The Isle is already open and logging has not been prepared, the Companion will prepare it after the game closes.
3. Once configured, open The Isle and Companion in either order. Fresh movements in confirmed official, unofficial or private Gateway sessions update the existing Vulnona marker, Prime Tracker and enabled sharing features.
4. To stop, choose **Disable / restore** and close The Isle to allow configuration restoration if necessary.

The setting remains active between gaming sessions and can create larger local game logs. If The Isle rewrites its configuration while the Companion is closed, open Companion once with the game closed to prepare tracking again. Standard tracking remains available if no fresh enhanced data is received; developer approval for public-server use has not been established.

## Desktop map overlay

The desktop map supports:

- live location updates
- manual coordinate entry
- saved waypoints
- marker customisation
- opacity controls
- size and position controls
- lock/unlock behaviour
- reopening the map after it is closed

Automatically opened overlays hide when the game exits. Enhanced live positions are cleared on disconnect; the quick bar and automatic map are shown only when live gameplay is detected. Manual map exploration remains available.

## Vulnona Gateway branch

Companion targets the current supported Gateway map branch and checks the map runtime state when opening or handing off locations. Prime Tracker can also refresh its known zone geometry from VulnonaMAP data.

## OCR status

OCR remains implemented as a development fallback, but it is currently **disabled and locked off** in Stable. Companion's working live location path no longer depends on OCR, so map location updates and Prime tracking can function without it.

## Party and Friends markers

With a manually joined Party, the map can show group members' shared positions, individual trails and marker choices.

From v0.9.20.60, accepted **account Friends** on the same server can also appear automatically. Both friends must enable **server sharing** and **live map-position sharing**, and neither can be Invisible, before markers are shown. These options are in **Account & Friends** and are **off by default**. Only recent verified live positions are eligible, not manual or old locations.

Automatic account Friends grouping is separate from Party-code membership.

## Second Screen

The same Companion location state can be sent to the local-network Second Screen map on a phone or tablet. The phone map can be used with the desktop overlay open or independently of it.

## Related guides

- [Prime Tracker](PRIME_TRACKER.md)
- [Party / Friends](PARTY.md)
- [Second Screen](SECOND_SCREEN.md)
- [Survival Vitals](SURVIVAL_VITALS.md)
- [FAQ](FAQ.md)

Evrima Companion is an unofficial fan-made project and is not affiliated with, sponsored by or endorsed by Afterthought LLC or the developers/publishers of The Isle.
