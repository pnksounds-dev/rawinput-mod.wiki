# Installation

## Requirements

- Minecraft **26.3** or newer
- Fabric Loader **0.19.0** or newer
- Java **21** or newer
- No Fabric API needed

## Steps

1. Install [Fabric Loader](https://fabricmc.net/use/) for Minecraft 26.3 or newer.
2. Get the mod jar (see [[Building from Source]] if no prebuilt jar is available).
3. Copy `rawinput-1.0.0.jar` into your `.minecraft/mods` folder.
4. Launch the game with the Fabric profile.

The mod is **client-side only**. It is safe to use on servers but is not required there.

## Verifying it loaded

Check the game log (`logs/latest.log`) for a line starting with:

```
[RawInput] Loaded: raw mouse input enabled.
```

A config file is also created at `config/rawinput.json` on first launch. See [[Configuration]].

## Updating

Replace the old jar with the new one and restart the game.
