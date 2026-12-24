# Pikmin: The Last 100 Days

A custom OpenNectar Pikmin 1 campaign built around a 100-day escape mission.

## Campaign
- **Impact Site:** start with 10 Red-role Pikmin (the intended Orange recolour) and recover ship parts uf01, uf02, and uf03. The first three parts are the campaign gate for Shallow Basin and are the story's thruster assembly milestone.
- **Shallow Basin:** find the Blue Onion and recover uf04, uf05, and uf06.
- **High Falls:** unlock on Day 20 after finding the Blue Onion. Find the Yellow Onion and recover the final elevated parts, uf07, uf08, and uf09.
- **Ending:** recover all nine unique parts and complete the escape before the 100-day limit.

Only three campaign zones are used. High Falls combines ideas from the later Pikmin 1 areas; Shallow Basin combines the forest areas. The campaign keeps Pikmin 1's Red/Blue/Yellow gameplay roles. Orange is intended as a Red-slot visual replacement, not a fourth gameplay type.

## Import
The repository contains the campaign source files. To test it, package the root campaign.json and the three zones/ folders as a .nectarpack using the OpenNectar pack importer. No README is required inside the pack.

## Current implementation limits
The campaign manifest and map data define the three-zone progression and nine ship-part placements. The stock campaign format does not itself implement a bespoke thruster-construction minigame or new Pikmin recolour/model assets. Those require engine-supported custom gameplay/model assets and are not claimed as complete in this repository version. Runtime import and Android gameplay still need verification.
