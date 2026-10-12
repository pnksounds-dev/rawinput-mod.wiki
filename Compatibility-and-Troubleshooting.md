# Compatibility and Troubleshooting

## Compatibility

| Requirement       | Version   |
|-------------------|-----------|
| Minecraft         | 26.3 or newer |
| Fabric Loader     | 0.19.0 or newer |
| Java              | 21 or newer |
| Fabric API        | Not required |
| Environment       | Client only |

Designed to work alongside Ixeris, Controlify, Mouse Tweaks and Fabulously Optimized. The mod only sets SDL hints and a relative-mouse transform, so it should combine safely with other input mods.

## How the mod works

Minecraft 26.3 always uses SDL relative mouse mode in-game. Vanilla 26.3 is already close to raw on Windows, but the *Raw Input* toggle was removed. Raw Input:

1. Pins the SDL scaling hints `SDL_MOUSE_RELATIVE_SYSTEM_SCALE` and `SDL_MOUSE_RELATIVE_SPEED_SCALE` to their unscaled defaults.
2. Installs an identity `SDL_SetRelativeMouseTransform`, so camera deltas are passed through unchanged.
3. Re-applies these settings before every mouse grab, in case SDL was not ready at startup.

## Troubleshooting

### The mouse still feels wrong

Other mouse utilities can interfere with SDL relative mode. Close them and test again. Common culprits include:

- X-Mouse Button Control
- Other mouse acceleration or macro tools

### I want the old "raw input off" behaviour

Set `"rawInput": false` in `config/rawinput.json` and restart the game. See [[Configuration]].

### The mod does not appear in the mod list

- Check that you are on Minecraft 26.3 or newer.
- Check that Fabric Loader is 0.19.0 or newer.
- Check that the jar is in the `mods` folder, not a subfolder.

### The log shows "SDL_SetRelativeMouseTransform failed"

SDL was not ready when the mod tried to install the transform. The mod retries before every mouse grab, so the message can appear once and then go away. If it keeps appearing, please open an issue with your `logs/latest.log`.

## Reporting a problem

Open an issue at <https://github.com/pnksounds-dev/rawinput-mod/issues> and include:

- Minecraft version, Fabric Loader version and Java version
- Operating system
- The mods you have installed
- The relevant lines from `logs/latest.log`
