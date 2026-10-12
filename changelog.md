# Changelog

## 1.0.2 - 2026-10-12

- Initial release.
- Pins SDL relative mouse scaling hints to their unscaled defaults.
- Installs an identity relative mouse transform for 1:1 raw camera motion.
- Re-applies settings before every `InputConstants.grabMouse` call.
- Adds `config/rawinput.json` with the `rawInput` toggle (default `true`).
