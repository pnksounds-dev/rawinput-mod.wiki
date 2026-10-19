# Building from Source

## Requirements

- **JDK 25** — Minecraft 26.3 targets Java 25. All builds compile with `release = 25`.
- Git (to clone the repository)

## Steps

```bash
git clone https://github.com/pnksounds-dev/rawinput-mod.git
cd rawinput-mod
./gradlew build        # Fabric jar
cd forge    && ./gradlew build
cd neoforge && ./gradlew build
cd quilt    && ./gradlew build
```

On Windows, use `gradlew.bat build`. `forge/`, `neoforge/` and `quilt/` are **standalone** Gradle builds — run them from their own directories.

Each build writes its jar to `<dir>/build/libs/` and copies it into `version history/` via the `copyToVersionHistory` task:

| Loader | Jar |
|--------|-----|
| Fabric | `rawinput-<version>-fabric.jar` |
| NeoForge | `rawinput-<version>-neoforge.jar` |
| Forge | `rawinput-<version>-forge.jar` |
| Quilt | `rawinput-<version>-quilt.jar` |

**Version bump required:** `copyToVersionHistory` fails the build if the versioned jar already exists in `version history/`, so bump `mod_version` in **each** build's `gradle.properties` (root, `forge/`, `neoforge/`, `quilt/`) before a release rebuild.

## Project layout

| Path | Purpose |
|------|---------|
| `common/` | Loader-agnostic code: `RawInputCore` (config, SDL hints/transform, self-check), `gui/` (options + screen), `mixin/` (all three mixins), `rawinput.mixins.json`, `assets/` |
| `src/` | Fabric bootstrap only: `RawInputMod` (`ClientModInitializer` → `RawInputCore.init`) and `compat/ModMenuIntegration`; `fabric.mod.json` |
| `forge/` | ForgeGradle 7 build; `RawInputForge` (`@Mod`, `clientSideOnly` mods.toml, `MixinConfigs` manifest attribute, `ConfigScreenFactory` for the mods-list Config button) |
| `neoforge/` | ModDevGradle 2 build; `RawInputNeoForge` (`@Mod(dist=CLIENT)`, `[[mixins]]` in `neoforge.mods.toml`, `IConfigScreenFactory`) |
| `quilt/` | fabric-loom build producing a `quilt.mod.json` jar; reuses the Fabric entrypoint via Quilt Loader's built-in Fabric compatibility layer |

The loader builds share `common/` through `sourceSets` `srcDir` entries. They cannot be Gradle subprojects of one build because Fabric Loom, ForgeGradle and ModDevGradle cannot share a plugin classpath.

## Notes on the build

- Minecraft 26.x ships unobfuscated, so the Loom builds have no `mappings` block and use `implementation` rather than `modImplementation`.
- The legacy `fabric-loom-remap` plugin is for Minecraft 1.21.11 and older. Do not use it for 26.3.
- The Quilt jar intentionally uses fabric-loom, not quilt-loom: quilt-loom requires a `mappings` dependency and no Quilt mappings exist for 26.x.
- The Forge build has no mixin annotation processor — an unobfuscated game has no searge/notch mappings for it to validate against.
- The mod icon must be a **square** PNG (`assets/rawinput/icon.png`) or Mod Menu rejects it.
