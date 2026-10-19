# Compatibility and Troubleshooting

## Compatibility

| Requirement | Version |
|-------------|---------|
| Minecraft   | 26.3 only |
| Java        | 25 or newer |
| Environment | Client only |

| Loader | Minimum version | Jar |
|--------|-----------------|-----|
| Fabric Loader | 0.19.0 | `rawinput-<version>-fabric.jar` |
| NeoForge | 26.3.0 | `rawinput-<version>-neoforge.jar` |
| Forge | 66 | `rawinput-<version>-forge.jar` |
| Quilt Loader | 0.30.0 | `rawinput-<version>-quilt.jar` |

No Fabric API, QSL or other library is required on any loader. Mod Menu is optional on Fabric/Quilt; on NeoForge/Forge the mods-list Config button opens the same screen.

Designed to work alongside Ixeris, Controlify, Mouse Tweaks and Fabulously Optimized. The mod only sets SDL hints and a relative-mouse transform, so it should combine safely with other input mods.

**Platform:** tested on Windows only. Linux (including Wayland) is untested — SDL3 relative mouse mode differs there and the transform may behave differently.

**Testing status:** the Fabric build is in active use. The NeoForge, Forge and Quilt builds are compile-verified and produce valid metadata but have not been play-tested — please report problems. Quilt in particular is experimental: Quilt publishes no mappings for 26.x, so the jar relies on Quilt Loader's unobfuscated-game support (loader 0.30.0+).

## How the mod works

Minecraft 26.3 always uses SDL relative mouse mode in-game. Vanilla 26.3 is already close to raw on Windows, but the *Raw Input* toggle was removed. Raw Input:

1. Pins the SDL scaling hints `SDL_MOUSE_RELATIVE_SYSTEM_SCALE` and `SDL_MOUSE_RELATIVE_SPEED_SCALE` to their unscaled defaults.
2. Installs an identity `SDL_SetRelativeMouseTransform`, so camera deltas are passed through unchanged.
3. Re-applies these settings before every mouse grab (and after every release for deferred changes), in case SDL was not ready at startup or another mod touched the hints.

This is identical on every loader — the only per-loader differences are the entrypoint and metadata format.

## Troubleshooting

### The mouse still feels wrong

Other mouse utilities can interfere with SDL relative mode. Close them and test again. Common culprits include:

- X-Mouse Button Control
- Other mouse acceleration or macro tools

### I want the old "raw input off" behaviour

Use the in-game toggle and set it to **Game**, or set `"rawInput": false` in `config/rawinput.json` and restart. See [[Configuration]].

### The toggle is missing from Mouse Settings

Mixin application is lazy. Since 1.0.3 the mod force-loads the screen at startup and logs `[RawInput] Self-check failed` if the injection failed — check `logs/latest.log` and include it in a bug report. This can also happen if another mod injects a conflicting mixin into the same screen.

### The mod does not appear in the mod list

- Check that you are on Minecraft 26.3.
- Check that the jar matches your loader — a `-forge` jar will not load on Fabric, and so on.
- Check that your loader version meets the minimum in the table above.
- Check that the jar is in the `mods` folder, not a subfolder.

### The log shows "SDL_SetRelativeMouseTransform failed"

SDL was not ready when the mod tried to install the transform. The mod retries before every mouse grab and after every release, so the message can appear once and then go away. If it keeps appearing, please open an issue with your `logs/latest.log`.

## Reporting a problem

Open an issue at <https://github.com/pnksounds-dev/rawinput-mod/issues> and include:

- Minecraft version, loader and loader version, Java version
- Operating system
- The mods you have installed
- The relevant lines from `logs/latest.log`
