# Rewined Train — Cooperative Voxel Survival on Rails *(Private Repository)*

A cooperative survival game built in **Unity 6 (URP / C#)** where players travel through **15 hostile biomes** by rail, loot ruins, fight waves, and battle biome bosses.

*(UI widgets and interior lighting are still a work in progress — only clean, widget-free in-game renders are shown below.)*

## In-Game Scenes & Voxel Locomotive

![Rewined Train Crossing Snow Viaduct](linkedin/04_snow_biome_train.png)

![Rewined Train Snowy Valley Grove](linkedin/04_snow_valley_grove.png)

![Rewined Train 4-Angle Voxel Locomotive](linkedin/04_voxel_locomotive_4views.png)

## Technical Highlights

- **VoxelForge engine:** greedy-meshing pipeline generating **396 environment prefabs (`11.65M` fine voxels)** across **15 canonical biomes**
- **4 rigged biome bosses:** Barkmother, Drownking, Miremother, and Nightmaw with weakpoint rules & phase transitions
- **Weapon Engine 2.0:** persistent per-slot runtime state across equips/swaps + in-world workbench
- **Audio Studio:** 21 kits, **213 SFX, 631 deterministic clips**, adaptive biome & boss scores
- **Multiplayer & QA:** Unity Netcode for GameObjects foundation + **304+ EditMode tests**

[← Back to Profile Overview](README.md)
