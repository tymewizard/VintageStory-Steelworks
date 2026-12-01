# Changelog

## 1.0.10 — Stability hotfix

- Fixed a crash opening singleplayer world modification settings caused by legacy server configuration synchronization data.
- Replaced raw JSON synchronization with a Base64-encoded payload under a versioned key and added cleanup of the legacy key on world load.
- Updated configuration readers, including quenching and the optional configuration editor.
- Preserved existing server settings, gameplay assets and optional integrations.
- Verified release compilation with zero errors and zero warnings; all seven automated test groups passed.
- Gameplay validation passed: existing world load, save and exit, world modification settings, configuration editor and retained server settings.

**Upgrade:** Back up your world, install 1.0.10, load the world normally, then save and exit before opening world modification settings. No new mandatory dependencies.

## 1.0.9 — Functionality, compatibility and configuration

- Fixed standard chisels for all five equipment metals by removing the unnecessary custom tier override.
- Retained ChiselTools localization, True Chisels, all-metal broken-tool recovery, titanium anvil bridge and Combat Overhaul Fork armor definitions.
- Added optional Config Lib 1.13.2 / VSImGui 1.2.7 configuration editor, with section-level save and discard, existing JSON persistence, privilege-checked server edits and validation.
- Gameplay changes require restart; client visual changes require reconnect/restart. No new required dependencies.
- Build verified: zero errors, zero warnings, six automated test groups passed.
- Runtime verification remains outstanding for the configuration editor, repair across all metals and Combat Overhaul armor. Original Combat Overhaul and the reported world settings crash are not confirmed fixes.

## 1.0.0 — Initial public release

Consolidates 0.9.8 RC1 and its tested asset hotfixes.

### Added
- Tiered multiblock alloy furnace, coke fuel, passive and forced draft, eight internal molds and temperature-preserving ingot retrieval.
- Expanded alloy progression, specialty equipment and native heat treatment with reduced shatter increments.
- Server balance configuration and client rendering/tooltip options.
- Furnace heating, processing, fuel and cooling estimates, progress bars and specific pause diagnostics.
- Conditional Combat Overhaul Fork, Armory Fork, Crossbows Fork and Recycling Tools asset support.

### Fixed
- Missing ingot/plate atlas registrations for cast iron, nickel steel and chrome steel.
- Missing advanced metal nails and strips, including both smithing patterns and heavy shield crafting ingredients.
- 70 unique codes for added Armory smithing recipes; Recycling Tools shape texture fallback.
- Armor protection and shield reinforcement progression, outdated handbook heat-treatment text and invalid client settings fallback.

### Release notes
- Public mod metadata and build output names updated to 1.0.0. The installable package preserves the successfully compiled RC1 DLL and tested hotfix assets.
- Requires Vintage Story 1.22.7 and Expanded Matter 3.8.3. Optional integrations remain optional.
- Dedicated server and exhaustive optional compatibility tests remain pending. See README for scope and limitations.
