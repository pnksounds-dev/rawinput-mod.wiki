# Raw Input

Raw Input is a client-side mod for **Minecraft 26.3** that restores raw, unaccelerated mouse input after Mojang removed the *Raw Input* setting in the SDL3 input backend. Available for **Fabric**, **NeoForge**, **Forge** and **Quilt**.

## Quick links

- [[Installation]] - get the mod running in a few steps
- [[Configuration]] - the in-game toggle and the `rawinput.json` option
- [[Compatibility and Troubleshooting]] - requirements, mod compatibility, and common mouse problems
- [[Building from Source]] - compile the jar yourself
- [[Changelog]] - version history

## What it does

Since Minecraft 26.3, the game uses SDL3 for input and always turns the camera from SDL's relative mouse deltas. This mod pins that behaviour so the camera stays 1:1 with your mouse, and it restores an on/off switch for the old setting.

- **Raw mode (default):** unaccelerated, 1:1 mouse motion.
- **Game mode:** SDL applies the operating system's mouse curve, similar to the pre-26.3 *Raw Input* off option.

## Where to toggle it

- **Options → Controls → Mouse Settings…** — a **pnks raw input** section with a **Raw Input** toggle (Raw / Game).
- **Mod Menu → Raw Input → Config** — the same toggle, if Mod Menu is installed (Fabric/Quilt).
- **Mods list → Raw Input → Config** — on NeoForge and Forge, the same screen opens from the mod's Config button.

The setting applies immediately and is saved to `config/rawinput.json`.

## Downloads

Each release ships one jar per loader:

| Loader | Jar |
|--------|-----|
| Fabric | `rawinput-<version>-fabric.jar` |
| NeoForge | `rawinput-<version>-neoforge.jar` |
| Forge | `rawinput-<version>-forge.jar` |
| Quilt | `rawinput-<version>-quilt.jar` |

## Source

- Repository: <https://github.com/pnksounds-dev/rawinput-mod>
- Technical notes: [`docs/RAWINPUT.md`](https://github.com/pnksounds-dev/rawinput-mod/blob/master/docs/RAWINPUT.md)
- Issues and feedback: <https://github.com/pnksounds-dev/rawinput-mod/issues>

## License

MIT
