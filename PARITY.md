# Freecam Parity Manifest (`PARITY.md`)

- **Mod ID / Repo:** `freecam` (`https://github.com/MarrowMC/freecam`, `side: .Client`, resource namespace `freecam`)
- **Upstream:** [`MinecraftFreecam/Freecam`](https://github.com/MinecraftFreecam/Freecam) (MIT, authors `hashalite`, Matt Sturgeon, and contributors)
- **Upstream release tag:** `v1.6.1` (`0ae7c2156325afc8bd7b1c7a0241b767fdbd6b04`, 2026-12-10, Minecraft `26.4`)
- **Pinned upstream commit:** `807d14aba855756b11df9ab79ca9c0890f23a437` (`main`, 2026-12-20; `v1.6.1` plus `ko_KR` translations)
- **License blob SHA:** `cfe1dafe0694925a1d6a09176c6ca26dbe65ca01` (verbatim in `LICENSE-UPSTREAM`)
- **Build variant note:** Upstream `v1.6.1` has a single unified build (no `BuildVariant` or separate `modrinth` / `fair-play` edition; the legacy Modrinth Edition was retired after `1.3.0`). Server restrictions live in `servers.mode` (`NONE`/`WHITELIST`/`BLACKLIST`).
- **Marrow snapshot verified:** `snap-4cc6ac48` (`marrow 0.3.8` + `#656`, `#666`, `#673`, `SDK_SCHEMA_HASH = 0x6F7FB62602418EE1`, `ABI_SCHEMA_HASH = 0x85489C13272F9C82`, `578` opcodes)
- **Target Minecraft:** `26.4.1` (unmodified vanilla, standalone Marrow)
- **Overall status:** `100%` (`72/72` applicable rows `done`, `1` `n/a`, `0` `blocked`, `0` `todo`)

## Non-Applicable Surfaces (0 Upstream Entries)

Upstream Freecam registers **0** blocks, **0** items, **0** creative tabs, **0** recipes, **0** tags/loot tables/advancements/worldgen/biomes/dimensions, **0** registered entity types (only a client-side `FreeCamera` subclass of `AbstractClientPlayer` with ID `-420` / `-420 - slot`), **0** mob effects, **0** fluids, **0** particles, **0** sounds, **0** network packets (strictly client-only), and **0** upstream commands.

## 1. Key Bindings (6 / 6)

| ID | Upstream Binding | Default | Category | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| KB-01 | `key.freecam.toggle` (`KEY_TOGGLE`) | `F4` (GLFW `293`, SDL3 `61`) | `key.category.freecam.controls` | `done` | `TBL_KEYBIND` `freecam:toggle`, `KEYCTX_INGAME`, `ComboKeyState` (`maxHoldTicks = 10`, tap on release, hold + hotbar `1..9` for tripods). Guards `F3+F4`. |
| KB-02 | `key.freecam.controlPlayer.toggle` (`KEY_CONTROL_PLAYER`) | Unbound (`0`) | `key.category.freecam.controls` | `done` | Registered as `freecam:control_player.toggle` (lowercase for `Identifier.tryParse`); all 18 locales include both upstream and lowercase alias keys. |
| KB-03 | `key.freecam.tripod.reset` (`KEY_TRIPOD_RESET`) | Unbound (`0`) | `key.category.freecam.controls` | `done` | `TBL_KEYBIND` `freecam:tripod.reset`, hold + hotbar `1..9` resets that tripod slot. |
| KB-04 | `key.freecam.config.open` (`KEY_CONFIG_GUI`) | Unbound (`0`) | `key.category.freecam.controls` | `done` | `TBL_KEYBIND` `freecam:config.open`, opens native `Freecam Options`. |
| KB-05 | `key.freecam.outlinePlayer.toggle` (`KEY_OUTLINE_TOGGLE`) | Unbound (`0`) | `key.category.freecam.controls` | `done` | Registered as `freecam:outline_player.toggle` with alias in all 18 locales. Toggles `CAM_DETACH_OUTLINE_LOCAL_PLAYER` live. |
| KB-06 | Hotbar slot suppression while holding `KEY_TOGGLE` or `KEY_TRIPOD_RESET` (`MinecraftMixin.onHandleInputEvents`) | N/A | In-game | `done` | `HOOK_INPUT` matches rebound `key.hotbar.1..9` from `Input.keybinds` catalog and calls `Core.cancel_event()`. |

## 2. Configuration Options (26 / 26)

Defaults strictly match upstream `ModConfigDTO.java` (`ignoreTransparent` and `ignoreOpenable` are `false` in code; upstream `README.md` is stale).

| ID | Key | Type / Range | Default | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| CFG-01 | `movement.flightMode` | `DEFAULT` / `CREATIVE` | `DEFAULT` | `done` | `.bcfg` + `ModConfigDTO` JSON + GUI cycler. |
| CFG-02 | `movement.horizontalSpeed` | `f64` `0.00..10.00` (step `0.01`) | `1.0` | `done` | Slider scaled `100x` (`0..=1000`), `Value: %01.2f`. |
| CFG-03 | `movement.verticalSpeed` | `f64` `0.00..10.00` (step `0.01`) | `1.0` | `done` | Slider scaled `100x` (`0..=1000`), `Value: %01.2f`. |
| CFG-04 | `collision.ignoreTransparent` | `bool` | `false` | `done` | Disabled in GUI when `ignoreAll == true`. |
| CFG-05 | `collision.ignoreOpenable` | `bool` | `false` | `done` | Disabled in GUI when `ignoreAll == true`. |
| CFG-06 | `collision.ignoreCustom` | `bool` | `false` | `done` | Disabled in GUI when `ignoreAll == true`. |
| CFG-07 | `collision.whitelist.ids` | `Vec<str>` | `[]` | `done` | Shown when `ignoreCustom == true`; auto-prefixes `minecraft:`. |
| CFG-08 | `collision.whitelist.patterns` | `Vec<str>` (regex) | `[]` | `done` | Shown when `ignoreCustom == true`; live regex validation (`freecam.msg.invalidRegex`). |
| CFG-09 | `collision.ignoreAll` | `bool` | `true` | `done` | Overrides `CFG-04..08` during flight. |
| CFG-10 | `collision.alwaysCheck` | `bool` | `false` | `done` | Checks solid collision during `Initial Perspective` even when `ignoreAll == true`. |
| CFG-11 | `visual.perspective` | `FIRST_PERSON` / `THIRD_PERSON` / `THIRD_PERSON_MIRROR` / `INSIDE` | `INSIDE` | `done` | Exact offsets (`+0.4`, `-4.0`, mirror + `-4.0`, `0.0`). |
| CFG-12 | `visual.showPlayer` | `bool` | `true` | `done` | Live via `CAM_DETACH_SHOW_LOCAL_PLAYER`. |
| CFG-13 | `visual.showHand` | `bool` | `false` | `done` | Live via `Gpu.set_hand_hidden` + `CAM_DETACH_HAND_FOLLOW_CAMERA`. |
| CFG-14 | `visual.fullBright` | `bool` | `false` | `done` | Live via `Gpu.set_lightmap_brightness(16.0 / -1.0)`. |
| CFG-15 | `visual.showSubmersion` | `bool` | `false` | `done` | Live via `CAM_DETACH_HIDE_SUBMERSION_FOG`. |
| CFG-16 | `visual.outlinePlayer` | `bool` | `false` | `done` | Disabled in GUI when `showPlayer == false`; live via `CAM_DETACH_OUTLINE_LOCAL_PLAYER`. |
| CFG-17 | `utility.disableOnDamage` | `bool` | `true` | `done` | Live via `PlayerVitals.health` drop and `WorldRead.client_damage_events`. |
| CFG-18 | `utility.freezePlayer` | `bool` | `false` | `done` | Live via `INPUT_CAP_FREEZE_LOCAL_PLAYER` (server teleports preserved). |
| CFG-19 | `utility.allowInteract` | `bool` | `false` | `done` | Live via `INPUT_CAP_BLOCK_INTERACT` + `Gpu.set_block_outline_hidden`. |
| CFG-20 | `utility.interactionMode` | `CAMERA` / `PLAYER` | `CAMERA` | `done` | Live via `CAM_DETACH_PICK_FROM_CAMERA`. |
| CFG-21 | `servers.mode` | `NONE` / `WHITELIST` / `BLACKLIST` | `NONE` | `done` | Enforced live via `Ui.server_address`. |
| CFG-22 | `servers.whitelist` | `Vec<str>` | `[]` | `done` | Shown when `mode == WHITELIST`; trimmed case-insensitive match. |
| CFG-23 | `servers.blacklist` | `Vec<str>` | `[]` | `done` | Shown when `mode == BLACKLIST`; trimmed case-insensitive match. |
| CFG-24 | `notification.notifyFreecam` | `bool` | `true` | `done` | Gates enable/disable/restricted actionbar messages. |
| CFG-25 | `notification.notifyTripod` | `bool` | `true` | `done` | Gates tripod open/close/reset/restricted actionbar messages. |
| CFG-26 | `config/freecam.bcfg` + `ModConfigDTO` JSON codec + corrupt-input recovery | Persistence | N/A | `done` | `load_config`/`save_config` + `encode_config_json`/`parse_config_json` (ignores unknown fields, rejects malformed JSON safely). |

## 3. Camera, Flight Physics, Collision & Tripods (11 / 11)

| ID | Feature | Upstream Source | Status | Notes |
| --- | --- | --- | --- | --- |
| CAM-01 | Detached camera pose & rotation applied to live `Camera` (zero eye-height lerp jump, 3D audio listener follows `Camera`) | `Freecam.onEnable`, `FreeCamera`, `CameraMixin.onSetEntity` | `done` | Live via `Gpu.set_detached_camera` (`Camera.alignWithEntity` sub-tick `(prev, cur)` interpolation + `CAM_DETACH_SNAP_ROTATION` on transitions, `#673`). |
| CAM-02 | Disable `Minecraft.smartCull` while active and restore on exit | `Freecam.onEnable` / `onDisable` | `done` | Live via `CAM_DETACH_DISABLE_SMART_CULL` (`#673`). |
| CAM-03 | Force & lock `Options.cameraType = FIRST_PERSON` while active; restore `rememberedF5` on full exit (preserved across tripod switches) | `Freecam.onEnable` / `onDisabled`, `OptionsMixin` | `done` | Live via `CAM_DETACH_LOCK_FIRST_PERSON` (`#673`). |
| CAM-04 | `FlightMode.DEFAULT` static velocity, `1.5x` sprint, `sin(45)` diagonal, zero drift, no gravity/water/ladder slowdown | `Motion.doMotion`, `FreeCamera` | `done` | Pure-Blood, `@budget(max_heap_allocs: 0)`, tested. |
| CAM-05 | `FlightMode.CREATIVE` independent H/V speed (`/10`), `2x` sprint, `3x` vertical impulse, `0.98` input scale, `0.91` XZ drag, `0.6` Y drag | `FreeCamera.doMotion`, `LivingEntityMixin.onGetMovementSpeed`, `Player.travel` | `done` | Pure-Blood, `@budget(max_heap_allocs: 0)`, tested against `26.4.1` bytecode constants. |
| CAM-06 | `Pose.SWIMMING` `0.6 x 0.6 x 0.6` box, eye height `0.4`, `getSwimmingY` matching player eye height | `FreeCamera`, `FreecamPosition` | `done` | Uses `WorldRead.player_eye_height` with pose-flag fallback. |
| CAM-07 | No entity collision/push, no fall-damage sound, no water splash/submersion sound, no piston push when `ignoreAll` | `FreeCamera`, `EntityMixin.onPushAwayFrom` | `done` | Inherent: pure-Blood camera (no fake `AbstractClientPlayer` spawned in `ClientLevel`). |
| CAM-08 | `Initial Perspective` (`INSIDE`, `FIRST_PERSON` `+0.4`, `THIRD_PERSON` `-4.0`, `THIRD_PERSON_MIRROR` mirror + `-4.0`) with `0.1`-step collision stop | `FreeCamera.applyPerspective` | `done` | `alwaysCheck` bypasses `ignoreAll` so it stops at solid blocks as documented. |
| CAM-09 | Block collision: `ignoreAll`, `ignoreTransparent` (10 classes), `ignoreOpenable` (8 classes), `ignoreCustom` (IDs + regex `find`), swept AABB | `CollisionPredicates`, `BlockStateBaseMixin` | `done` | Verified against all 388 `26.4.1` block classes + `MarrowBlockBases`. Uses `WorldRead.block_facts`/`block_boxes`/`block_class_name`/`block_state_name` + 256-slot cache + substepping + ReDoS-safe Thompson NFA. |
| CAM-10 | Tripod slots `#1..#9`, per-dimension-type `TripodRegistry`, unloaded-chunk reset, direct slot switching, `resetCamera`, clear on disconnect | `TripodSlot`, `TripodRegistry`, `Freecam` | `done` | Uses exact floor division in `chunk_pos_of` (fixes upstream negative-coord truncation) and `WorldRead.is_loaded`. |
| CAM-11 | Pause camera physics while singleplayer is paused (`Minecraft.isPaused()`, incl. `OptionsScreen` / `F3+Esc`) | `ClientLevel` / `Minecraft.isPaused` | `done` | Live via `marrow.CAMERA_FLAG_PAUSED` (`#656`). |

## 4. Visuals & Rendering (11 / 11 applicable, 1 n/a)

| ID | Feature | Upstream Source | Status | Notes |
| --- | --- | --- | --- | --- |
| VIS-01 | Hide first-person hand when `!showHand` | `GameRendererMixin.onRenderItemInHand` | `done` | Live via `Gpu.set_hand_hidden`. |
| VIS-02 | Hide vanilla block selection outline when `!allowInteract && !playerControl` | `GameRendererMixin.onShouldRenderBlockOutline` | `done` | Live via `Gpu.set_block_outline_hidden`. |
| VIS-03 | Show/hide local player body at original position (`showPlayer`) | `LevelExtractorMixin`, `EntityRenderDispatcherMixin` | `done` | Live via `CAM_DETACH_SHOW_LOCAL_PLAYER` (`#673`). |
| VIS-04 | Team-colored glowing outline on local player (`outlinePlayer` + `KEY_OUTLINE_TOGGLE`) | `EnablePlayerOutlineMixin` | `done` | Live via `CAM_DETACH_OUTLINE_LOCAL_PLAYER` (`#673`, renders through walls via Renderpearl `entityOutlineTarget`). |
| VIS-05 | Suppress local player nametag in inventory screen while detached | `AvatarRendererMixin` | `done` | Live via `Mc264DetachedCamera.shouldHideAvatarNameDisplay` (`#673`). |
| VIS-06 | First-person hand rotation, bob (`xBob`/`yBob`), and packed light shading from detached camera when `showHand == true` | `FirstPersonHandRotationMixin`, `FirstPersonHandShadingMixin` | `done` | Live via `CAM_DETACH_HAND_FOLLOW_CAMERA` + `x_bob_o/y_bob_o/x_bob/y_bob` (`#673`). |
| VIS-07 | Full Brightness (`LightmapRenderState.brightness = 16.0f`) | `FullBrightMixin` | `done` | Live via `Gpu.set_lightmap_brightness(LIGHTMAP_BRIGHTNESS_MAX)` / `LIGHTMAP_BRIGHTNESS_INHERIT` (`#673`). |
| VIS-08 | Hide submersion fog (water, lava, powder snow -> `FogType.NONE`) when `!showSubmersion` | `CameraMixin.onGetSubmersionType` | `done` | Live via `CAM_DETACH_HIDE_SUBMERSION_FOG` (`#673`). |
| VIS-09 | Hide `26.4` in-block suffocation overlay while flying through blocks | `InBlockOverlayMixin` (`v1.6.1` #684) | `done` | Live via `CAM_DETACH_HIDE_IN_BLOCK_OVERLAY` (`#673`). |
| VIS-10 | Hide equipped-item HUD texture overlays (pumpkin blur, powder snow, etc.) | `HudItemOverlayMixin` | `done` | Live via `Ui.set_hud_suppress(HUD_SUPPRESS_TEXTURE_OVERLAY)` (`#673`). |
| VIS-11 | HUD corresponds to `mc.player` (not camera) | `HudPlayerMixin` | `done` | Preserved natively because `mc.getCameraEntity() == mc.player`. |
| VIS-12 | Iris hand/shadow mixins | `IrisHandRendererMixin`, `IrisShadowRendererMixin` | `n/a` | Standalone Marrow does not load Iris (and `IrisShadowRendererMixin` is `<1.21.9` only). |

## 5. Input, Player Control, Interactions & Lifecycle (12 / 12)

| ID | Feature | Upstream Source | Status | Notes |
| --- | --- | --- | --- | --- |
| INP-01 | Detach player movement input to dummy `ClientInput` (preserving `shift` on detach); restore on `Control Player` or exit | `Freecam.preTick` / `switchControls` / `updateDummyInput` | `done` | Live via `INPUT_CAP_MOVEMENT \| INPUT_CAP_KEEP_SNEAK` (`#673`). |
| INP-02 | Redirect mouse look (`MouseHandler.turnPlayer` -> `Entity.turn`) to free camera while `!playerControl` | `EntityMixin.onChangeLookDirection` | `done` | Live via `INPUT_CAP_LOOK` + `Input.take_captured_look()` drained on both `on_client_tick` and `on_frame_begin` (`#673`). |
| INP-03 | Physical sneak key for camera descent + freeze logical `ToggleKeyMapping` state on `keyShift` | `KeyStateHolder`, `KeyboardInputMixin`, `KeyMappingMixin` | `done` | Live via `Input.action_raw_down(ACTION_SNEAK)` + `INPUT_CAP_FREEZE_SNEAK_TOGGLE` (`#673`). |
| INP-04 | `freezePlayer` (prevent client-side local player motion while `!playerControl`; never spoof server packets) | `EntityMixin` (`setDeltaMovement`, `moveRelative`, `setPos`, `setPosRaw`) | `done` | Live via `INPUT_CAP_FREEZE_LOCAL_PLAYER` (bypasses server `handleMovePlayer`, `#673`). |
| INT-01 | Block `startAttack`, `continueAttack`, `pickBlockOrEntity`, `useItemOn`, `interact` when `!allowInteract && !playerControl` | `MinecraftMixin`, `MultiPlayerGameModeMixin` | `done` | Live via `INPUT_CAP_BLOCK_INTERACT` (`#673`). |
| INT-02 | Prevent interacting with or attacking `mc.player` (self-target guard) | `MultiPlayerGameModeMixin.onInteractEntity` / `onAttackEntity` | `done` | Live via `INPUT_CAP_BLOCK_SELF_TARGET` (`#673`). |
| INT-03 | `InteractionMode` `CAMERA` vs `PLAYER` pick source (server reach stays authoritative) | `HitTargetSourceMixin`, `LocalPlayerMixin` | `done` | Live via `CAM_DETACH_PICK_FROM_CAMERA` (`#673`). |
| LIF-01 | `disableOnDamage` (non-creative damage disables Freecam) | `LivingEntityMixin.onSetHealth` | `done` | Live via `PlayerVitals.health` drop + `WorldRead.client_damage_events` (`CLIENT_DMG_KIND_DAMAGE_EVENT`, `#666`). |
| LIF-02 | Disable on respawn / dimension switch (keep per-dimension tripods) | `ClientPacketListenerMixin.onPlayerRespawn` | `done` | Live via `dim`/`dim_epoch`, `PLAYER_FLAG_DEAD` transition, and wrapping `u16` `camera_state_respawn_seq` (`#673`). |
| LIF-03 | Disable & clear all tripods on disconnect / world swap / shutdown | `MinecraftMixin.onDisconnect`, `Freecam.onDisconnect` | `done` | Live via `player_vitals.is_none()`, `world_epoch` swap, `on_shutdown`, and host per-slot auto-reset. |
| LIF-04 | Multiplayer server restriction check (singleplayer & hosted LAN exempt) | `Freecam.isRestrictedOnServer` | `done` | Live via `Ui.server_address`. Also fixes upstream's early-return bug so newly restricted active sessions force-disable cleanly. |
| LIF-05 | `LocalPlayer.isControlledCamera()` stays `true` | `LocalPlayerMixin.onIsCamera` | `done` | Preserved natively because `mc.getCameraEntity() == mc.player`. |

## 6. GUI, Notifications, Commands, Assets & Localization (6 / 6)

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| UI-01 | Native `Freecam Options` screen (7 collapsible categories, inline keybind capture/rebind, sliders, toggles, cyclers, editable string lists, regex error, dependencies, tooltips, per-row `R`, `Reset`/`Cancel`/`Done`, two-step `Escape`, `ui.high_contrast`, HUD exclusion) | `done` | `config_screen.blood` using `kit_vanilla`. |
| UI-02 | Mod Menu integration (`MCAT` metadata, `has_config_screen: true`, `SCREEN_EVENT_OPEN_CONFIG` over title/pause/in-world, `modmenu.descriptionTranslation.freecam`) | `done` | `marrow.blood` + `on_screen_lifecycle`. |
| UI-03 | Actionbar notifications (`enabled`, `disabled`, `tripod.open`, `tripod.close`, `tripod.reset`, `restricted.server`) | `done` | Localized via `Assets.localize` + `Ui.add_client_message(..., CLIENT_MSG_ACTIONBAR)`. |
| UI-04 | Declarative client Brigadier `/freecam [config\|toggle\|status\|reload\|reset]` | `done` | Marrow-native convenience addition (client-only, never sent to server). |
| AST-01 | Mod icon `assets/freecam/icon.png` (256x256) | `done` | Rasterized from upstream `branding/src/main/icon.svg` (`#002a36` / `#00607c`). |
| AST-02 | All 18 upstream locales (`ar_sa`, `de_de`, `en_us`, `es_mx`, `fa_ir`, `fr_fr`, `it_it`, `ja_jp`, `ko_kr`, `pl_pl`, `pt_br`, `pt_pt`, `ru_ru`, `sv_se`, `tr_tr`, `uk_ua`, `zh_cn`, `zh_tw`) | `done` | 100 keys each (1,800 `mloc2` entries total), 0 empty values, 0 em dashes. |

## Summary Counts

- **Total rows:** `73` (`72` `done`, `0` `blocked`, `1` `n/a`, `0` `todo`)
- **Applicable parity:** `72 / 72` (`100%`)
