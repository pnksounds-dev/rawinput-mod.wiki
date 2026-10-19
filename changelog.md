# Changelog

## 1.1.0 - 2026-10-19

- Multi-loader release: in addition to Fabric, the mod now builds for **NeoForge**, **Forge** and **Quilt**, all targeting Minecraft 26.3.
- Jars are tagged by loader: `rawinput-1.1.0.jar` (Fabric), `rawinput-1.1.0-neoforge.jar`, `rawinput-1.1.0-forge.jar`, `rawinput-1.1.0-quilt.jar`.
- NeoForge/Forge: the mods-list **Config** button opens the same Raw Input screen Mod Menu users get on Fabric/Quilt.
- Internal: loader-agnostic code moved to `common/`; each loader is a standalone Gradle build sharing it. No behaviour change on any loader — same toggle, same `config/rawinput.json`.
- Note: NeoForge/Forge/Quilt builds are compile-verified but not play-tested; Quilt is experimental (no official Quilt mappings for 26.x).

## 1.0.4 - 2026-10-13

- Fixed the mod icon not displaying: Mod Menu requires a square image, so the icon was cropped and resized to 256×256.
- Author metadata updated to PnkSounds; description mentions the in-game toggle.
- Removed a duplicated header from the Mod Menu config screen.

## 1.0.3 - 2026-10-13

- Mouse Settings injection reworked to target only the Mouse Settings screen (accessor-based), safer alongside other mods.
- Toggling while the mouse is grabbed is deferred and applied on release instead of silently failing.
- Startup self-check: mixin problems surface at launch instead of when a screen is opened.
- Corrupt `rawinput.json` is backed up to `rawinput.json.bak`.
- "pnks raw input" category header text; mod icon added.
- Internal cleanups: identity transform is a constant, tooltips built once, `apply()` skips redundant SDL work.
- Build guard: a released jar in `version history/` can no longer be overwritten without bumping the version.

## 1.0.2 - 2026-10-12

- Fixed a crash when opening Mouse Settings (the mixin shadowed a field on the wrong class).
- Added Mod Menu integration: the same Raw/Game toggle in the mod's config screen.
- Moved to Java 25 (required by Minecraft 26.3 and Mod Menu 21).

## 1.0.1 - 2026-10-12

- Added the Raw Input toggle (Raw/Game) to the vanilla Mouse Settings screen, with live apply and config persistence.

## 1.0.0 - 2026-10-12

- Initial release.
- Pins SDL relative mouse scaling hints to their unscaled defaults.
- Installs an identity relative mouse transform for 1:1 raw camera motion.
- Re-applies settings before every `InputConstants.grabMouse` call.
- Adds `config/rawinput.json` with the `rawInput` toggle (default `true`).
