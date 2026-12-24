# Pikmin: The Last 100 Days

A custom OpenNectar Pikmin 1 campaign.

## Download and import
The current test build is named `Pikmin_The_Last_100_Days.nectarpack`. In the OpenNectar launcher for **Pikmin 1**, open **Content → Import** and select the downloaded `.nectarpack` file using Android's file picker. The campaign should then appear in the Campaigns list.

## Campaign progression
1. **Escape Pod Clearing** — start with 10 Orange Pikmin (the Orange custom model uses the Red Pikmin gameplay slot) and recover two components to assemble the first thruster.
2. **Shallow Basin** — unlock after the first two components; discover the Blue Onion and recover the third component.
3. **High Falls** — unlock from day 20 once the Blue Onion has been found. Discover the Yellow Onion; Yellow Pikmin are intended to reach the high-up ship components. Recover the final two components.

The campaign keeps the original Pikmin 1 roles: Orange is a visual replacement for Red, alongside Blue and Yellow. It does not add a fourth gameplay Pikmin type.

## Files
- `campaign.json` — OpenNectar campaign format 1 manifest.
- `zones/<zone>/map.json` — OpenNectar map format 2, Solo maps.

## Validation notes
The campaign manifest and map JSON files are checked for valid JSON and consistent zone/part references. The OpenNectar runtime has not been launched here; confirm the new High Falls zone and its elevated-part gameplay in your Android build.
