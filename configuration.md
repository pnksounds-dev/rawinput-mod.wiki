# Configuration

The mod reads its settings from `config/rawinput.json` in your Minecraft folder. The file is created automatically the first time the game starts.

## Default file

```json
{
    "rawInput": true
}
```

## Options

| Key        | Type    | Default | Description |
|------------|---------|---------|-------------|
| `rawInput` | boolean | `true`  | `true` enables raw, unaccelerated 1:1 mouse motion. `false` lets SDL apply the operating system's mouse curve. |

## Notes

- **Restart required.** Change the value, then restart Minecraft.
- If the file is missing or unreadable, the mod falls back to `rawInput: true`.
- Setting `rawInput` to `false` is useful for trackpad users or players who rely on Windows mouse acceleration.
