# Build status — campaign source

## Campaign content currently in the repository
- [x] OpenNectar campaign format 1 manifest.
- [x] Exactly three active zones: Impact Site, Shallow Basin, and High Falls.
- [x] Three Solo map format 2 files, one per active zone.
- [x] Nine unique ship-part placements: uf01–uf09, three per map.
- [x] Impact Site begins with the Red gameplay slot and 10 Pikmin; this slot is intended to display Orange Pikmin when a custom recolour is available.
- [x] Shallow Basin unlocks after three recovered parts.
- [x] High Falls unlocks on Day 20 after the Blue Onion is found.
- [x] Nine-part ending and 100-day failure limit in the campaign manifest.
- [x] Removed the obsolete fourth zone folder from the active campaign source.

## Not implemented or verified
- [ ] Actual thruster construction gameplay. The current campaign format only provides map objectives, unlock rules, diary text, and endings; it does not define a construction interaction.
- [ ] Custom infected captain / Olimar .nectarchar model.
- [ ] Orange, Blue, and Yellow custom character model assets/recolours.
- [ ] Rebuilt original Pikmin 1 terrain with accurate geometry, hazards, enemies, and props. Current maps are layout prototypes, not faithful 3D recreations.
- [ ] Runtime import and play test on Android.

Do not treat the campaign as a finished, tested game until the missing gameplay/assets are implemented and an Android runtime test succeeds.
