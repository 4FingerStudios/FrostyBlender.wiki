Things we've found in the Plants vs. Zombies game files while building and using FrostyBlender. Everything here comes straight from the games' own data (level files, string tables, shaders), read with the tool's importer and **Explorer**.

Found something? See [Add your own finding](#add-your-own-finding) at the bottom.

---

## Maps hidden inside other maps

Garden Warfare 1 ships only 10 level files, but it has more maps than that. Some level files hold two maps at once. The level's description lists them (`Variants`), and each part of the level says which game modes load it (`Coop0`, `TeamDeathMatch1`, …: the last digit picks the map).

| Level file | Map 0 | Map 1 |
|---|---|---|
| `Level_COOP_Coastal` | Sharkbite Shores (`ID_M_FISHING_VILLAGE`) | Port Scallywag (`ID_M_PIRATE_MUSEUM`) |
| `Level_COOP_Mainstreet` | Garden Center (`ID_M_GARDEN_CENTRE`) | Chomp Town (`ID_H_MAINSTREET_RESTAURANTS`) |
| `Level_COOP_Suburbia` | Suburban Flats (`ID_M_SUBURBIA`) | Zomboss Estate (`ID_M_ZOMBOSS_MANSION`) |

In `Level_COOP_Suburbia`, the two maps are the sub-worlds `Stage1_Suburbia` and `Stage2_ZombossMansion`. Every mode has a copy for each one (`TeamDeathMatch_Suburbia` / `TeamDeathMatch_Mansion`, `GnomeBomb_…`, `Survival_…`).

Night versions work the same way: a `TOD` switch with `Day` and `Night` options, and the lighting and ambience sub-worlds are tagged with one or the other.

## Internal names vs. the names you know

The file names often have nothing to do with the map's real name. The real names come from each level's description and the game's English text.

**Garden Warfare 1**

| Level file | In-game name |
|---|---|
| `Level_Suburbia2` | Main Street |
| `Level_SuburbiaC` | Wall-nut Hills |
| `Rush_Coastal_001` | Driftwood Shores |
| `Rush_Desert_001` | Cactus Canyon (`ID_M_PALMS`) |
| `Level_COOP_Palms` | Crash Course (`ID_M_PALMS_COOP`) |
| `Level_COOP_Desert` | Jewel Junction |

`Level_SuburbiaC`'s own description says **Suburban Flats** (`ID_M_SUBURBIA`), but the map is Wall-nut Hills. Its real title is the separate string `ID_M_SUBURBIA_C`, and Main Street's is `ID_M_SUBURBIA_2`.

**Garden Warfare 2**

| Level file | In-game name |
|---|---|
| `level_coop_asia` | Zen Peak |
| `level_coop_dino` | Boney Island |
| `level_coop_egypt` | Sandy Sands |
| `level_coop_rome` | Colizeum |
| `level_coop_snow` | Frosty Creek |
| `level_coop_space` | Lunar Landing |
| `level_coop_timepark` | Time Park |
| `level_coop_zombossfactory` | Z-Tech Factory |
| `level_coop_brainstreet` | Aqua Center (its title ID is `ID_M_COOP_GARDEN_CENTER_TITLE`) |
| `level_coop_zomburbia` | Frontline Flats (`ID_M_CU5_COOP_ZOMBURBIA_TITLE`) |
| `level_coop_infinityplane` | Gnomiverse XL (its only mode is `CatsVsDinos0`) |
| `level_endless_timevoid` | The Gnomiverse |
| `level_herb_brainstreet` | Zombopolis |
| `level_herb_space` | Moon Base Z |
| `level_herb_zomburbia` | Zomburbia |
| `level_rush_snow` | Great White North |
| `level_rush_suburbia` | Wall-nut Hills |
| `level_rush_themepark` | Seeds of Time |
| `level_hub_gnomeunderworld` | Trials of Gnomus (title ID `ID_CU4_TRIALSOFETERNITY`) |
| `level_fe_hub` | Backyard Battleground |

The `CU` IDs (`CU4`, `CU5`, `CU10`) match the game's content updates. The `level_hub_tacobandits` description just reuses Backyard Battleground's title.

## Placeholder and leftover text

- `ID_M_BRAINSTREET_DESCRIPTION` reads **"This is the description for Brainstreet"**. "Brainstreet" is the internal name behind Zombopolis and Aqua Center.
- In GW1, `ID_M_COOP_PALMS` is just **"COOP PALMS"**.
- The GW2 map-picture list (`UI/Assets/TextureMappings/LevelImages`) points at title IDs that have no text in the English strings: `ID_M_COOP_THEMEPARK_NIGHT`, `ID_M_SNOW_TITLE_NIGHT`, `ID_M_INFINITYPLANE_TITLE`, `ID_M_CU10_RUSH_WALLNUTHILLS_TITLE`.
- GW1's `Level_COOP_Suburbia` description has a GPS position (latitude 35.7016, longitude 51.4232, sea level offset 1194). Those numbers point at Tehran, so they're most likely a leftover default.

## Dev, demo and test leftovers

GW1's `Level_COOP_Suburbia` still includes sub-worlds from development and shows:

- `E3`, `Nis_E3`, `Coop01_E3`, `Coop02_E3_Press`: E3 demo versions of the level.
- `Prototypes` and `Zomboss_Prototype`.
- `System_Test_TeamDeathMatch_Suburbia`.
- A debug switch, `ZDebugMode`, with the options `GameSim_Coop0` and, on Gardens & Graveyards maps, `AllLevelLoaded`.

## Gardens & Graveyards zones

The objective zones are separate sub-levels, each with day and night layers:

- **Main Street** (GW1 `Level_Suburbia2`): Graveyard Backyard, Condos, Rooftop, Burger, Taco, Toilet, Garden Center.
- **Wall-nut Hills** (GW1 `Level_SuburbiaC`): Graveyard, Treehouse, Playground, Cul-de-sac, Moffia House, Pool, Tallnut.
- **Seeds of Time** (GW2 `level_rush_themepark`): Ticket Booth, Jurassic, Egypt, Asia, Rome, Medieval.
- **Zomburbia** (GW2 `level_herb_zomburbia`): The Wall, Zomburbia, Park, Parade, Stadium, Academy.

## How the game's text is stored

GW1 and GW2 keep their English text in `Data/Win32/loc/en` as a `UITextDatabase`. It's one table of (ID hash, offset) pairs followed by plain null-terminated text. The ID hash is `h = h * 33 + c` over the ID's characters, starting from `0xFFFFFFFF`, so `ID_M_ASIA_TITLE` → "Zen Peak". GW2 has about 23,000 strings with the patch, GW1 about 8,000.

All the level descriptions sit in the `Globals` superbundle, not in each level's own files. That's where the map names, `Variants` and the `GameMode`/`TOD` switches come from.

## Shader and texture notes (GW2 characters)

- **Normal maps** store X in red × alpha and Y in green (DirectX). Z is rebuilt.
- **ASM** is red = ambient occlusion, green = smoothness, blue = metalness. The game uses the occlusion only to dim ambient light. Multiplying the colour by it, as many importers do, leaves dark smears (very visible on Citron's head).
- **ETT** is red = emissive mask, blue = tint mask. The **Velvet** shaders are different: their tint mask is in green, and blue masks the edge tint.
- **Edge tint** values go well above 1 (4.9, 25, even 43). At grazing angles the colour is multiplied by that much, masked by AO (and on Velvet by the detail map's red channel).
- **Citron's head** uses its own shader, `PBR_Character_Main_Citron`. Most of its UVs sit in the (-1, -1) tile, and the texture is sampled mirrored. With normal repeat, the peel segments run sideways and his face disappears. The base colour's alpha separates peel from see-through flesh, and only the alpha of the second texture, `Material2_Color`, is read: a pulp pattern.
- **Rose's robe** (`PBR_Character_Main_Elemental_Velvet`) shares its mesh with a hidden copy that has no texture coordinates, a depth/shadow proxy. Drawn as a normal mesh, it covers the robe in solid green.

---

## Add your own finding

Found something with FrostyBlender? Open an [issue](https://github.com/4FingerStudios/FrostyBlender/issues) or tell us on Discord, with:

1. **Game**: GW1, GW2 or Battle for Neighborville.
2. **Where**: the file or asset path (the **Explorer** shows it), or the map and spot.
3. **What**: what you found, plus a screenshot if you can.

Please don't share the game's files themselves, only what you found in them.
