# Changelog

All notable changes to `MarrowMC/freecam` are documented here.
This is an unofficial Marrow port of `MinecraftFreecam/Freecam` (MIT, `v1.6.1`).

## 2026-12-25 v0.0.1

### Highlights

- Initial unofficial Marrow port of `MinecraftFreecam/Freecam` `v1.6.1` (pinned `807d14aba855756b11df9ab79ca9c0890f23a437`) for standalone vanilla Minecraft `26.4.1` on Marrow `v0.3.8+` (`SDK_SCHEMA_HASH = 0x6F7FB62602418EE1`).
- Full client-only detached camera flight without spawning a fake player entity, keeping your real player body anchored at its server coordinates with zero position spoofing or reach bypass.
- Native 7-category `Freecam Options` screen built with `kit_vanilla`, inline keybind rebinding, Mod Menu `OPEN_CONFIG` integration, and all 18 upstream locales (100 keys each).

### Camera, Flight & Tripods

#### Improvements

- Added live detached camera positioning and sub-tick `(prev, cur)` interpolation via `Gpu.set_detached_camera`, with `smartCull` save/disable/restore and `Options.cameraType` first-person lock and restore on exit.
- Added `Default` (static velocity, `1.5x` sprint, `sin(45)` diagonal normalization, zero drift) and `Creative` (independent horizontal/vertical speed, `2x` sprint, `0.91` horizontal and `0.6` vertical drag) flight modes.
- Added all 4 `Initial Perspective` modes (`Inside`, `First Person`, `Third Person`, `Mirror`) with `0.1`-block collision stepping and `Always Check Initial Collision` support.
- Added 9 per-dimension-type tripod camera slots (`F4 + 1..9` to open, switch, or close; `Reset Tripod + 1..9` to reset) with unloaded-chunk reset and hotbar-slot switch suppression.
- Paused free-camera physics cleanly whenever `Minecraft.isPaused()` (`CAMERA_FLAG_PAUSED`) is active.

### Collision

#### Improvements

- Added substepped swept-AABB collision using live `WorldRead` block collision shapes and a 256-slot `state_id` cache.
- Added `Ignore All Collision`, `Ignore Transparent Blocks` (all `26.4.1` `TransparentBlock`, `IronBarsBlock`, `BarrierBlock`, and `MarrowPaneBlock` classes), `Ignore Openable Blocks` (all `26.4.1` `DoorBlock`, `TrapDoorBlock`, `FenceGateBlock`, and Marrow base subclasses), and `Custom Ignore List` (block IDs with automatic `minecraft:` prefix plus regular expressions).
- Added a bounded, linear-time, zero-allocation Thompson NFA regex matcher for `collision.whitelist.patterns` with live syntax validation in the config screen.

### Visuals & Overlays

#### Improvements

- Added `Show Player` and `Outline Player` (team-colored glowing outline visible through walls, plus the `Toggle Outline Player` keybind) and suppressed the local player's nametag in the inventory screen while detached.
- Added `Show Hand` (hides the first-person hand when off; matches detached camera rotation, bob, and local block/sky light when on) and suppressed the vanilla block outline while interactions are blocked.
- Added `Full Brightness` (`16.0` lightmap override, cleanly restored on exit), `Show Submersion Fog` toggle (water, lava, and powder snow), `26.4` in-block suffocation overlay suppression, and equipped-item HUD texture overlay suppression (such as carved pumpkins).

### Controls, Interactions & Lifecycle

#### Improvements

- Added all 5 declarative `TBL_KEYBIND` entries under the `Freecam` category (`Toggle Freecam` on `F4`, plus unbound `Control Player`, `Reset Tripod`, `Config GUI`, and `Toggle Outline Player`).
- Added client movement and mouse-look capture (`Control Player` swaps control between the free camera and your player body while keeping the camera parked), physical sneak-key descent with toggle-sneak isolation, and `Freeze Player` (preserving server-authoritative teleports).
- Added `Allow Interaction`, `Interaction Mode` (`Camera` vs `Player` crosshair pick source within vanilla reach), and a self-target guard preventing attacking or interacting with your own player.
- Added `Disable on Damage` (via both `PlayerVitals.health` and `WorldRead.client_damage_events`), auto-exit on dimension change and same-dimension respawn (`camera_state_respawn_seq`), and full cleanup on disconnect and shutdown.
- Added multiplayer server `Whitelist` and `Blacklist` restrictions (singleplayer and hosted LAN exempt; force-disables if an active session becomes restricted) and client-only Brigadier `/freecam [config|toggle|status|reload|reset]`.

### Credits

- Original mod by `hashalite`, Matt Sturgeon, and `MinecraftFreecam` contributors (including Crowdin translators), licensed under MIT.
