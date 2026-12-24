# Pikmin: The Last 100 Days

A custom OpenNectar Pikmin 1 campaign.

## Download and import
The current test build is named `Pikmin_The_Last_100_Days.nectarpack` and is supplied as a direct download in the project handoff. In the OpenNectar launcher for **Pikmin 1**, open **Content → Import** and select the downloaded `.nectarpack` file using Android's file picker. The campaign should then appear in the Campaigns list.

## Campaign
Your one-way escape pod has crash-landed. A leaf-virus is spreading across the captain's face, and you have 100 days to recover five ship components and escape.

Three zones:
1. Escape Pod Clearing — start with 10 Red Pikmin; recover two components.
2. Shallow Basin — unlock after two components; discover the Blue Onion and recover another component.
3. Root Hollow — unlock after three components and the Blue Onion; discover the Yellow Onion and recover the final two components.

The campaign uses OpenNectar's standard Pikmin colours in this first importable build. Orange/Cyan/White custom recolours and the leaf-covered captain are not included as native character files yet.

## Files
- `campaign.json` — OpenNectar campaign format 1 manifest.
- `zones/<zone>/map.json` — OpenNectar map format 2, Solo maps.

## Validation
The pack was checked for valid JSON, required campaign/map structure, all referenced zone map files, five unique ship-part IDs, valid zone unlock references, and ZIP structure. The OpenNectar runtime has not been launched here; final confirmation is the import test on your installed Android build.
