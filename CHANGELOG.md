# Changelog

All notable changes to `MarrowMC/freecam` are documented here.
This is an unofficial Marrow port of `MinecraftFreecam/Freecam` (MIT, `v1.6.1`).

## Unreleased (Blocked on Marrow Core)

Not yet tagged as `v0.0.1`. Waiting on `GAP-FC-01` through `GAP-FC-06` in
`MarrowMC/marrow` (see `PARITY.md`).

### Highlights

- Complete clean-room Blood working slice of Freecam `v1.6.1` for standalone
  Minecraft `26.4.1`: all 5 declarative `TBL_KEYBIND`s, all 25 config options
  across 7 collapsible categories in a native `kit_vanilla` config screen,
  `Default` and `Creative` flight physics, swept AABB block collision with
  `26.4.1` class predicates and a ReDoS-safe Thompson NFA regex matcher,
  9 per-dimension tripod slots, server whitelist/blacklist restrictions,
  `disableOnDamage`, localized actionbar notifications, and all 18 upstream
  locales (100 keys each).
