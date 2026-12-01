# Steelworks

Advanced metallurgy and equipment progression for Vintage Story 1.22.7.

**Latest public release:** 1.0.10 | **Author:** tymewizard | **Required mod:** [Expanded Matter 3.8.3](https://mods.vintagestory.at/em)

Steelworks adds a coke-fired, tiered multiblock furnace for producing blister steel, nickel steel, stainless steel, chrome steel and titanium. It extends native metalworking with specialty equipment, alloy-specific textures and configurable server balance.

## Features

- 3 × 3 × 6 furnace, three refractory tiers, physical coke fuel, and eight internal ingot molds.
- Natural draft: 30%, 50%, 70%, or 90% with one to four unobstructed intakes; active compatible bellows can reach 100%.
- Up to eight ingots per batch; heating, processing, fuel and cooling estimates, progress bars, and pause diagnostics.
- Advanced tools, weapon heads, weapons, armor, shields and anvils where supported by the material. Cast iron is intentionally limited; cupronickel remains an earlier-tier material.
- Native quenching and tempering for advanced steels and titanium, with configurable shatter increments.
- Conditional asset patches for Combat Overhaul Fork, Armory Fork, Crossbows Fork and Recycling Tools.
- In-game handbook and independent client display settings.

## Default furnace progression

| Product | Minimum tier | Required temperature | Processing game hours |
|---|---:|---:|---:|
| Blister steel | 1 | 1450°C | 8 |
| Nickel steel | 2 | 1550°C | 12 |
| Stainless steel | 3 | 1800°C | 18 |
| Chrome steel | 2 | 1625°C | 18 |
| Titanium | 3 | 1750°C | 24 |

Tier limits are 1500/1650/1800°C by default. Titanium requires a protected chamber. Processing time excludes heating and cooling. Blister steel requires normal downstream refining. Titanium refining is a simplified gameplay process.

## Installation

Install Expanded Matter 3.8.3 and the Steelworks release ZIP in the Mods directory. Do not extract the mod ZIP. Remove older Steelworks versions first. Use matching versions on server and clients, back up existing saves and configs, and test before updating a live world.

### Updating to 1.0.10

Back up your world, replace the previous Steelworks ZIP, load the existing world normally, then save and exit before opening world modification settings. The hotfix migrates legacy synchronization data while preserving existing server settings.

## Configuration

`ModConfig/Steelworks.json` controls furnace temperatures, batch duration, fuel, draft, heating/cooling, wear, quench risk and selected per-metal equipment scales. `ModConfig/SteelworksClient.json` controls renderer distance, glow, progress and timer displays. Default equipment scales of 1.0 preserve shipped balance. Restart/reconnect after edits. Existing item durability and heat-treatment history are not migrated.

### Optional in-game configuration

Install Config Lib 1.13.2 and VSImGui 1.2.7 separately to access the Steelworks configuration editor. Existing JSON files remain authoritative. Server edits require the `controlserver` privilege and take effect after restart; client visual edits apply after reconnect/restart. Neither integration is required.

## Mod compatibility

Expanded Matter 3.8.3 is the only required external mod. The following optional integrations target the listed versions; coverage is not a guarantee of every possible mod combination.

| Mod | Version reviewed | Integration |
|---|---|---|
| Combat Overhaul Fork | 0.18.9 | Weapons and armor definitions; armor gameplay testing remains outstanding |
| Armory Fork | 1.11.4 | Weapon heads, forging and assembly; requires Combat Overhaul Fork for dedicated patches |
| Crossbows Fork | 1.10.1 | Advanced metal components |
| SmithingPlusPlus | 1.10.7 | Broken-tool recovery, matching metal bits and titanium anvil support |
| QP's ChiselTools | 1.17.9 | True Chisels, decorative anvils, additional tools and localization |
| Recycling Tools | 1.5.0 | Equipment recycling |
| Toolsmith | 1.2.20 | Multipart equipment compatibility; further testing required |
| Config Lib | 1.13.2 | Optional configuration editor |
| VSImGui | 1.2.7 | Optional configuration interface rendering |
| JSON Patches Lib | 1.5.9 | Conditional Combat Overhaul Fork armor patches |

Both Config Lib and VSImGui are needed for the optional editor.

### Additional compatibility and testing

| Mod | Status |
|---|---|
| Metal Cookware | Titanium texture consistency |
| Meteoric Steel | Static patch review; runtime compatibility not certified |
| Big Bellows Revival | Native airflow interface; further testing required |
| Extra Info | Possible duplicate workable-temperature tooltip |
| XSkills / XLeveling | Dedicated integration not verified |
| Crucibulum | Further testing required |
| Vanilla More Molds | Further testing required |
| Electrical Progressive | Electric forge placement requires testing |
| Overhaul Lib | Indirect compatibility through overhaul mods |
| Overhaul Lib Legacy Compat | Indirect compatibility through overhaul mods |
| Original Combat Overhaul | Armor compatibility not verified |

## Build from source (Windows)

Install .NET 10 SDK and Vintage Story 1.22.7. From the repository root:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\BUILD_WINDOWS.ps1
```

Use `-GameDirectory` for a nonstandard installation. The script runs core tests and builds the native DLL against local game assemblies; no game DLLs are distributed. The release source package for 1.0.10 produces `Steelworks_1.0.10_VS1.22.7.zip` and `Steelworks_1.0.10_BUILD_RESULTS.zip`. Repository source may lag the public release; use the matching source package for reproducible release builds. Generated assets are included; do not rerun historical generators for a normal build. Optional build switches are documented in DEVELOPMENT_HISTORY.md; removing variants from an existing world is unsafe without migration.

## Testing and issues

The released 1.0.10 build compiled with zero errors and warnings and passed all seven automated test groups. Existing-world loading, saving, world modification settings, the configuration editor and preservation of server settings passed gameplay validation. Standard alloy chisels, True Chisels, anvils and titanium bit repair were previously reported working. Other-metal repair and Combat Overhaul armor still need broader testing. See CHANGELOG.md.

When reporting a bug, include game version, Steelworks version, optional mod versions, reproduction steps and relevant client/server logs (redact private information).

Historical audit and design files are retained for development reference; shipped assets and source are authoritative. Historical design values may differ from current balance.

