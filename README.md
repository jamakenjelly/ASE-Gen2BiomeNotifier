# ASE-Gen2BiomeNotifier

Announces which resource (Ambergris, Crystal, Sulfur, Element Shards, Obsidian, Oil, Element Dust, Black Pearls) is currently available from Genesis Part 2's Space biome asteroids, with its map location, whenever a new one appears.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
- Watches Genesis Part 2's Space biome for the new asteroid rocks that spawn around 1:30 AM in-game each day.
- Announces which resource they carry (Ambergris, Crystal, Sulfur, Element Shards, Obsidian, Oil, Element Dust or Black Pearls) and what can be farmed from them, as a notification or chat (`NotificationType`, `Message`).
- Scans fast only near the spawn time (`SpawnWindowStartHour`/`EndHour`, `ScanIntervalSeconds`) and slowly the rest of the day (`IdleScanIntervalSeconds`).
- Players joining later are told what's currently active (`AnnounceOnJoin`, `JoinDelaySeconds`).
- Names, colours and farmable lists per resource are in `Resources`.
## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/Gen2BiomeNotifier/` and run `plugins.load Gen2BiomeNotifier` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
