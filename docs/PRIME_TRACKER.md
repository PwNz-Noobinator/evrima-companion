# Evrima Companion Prime Tracker

[Back to main README](../README.md)

Prime Tracker is Evrima Companion's growth and objective tracker for **The Isle: Evrima**. It uses the same live Gateway location path used by Companion's map tools to follow Prime-related zone visits for the dinosaur life you are currently playing.

In v0.9.20.59 and later, expand **Dinosaur** in the Companion sidebar and select **Prime Tracker**. Its progress, growth estimates, condition table and manual-condition options are presented in a clearer layout.

## What Prime Tracker tracks

Prime Tracker can automatically record visits to known:

- Sanctuary locations
- Migration zones
- Mass Migration zones
- Patrol Zones

The tracker checks movement between consecutive location samples rather than looking only at a single point. This helps detect a zone that was crossed between two readings. From v0.9.20.66, enabling [Enhanced Location Tracking](MAP.md) provides fresh movement samples through this same location path; more frequent samples can help capture zone crossings but cannot correct outdated zone boundaries.

Zone geometry is refreshed from VulnonaMAP when available, with a bundled Gateway snapshot used as a fallback. From v0.9.20.64, Companion discovers the provider's advertised Gateway map version and warns when older geometry is used.

> [!IMPORTANT]
> Migration, mass migration and patrol tracking may be inaccurate after the latest Evrima update until matching Vulnona map data is available. Live location and growth estimates do not depend on those zone boundaries.
 Detection supports circles, closed polygons and open/path-style shapes with tolerance around their boundaries.

## Growth ETA

Prime Tracker measures observed growth change over time and can estimate:

- ETA to 75% growth
- ETA to 100% growth

In Survival Vitals and Party vitals, the displayed estimate is staged: while the dinosaur is below 75% growth, Companion shows the ETA to 75%. Once 75% is reached, it switches to full-growth ETA.

Dinosaur Profiles can show full-growth ETA when enough growth data is available.

These are estimates based on observed growth rate, not guaranteed game timers. Diet, buffs, game updates, server rules or other gameplay factors can change actual growth speed.

## Full growth and aging — Evrima 0.22.198

Companion now displays reference guidance for the updated growth rules: adulthood and the Prime eligibility cutoff at 75%, and full growth at 100%. Entombing and the fourth mutation for eligible Prime dinosaurs become available at full growth. Prime adults hold their full-grown stats for 30% of the default growth duration, then decay over 35%; standard adults hold for 25% and decay over 25%. Infertility begins after full decay. Where default growth duration is available, Companion displays estimated aging windows. These are reference estimates, not detection of actual age or Prime status.

## Per-life tracking

Prime progress is tied to the current dinosaur life. Companion can preserve the run across normal application restarts, while lifecycle handling prevents a dead or departed dinosaur from remaining as the active Prime run.

A manual **Reset current Prime run** control remains available as a fallback.

## Does Prime Tracker require OCR?

No. Current Prime tracking uses Companion's non-OCR live Asset Location path. OCR is presently disabled and locked off in Stable while its recovery implementation remains in development.

## Privacy

Prime diagnostics used by the built-in bug reporter expose technical tracker state such as whether a run is active, zone catalogue counts and catalogue source. Prime diagnostic snapshots are designed not to add the player's actual map coordinates.

## Related guides

- [Survival Vitals](SURVIVAL_VITALS.md)
- [Live Map & Location Tools](MAP.md)
- [Party / Friends](PARTY.md)
- [Second Screen](SECOND_SCREEN.md)
- [FAQ](FAQ.md)

Evrima Companion is an unofficial fan-made project and is not affiliated with, sponsored by or endorsed by Afterthought LLC or the developers/publishers of The Isle.
