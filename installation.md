# Installation

## Requirements

- Minecraft **26.3**
- Java **25** or newer
- One of the following loaders:
  - Fabric Loader **0.19.0** or newer
  - NeoForge **26.3.0** or newer
  - Forge **66** or newer
  - Quilt Loader **0.30.0** or newer *(experimental — see [[Compatibility and Troubleshooting]])*
- No Fabric API / QSL / other libraries needed
- Mod Menu is optional (Fabric/Quilt)

## Steps

1. Install your loader for Minecraft 26.3 ([Fabric](https://fabricmc.net/use/), [NeoForge](https://neoforged.net/), [Forge](https://files.minecraftforge.net/), or [Quilt](https://quiltmc.org/)).
2. Get the jar tagged for your loader from [Modrinth](https://modrinth.com) or [GitHub Releases](https://github.com/pnksounds-dev/rawinput-mod/releases) (or build it yourself — see [[Building from Source]]):

   | Loader | Jar |
   |--------|-----|
   | Fabric | `rawinput-<version>-fabric.jar` |
   | NeoForge | `rawinput-<version>-neoforge.jar` |
   | Forge | `rawinput-<version>-forge.jar` |
   | Quilt | `rawinput-<version>-quilt.jar` |

3. Copy the jar into your `mods` folder.
4. Launch the game with the loader's profile.

The mod is **client-side only**. It is safe to use on servers but is not required there.

## Verifying it loaded

Check the game log (`logs/latest.log`) for a line starting with:

```
[RawInput] Loaded: raw mouse input enabled.
```

The toggle lives under *Options → Controls → Mouse Settings…* in the **pnks raw input** section, in Mod Menu's config screen for the mod (Fabric/Quilt), and behind the Config button on the mod's mods-list entry (NeoForge/Forge). A config file is also created at `config/rawinput.json` on first launch. See [[Configuration]].

## Updating

Replace the old jar with the new one and restart the game.
