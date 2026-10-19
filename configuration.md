# Configuration

## In-game toggle (recommended)

The setting can be changed without editing files or restarting:

- **Options → Controls → Mouse Settings…** — the **pnks raw input** section at the bottom has a **Raw Input** toggle.
- **Mod Menu → Raw Input → Config** — the same toggle, if Mod Menu is installed (Fabric/Quilt).
- **Mods list → Raw Input → Config** — on NeoForge and Forge, the mod's Config button opens the same screen.

It flips between **Raw** (`rawInput: true`) and **Game** (`rawInput: false`), applies immediately, and writes `config/rawinput.json`.

## Config file

The mod reads its settings from `config/rawinput.json` in your Minecraft folder. The file is created automatically the first time the game starts.

```json
{
    "rawInput": true
}
```

| Key        | Type    | Default | Description |
|------------|---------|---------|-------------|
| `rawInput` | boolean | `true`  | `true` enables raw, unaccelerated 1:1 mouse motion. `false` lets SDL apply the operating system's mouse curve. |

## Notes

- The file is only read at startup — manual edits need a game restart. Use the in-game toggle for live changes.
- If the file is corrupt, it is backed up to `rawinput.json.bak` and the mod falls back to `rawInput: true`.
- Setting `rawInput` to `false` is useful for trackpad users or players who rely on Windows mouse acceleration.
- The config file is identical on every loader.
