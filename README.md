# Pikmin: The Last 100 Days

A custom OpenNectar campaign concept.

## Premise
You are a stranded captain whose one-way escape pod has crash-landed. A strange leaf-virus has covered your face in foliage. You have 100 days to recover missing ship components, build working thrusters, and escape before the infection takes hold.

## Pikmin palette
- **Orange** — red-role strength and fire resistance, recolored orange.
- **Cyan** — blue-role water capability, recolored cyan.
- **White** — yellow-role utility, recolored white.

## Repository layout
- `campaign.json` — campaign metadata and progression.
- `zones/impact_site/map.json` — first-zone layout and objectives.
- `models/README.md` — character model asset plan.
- `docs/BUILD_STATUS.md` — implementation and test status.

## Compatibility note
This is the initial source scaffold. The campaign and map JSON still need validation against the exact OpenNectar build. Character source meshes must be fitted, rigged, and exported through OpenNectar Model Maker before they can be called native game assets.

## Development goal
Build in playable slices: landing zone, Pikmin discovery, ship-part collection, thruster construction, and the final escape sequence.
