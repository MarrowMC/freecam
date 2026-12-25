# Freecam (Unofficial Marrow Port)

> **Unofficial port notice:** This is an unofficial Marrow port of
> [MinecraftFreecam/Freecam](https://github.com/MinecraftFreecam/Freecam)
> (`v1.6.1`, commit `807d14aba855756b11df9ab79ca9c0890f23a437`, MIT). It is not
> made by, endorsed by, or affiliated with `hashalite`, Matt Sturgeon, or the
> `MinecraftFreecam` project.

> **Status: `BLOCKED_ON_CORE` (untagged, not yet released as `v0.0.1`).**
> The full pure-Blood simulation, config, UI, keybinds, tripods, collision,
> regex engine, server restrictions, notifications, hand hiding, block-outline
> hiding, and `disableOnDamage` are implemented and verified on Minecraft
> `26.4.1`. Live detached camera movement, player-body rendering/outline,
> fullbright/submersion/in-block/texture-overlay suppression, movement and
> mouse-look capture, and client interaction blocking/pick-source switching are
> waiting on additive Marrow core primitives (`GAP-FC-01` through `GAP-FC-06`).
> See [`PARITY.md`](./PARITY.md) for the full row-by-row inventory.

## Overview

Freecam is a client-only (`side: .Client`) mod that lets you control your camera
separately from your player. It never spoofs server-side player position or
bypasses server-side reach or anti-cheat checks.

This mod works in multiplayer, where it may be against the rules on some
servers. Check the server's rules before using it, and use the built-in
Multiplayer Options whitelist/blacklist to restrict servers where you do not
want Freecam enabled.

## Key Bindings

All 5 bindings register under the `Freecam` category (`key.category.freecam.controls`)
in vanilla `Options -> Controls -> Key Binds` and can also be rebound inline in
the `Freecam Options` screen.

| Name | Registered Key | Default | Behavior |
| --- | --- | --- | --- |
| Toggle Freecam | `key.freecam.toggle` | `F4` | Tap (release in under 10 ticks) to toggle Freecam. Hold and press hotbar `1`..`9` to open, switch, or close tripod cameras `#1`..`#9` without changing the selected hotbar slot. |
| Control Player | `key.freecam.control_player.toggle` | Unbound | Transfers control between the free camera and your player body while Freecam is active. |
| Reset Tripod | `key.freecam.tripod.reset` | Unbound | Hold and press hotbar `1`..`9` to reset that tripod camera slot. |
| Config GUI | `key.freecam.config.open` | Unbound | Opens the native `Freecam Options` screen. |
| Toggle Outline Player | `key.freecam.outline_player.toggle` | Unbound | Toggles the glowing outline on your player while Freecam is active. |

## Configuration

Open `Freecam Options` via:

- Mod Menu (`has_config_screen: true`, `SCREEN_EVENT_OPEN_CONFIG`, works over
  the title screen, pause menu, and in-world).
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

- `.Render`: camera pose (`Gpu.set_camera`), `Gpu.camera_state`, `Gpu.set_hand_hidden`, `Gpu.set_block_outline_hidden`.
- `.WorldRead`: local player pose/vitals/eye height/dimension, `WorldIdentity`, chunk loaded checks for tripods, and block collision shapes/classes/names.
- `.Input`: keybind state, physical movement actions (`action_raw_down` for toggle-sneak isolation), keybind catalog, and raw input events for hotbar combo suppression and inline key capture.
- `.InputWrite`: inline rebinding and saving of Freecam's own 5 key bindings inside `Freecam Options`.
- `.Hud`: native `kit_vanilla` config screen, `SCREEN_EVENT_OPEN_CONFIG`, `Ui.server_address` for multiplayer restrictions, and localized actionbar notifications.
- `.Assets`: active-locale translations across all 18 shipped locales.
- `.Save`: persistent `config/freecam.bcfg` storage.

## License and Attribution

Licensed under the [MIT License](./LICENSE). Original Freecam is copyright
`hashalite`, Matt Sturgeon, and `MinecraftFreecam` contributors under the MIT
License (see [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM) and
[`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
