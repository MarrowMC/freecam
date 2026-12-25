# Freecam (Unofficial Marrow Port)

> **Unofficial port notice:** This is an unofficial Marrow port of
> [MinecraftFreecam/Freecam](https://github.com/MinecraftFreecam/Freecam)
> (`v1.6.1`, commit `807d14aba855756b11df9ab79ca9c0890f23a437`, MIT). It is not
> made by, endorsed by, or affiliated with `hashalite`, Matt Sturgeon, or the
> `MinecraftFreecam` project.

![Freecam detached camera preview](./docs/cover.webp)

## Overview

Freecam is a client-only (`side: .Client`) mod for standalone vanilla Minecraft
`26.4.1` on Marrow that lets you detach and fly your camera separately from
your player body. It uses Marrow's native detached-camera and input-capture
primitives with no fake player entity, and it never spoofs server-side player
position or bypasses server-side reach or anti-cheat checks.

This mod works in multiplayer, where it may be against the rules on some
servers. Check the server's rules before using it, and use the built-in
Multiplayer Options whitelist or blacklist to restrict servers where you do not
want Freecam enabled.

See [`PARITY.md`](./PARITY.md) for the complete row-by-row parity manifest
against upstream `v1.6.1`.

## Features

- **Detached flight:** `Default` (static velocity, no drift, `1.5x` sprint) and `Creative` (smooth acceleration and drag, `2x` sprint) flight modes, with independent horizontal and vertical speeds (`0.00` to `10.00`).
- **Tripod cameras:** Hold `F4` and press hotbar `1`..`9` to save, open, switch, or close up to 9 per-dimension cameras without switching your selected hotbar slot. Hold `Reset Tripod` + `1`..`9` to reset a slot.
- **Control Player:** Switch movement and mouse-look back to your player body while watching from a parked free camera or tripod.
- **Collision control:** Toggle `Ignore All Collision`, `Ignore Transparent Blocks`, `Ignore Openable Blocks`, `Custom Ignore List` (block IDs and ReDoS-safe regular expressions), and `Always Check Initial Collision`.
- **Visuals & overlays:** 4 initial perspectives (`Inside`, `First Person`, `Third Person`, `Mirror`), `Show Player`, team-colored `Outline Player` (visible through walls), `Show Hand` (detached rotation, bob, and lighting), `Full Brightness`, `Show Submersion Fog` (water, lava, powder snow), plus automatic suppression of the `26.4` in-block overlay and equipped-item HUD overlays (such as carved pumpkins).
- **Safety & lifecycle:** `Allow Interaction` toggle, `Camera` vs `Player` pick source, self-target guard, `Freeze Player` (never blocks server teleports), `Disable on Damage`, auto-exit on respawn/dimension change/disconnect, `F5` perspective lock and restore, and multiplayer server whitelist/blacklist.
- **Native UI & 18 locales:** 7-category collapsible `Freecam Options` screen built with `kit_vanilla` (inline keybind capture, sliders, editable lists, live regex validation, tooltips, two-step `Escape`, high-contrast support), Mod Menu `OPEN_CONFIG` support, and all 18 upstream translations.

## Key Bindings

All 5 bindings register under the `Freecam` category (`key.category.freecam.controls`)
in vanilla `Options -> Controls -> Key Binds` and can also be rebound inline in
`Freecam Options`.

| Name | Registered Key | Default | Behavior |
| --- | --- | --- | --- |
| Toggle Freecam | `key.freecam.toggle` | `F4` | Tap (release in under 10 ticks) to toggle Freecam. Hold and press hotbar `1`..`9` to open, switch, or close tripod cameras `#1`..`#9` without changing the selected hotbar slot. |
| Control Player | `key.freecam.control_player.toggle` | Unbound | Transfers control between the free camera and your player body while Freecam is active. |
| Reset Tripod | `key.freecam.tripod.reset` | Unbound | Hold and press hotbar `1`..`9` to reset that tripod camera slot. |
| Config GUI | `key.freecam.config.open` | Unbound | Opens the native `Freecam Options` screen. |
| Toggle Outline Player | `key.freecam.outline_player.toggle` | Unbound | Toggles the glowing outline on your player while Freecam is active. |

## Configuration

Open `Freecam Options` via:

- Mod Menu (`has_config_screen: true`, `SCREEN_EVENT_OPEN_CONFIG`, works over the title screen, pause menu, and in-world).
- The `Config GUI` key binding (once bound).
- The client-only command `/freecam` or `/freecam config` (never sent to the server).

Settings are stored in `<gameDir>/config/freecam.bcfg` with exact upstream
`ModConfigDTO` `v1.6.1` defaults (25 options across Movement, Collision, Visual,
Utility, Multiplayer, and Notification, plus the 5 Key Bindings). Note that
upstream `ModConfigDTO.java` defaults `ignoreTransparent` and `ignoreOpenable`
to `false` (with `ignoreAll = true`), which this port matches.

### Client Commands (Marrow Addition)

- `/freecam` or `/freecam config`: open `Freecam Options`.
- `/freecam toggle`: toggle Freecam (or close the active tripod).
- `/freecam status`: print current Freecam, tripod, camera pose, and config status locally.
- `/freecam reload`: reload `config/freecam.bcfg`.
- `/freecam reset`: reset `config/freecam.bcfg` to upstream defaults.

## Capabilities

Declared in `marrow.blood` (strictly client-side, zero `WorldWrite`, zero `Net`, zero `Host`):

- `.Render`: `Gpu.set_detached_camera`, `Gpu.camera_state`, `Gpu.set_lightmap_brightness`, `Gpu.set_hand_hidden`, `Gpu.set_block_outline_hidden`.
- `.WorldRead`: local player pose/vitals/eye height/dimension/UUID, `WorldIdentity`, `client_damage_events`, chunk loaded checks for tripods, and block collision shapes/classes/names.
- `.Input`: keybind state, physical movement actions (`action_raw_down`), `take_captured_look`, keybind catalog, and raw input events for hotbar combo suppression and inline key capture.
- `.InputWrite`: `set_player_input_capture` (movement/look/interaction capture while detached) and inline rebinding/saving of Freecam's own 5 key bindings.
- `.Hud`: native `kit_vanilla` config screen, `SCREEN_EVENT_OPEN_CONFIG`, `set_hud_suppress` (`HUD_SUPPRESS_TEXTURE_OVERLAY`), `Ui.server_address`, and localized actionbar notifications.
- `.Assets`: active-locale translations across all 18 shipped locales.
- `.Save`: persistent `config/freecam.bcfg` storage.

## License and Attribution

Licensed under the [MIT License](./LICENSE). Original Freecam is copyright
`hashalite`, Matt Sturgeon, and `MinecraftFreecam` contributors under the MIT
License (see [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM) and
[`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
