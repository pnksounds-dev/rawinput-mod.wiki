# Installation

## Requirements

- Minecraft **26.3**
- Fabric Loader **0.19.0** or newer
- Java **25** or newer
- No Fabric API needed
- Mod Menu is optional

## Steps

1. Install [Fabric Loader](https://fabricmc.net/use/) for Minecraft 26.3.
2. Get `rawinput-<version>.jar` from [Modrinth](https://modrinth.com) or [GitHub Releases](https://github.com/pnksounds-dev/rawinput-mod/releases) (or build it yourself — see [[Building from Source]]).
3. Copy the jar into your `mods` folder.
4. Launch the game with the Fabric profile.

The mod is **client-side only**. It is safe to use on servers but is not required there.

## Verifying it loaded

Check the game log (`logs/latest.log`) for a line starting with:

```
[RawInput] Loaded: raw mouse input enabled.
```

The toggle lives under *Options → Controls → Mouse Settings…* in the **pnks raw input** section, and in Mod Menu's config screen for the mod. A config file is also created at `config/rawinput.json` on first launch. See [[Configuration]].

## Updating

Replace the old jar with the new one and restart the game.
