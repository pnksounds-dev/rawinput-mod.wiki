# Building from Source

## Requirements

- **JDK 25** — Minecraft 26.3 and Mod Menu 21 both target Java 25. The build uses `release = 25`.
- Git (to clone the repository)

## Steps

```bash
git clone https://github.com/pnksounds-dev/rawinput-mod.git
cd rawinput-mod
./gradlew build
```

On Windows, use `gradlew.bat build`.

The jar is written to `build/libs/rawinput-<version>.jar` and also copied into `version history/` by the `copyToVersionHistory` task.

**Version bump required:** `copyToVersionHistory` fails the build if `version history/rawinput-<version>.jar` already exists, so bump `mod_version` in `gradle.properties` before each release rebuild.

## Project layout

| Path | Purpose |
|------|---------|
| `build.gradle` | Build script (Fabric Loom 1.17.21, unobfuscated Minecraft 26.x), version-history copy guard |
| `gradle.properties` | `minecraft_version`, `loader_version`, `modmenu_version`, `mod_version` |
| `src/main/java/com/rawinput/RawInputMod.java` | Client entrypoint, config load/save (+ corrupt-config backup), SDL hint/transform setup, startup mixin self-check |
| `src/main/java/com/rawinput/mixin/InputConstantsMixin.java` | Re-applies settings at `grabMouse` and retries pending applies at `releaseMouse` |
| `src/main/java/com/rawinput/mixin/MouseSettingsScreenMixin.java` | Adds the toggle row to the vanilla Mouse Settings screen |
| `src/main/java/com/rawinput/mixin/OptionsSubScreenAccessor.java` | Accessor for the `list` field declared on `OptionsSubScreen` |
| `src/main/java/com/rawinput/gui/RawInputOptions.java` | Shared "pnks raw input" category + Raw/Game toggle used by both screens |
| `src/main/java/com/rawinput/gui/RawInputScreen.java` | Mod Menu config screen |
| `src/main/java/com/rawinput/compat/ModMenuIntegration.java` | Mod Menu `modmenu` entrypoint (compile-only dependency) |
| `src/main/resources/fabric.mod.json` | Mod metadata, icon and version requirements |
| `docs/RAWINPUT.md` | Full technical notes |

## Notes on the build

- Minecraft 26.x ships unobfuscated, so there is no `mappings` block and dependencies use `implementation` rather than `modImplementation`.
- The legacy `fabric-loom-remap` plugin is for Minecraft 1.21.11 and older. Do not use it for 26.3.
- The mod icon must be a **square** PNG (`assets/rawinput/icon.png`) or Mod Menu rejects it.
