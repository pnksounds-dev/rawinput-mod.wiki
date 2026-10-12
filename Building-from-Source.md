# Building from Source

## Requirements

- A Java Development Kit. The build uses `--release 21`, so JDK 21 or newer is needed.
- Git (to clone the repository)

## Steps

```bash
git clone https://github.com/pnksounds-dev/rawinput-mod.git
cd rawinput-mod
./gradlew build
```

On Windows, use `gradlew.bat build`.

The jar is written to:

```
build/libs/rawinput-1.0.0.jar
```

Copy it into your `.minecraft/mods` folder. Gradle downloads the Fabric Loom plugin and Minecraft dependencies on the first run.

## Project layout

| Path | Purpose |
|------|---------|
| `build.gradle` | Build script (Fabric Loom 1.17.21, unobfuscated Minecraft 26.x) |
| `gradle.properties` | `minecraft_version`, `loader_version`, `mod_version` |
| `src/main/java/com/rawinput/RawInputMod.java` | Client entrypoint, config loading, SDL hint and transform setup |
| `src/main/java/com/rawinput/mixin/InputConstantsMixin.java` | Re-applies settings at the start of `InputConstants.grabMouse` |
| `src/main/resources/fabric.mod.json` | Mod metadata and version requirements |
| `docs/RAWINPUT.md` | Full technical notes |

## Notes on the build

- Minecraft 26.x ships unobfuscated, so there is no `mappings` block and dependencies use `implementation` rather than `modImplementation`.
- The legacy `fabric-loom-remap` plugin is for Minecraft 1.21.11 and older. Do not use it for 26.3.
