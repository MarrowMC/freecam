# Freecam Parity Manifest (`PARITY.md`)

- **Mod ID / Repo:** `freecam` (`https://github.com/MarrowMC/freecam`, `side: .Client`, resource namespace `freecam`)
- **Upstream:** [`MinecraftFreecam/Freecam`](https://github.com/MinecraftFreecam/Freecam) (MIT, authors `hashalite`, Matt Sturgeon, and contributors)
- **Upstream release tag:** `v1.6.1` (`0ae7c2156325afc8bd7b1c7a0241b767fdbd6b04`, 2026-12-10, Minecraft `26.4`)
- **Pinned upstream commit:** `807d14aba855756b11df9ab79ca9c0890f23a437` (`main`, 2026-12-20; `v1.6.1` plus `ko_KR` translations)
- **License blob SHA:** `cfe1dafe0694925a1d6a09176c6ca26dbe65ca01` (verbatim in `LICENSE-UPSTREAM`)
- **Build variant note:** Upstream `v1.6.1` has a single unified build (no `BuildVariant` or separate `modrinth` / `fair-play` edition; the legacy Modrinth Edition was retired after `1.3.0`). Server restrictions live in `servers.mode` (`NONE`/`WHITELIST`/`BLACKLIST`).
- **Marrow snapshot audited:** `snap-58fc9a0b` (`marrow 0.3.7`, `SDK_SCHEMA_HASH = 0x75E47FD5CE045EB3`, `ABI_SCHEMA_HASH = 0x85489C13272F9C82`, `545` opcodes, `56` primary hooks, `9` ext hooks)
- **Target Minecraft:** `26.4.1` (unmodified vanilla, standalone Marrow)
- **Overall status:** `BLOCKED_ON_CORE` (untagged; do not tag `v0.0.1` or register until every `blocked:*` row below is `done`)

## Non-Applicable Surfaces (0 Upstream Entries)

Upstream Freecam registers **0** blocks, **0** items, **0** creative tabs, **0** recipes, **0** tags/loot tables/advancements/worldgen/biomes/dimensions, **0** registered entity types (only a client-side `FreeCamera` subclass of `AbstractClientPlayer` with ID `-420` / `-420 - slot`), **0** mob effects, **0** fluids, **0** particles, **0** sounds, **0** network packets (strictly client-only), and **0** upstream commands.

## 1. Key Bindings (5 / 5)

| ID | Upstream Binding | Default | Category | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| KB-01 | `key.freecam.toggle` (`KEY_TOGGLE`) | `F4` (GLFW `293`, SDL3 `61`) | `key.category.freecam.controls` | `done` | `TBL_KEYBIND` `freecam:toggle`, `KEYCTX_INGAME`, `ComboKeyState` (`maxHoldTicks = 10`, tap on release, hold + hotbar `1..9` for tripods). Guards `F3+F4`. |
| KB-02 | `key.freecam.controlPlayer.toggle` (`KEY_CONTROL_PLAYER`) | Unbound (`0`) | `key.category.freecam.controls` | `done` | Registered as `freecam:control_player.toggle` (lowercase for `Identifier.tryParse`); all 18 locales include both upstream and lowercase alias keys. |
| KB-03 | `key.freecam.tripod.reset` (`KEY_TRIPOD_RESET`) | Unbound (`0`) | `key.category.freecam.controls` | `done` | `TBL_KEYBIND` `freecam:tripod.reset`, hold + hotbar `1..9` resets that tripod slot. |
| KB-04 | `key.freecam.config.open` (`KEY_CONFIG_GUI`) | Unbound (`0`) | `key.category.freecam.controls` | `done` | `TBL_KEYBIND` `freecam:config.open`, opens native `Freecam Options`. |
| KB-05 | `key.freecam.outlinePlayer.toggle` (`KEY_OUTLINE_TOGGLE`) | Unbound (`0`) | `key.category.freecam.controls` | `done` | Registered as `freecam:outline_player.toggle` with alias in all 18 locales. Toggles `outline_enabled` (live outline render tracked under `VIS-04`). |
| KB-06 | Hotbar slot suppression while holding `KEY_TOGGLE` or `KEY_TRIPOD_RESET` (`MinecraftMixin.onHandleInputEvents`) | N/A | In-game | `done` | `HOOK_INPUT` matches rebound `key.hotbar.1..9` from `Input.keybinds` catalog and calls `Core.cancel_event()`. |

## 2. Configuration Options (25 / 25 persisted + JSON codec)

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
| CFG-12 | `visual.showPlayer` | `bool` | `true` | `done` | Persisted & in GUI; live render tracked in `VIS-03`. |
| CFG-13 | `visual.showHand` | `bool` | `false` | `done` | Persisted, in GUI, and live via `Gpu.set_hand_hidden`. |
| CFG-14 | `visual.fullBright` | `bool` | `false` | `done` | Persisted & in GUI; live lightmap tracked in `VIS-07`. |
| CFG-15 | `visual.showSubmersion` | `bool` | `false` | `done` | Persisted & in GUI; live fog tracked in `VIS-08`. |
| CFG-16 | `visual.outlinePlayer` | `bool` | `false` | `done` | Disabled in GUI when `showPlayer == false`; live outline tracked in `VIS-04`. |
| CFG-17 | `utility.disableOnDamage` | `bool` | `true` | `done` | Persisted, in GUI, and live via `PlayerVitals.health` drop. |
| CFG-18 | `utility.freezePlayer` | `bool` | `false` | `done` | Persisted & in GUI; live freeze tracked in `INP-04`. |
| CFG-19 | `utility.allowInteract` | `bool` | `false` | `done` | Persisted & in GUI; live veto tracked in `INT-01`. |
| CFG-20 | `utility.interactionMode` | `CAMERA` / `PLAYER` | `CAMERA` | `done` | Persisted & in GUI; live pick source tracked in `INT-03`. |
| CFG-21 | `servers.mode` | `NONE` / `WHITELIST` / `BLACKLIST` | `NONE` | `done` | Enforced live via `Ui.server_address`. |
| CFG-22 | `servers.whitelist` | `Vec<str>` | `[]` | `done` | Shown when `mode == WHITELIST`; trimmed case-insensitive match. |
| CFG-23 | `servers.blacklist` | `Vec<str>` | `[]` | `done` | Shown when `mode == BLACKLIST`; trimmed case-insensitive match. |
| CFG-24 | `notification.notifyFreecam` | `bool` | `true` | `done` | Gates enable/disable/restricted actionbar messages. |
| CFG-25 | `notification.notifyTripod` | `bool` | `true` | `done` | Gates tripod open/close/reset/restricted actionbar messages. |
| CFG-26 | `config/freecam.bcfg` + `ModConfigDTO` JSON codec + corrupt-input recovery | Persistence | N/A | `done` | `load_config`/`save_config` + `encode_config_json`/`parse_config_json` (ignores unknown fields, rejects malformed JSON safely). |

## 3. Camera, Flight Physics, Collision & Tripods

| ID | Feature | Upstream Source | Status | Notes |
| --- | --- | --- | --- | --- |
| CAM-01 | Detached camera pose & rotation applied to live `Camera` (zero eye-height lerp jump, 3D audio listener follows `Camera`) | `Freecam.onEnable`, `FreeCamera`, `CameraMixin.onSetEntity` | `blocked:GAP-FC-01` | Blood computes exact interpolated eye pose and calls `Gpu.set_camera`; `mc264` never reads `RenderFrameSync.getActiveOverride()` / `HF_OUT_FREECAM_*`. |
| CAM-02 | Disable `Minecraft.smartCull` while active and restore on exit | `Freecam.onEnable` / `onDisable` | `blocked:GAP-FC-01` | Computed in `HostCameraIntent.disable_smart_cull`; no SDK op in `snap-58fc9a0b`. |
| CAM-03 | Force & lock `Options.cameraType = FIRST_PERSON` while active; restore `rememberedF5` on full exit (preserved across tripod switches) | `Freecam.onEnable` / `onDisabled`, `OptionsMixin` | `blocked:GAP-FC-01` | `remembered_f5` & `lock_first_person` tracked in `FreecamController`; no SDK setter/lock. |
| CAM-04 | `FlightMode.DEFAULT` static velocity, `1.5x` sprint, `sin(45)` diagonal, zero drift, no gravity/water/ladder slowdown | `Motion.doMotion`, `FreeCamera` | `done` | Pure-Blood, `@budget(max_heap_allocs: 0)`, tested. |
| CAM-05 | `FlightMode.CREATIVE` independent H/V speed (`/10`), `2x` sprint, `3x` vertical impulse, `0.98` input scale, `0.91` XZ drag, `0.6` Y drag | `FreeCamera.doMotion`, `LivingEntityMixin.onGetMovementSpeed`, `Player.travel` | `done` | Pure-Blood, `@budget(max_heap_allocs: 0)`, tested against `26.4.1` bytecode constants. |
| CAM-06 | `Pose.SWIMMING` `0.6 x 0.6 x 0.6` box, eye height `0.4`, `getSwimmingY` matching player eye height | `FreeCamera`, `FreecamPosition` | `done` | Uses `WorldRead.player_eye_height` with pose-flag fallback. |
| CAM-07 | No entity collision/push, no fall-damage sound, no water splash/submersion sound, no piston push when `ignoreAll` | `FreeCamera`, `EntityMixin.onPushAwayFrom` | `done` | Inherent: pure-Blood camera (no fake `AbstractClientPlayer` spawned in `ClientLevel`). |
| CAM-08 | `Initial Perspective` (`INSIDE`, `FIRST_PERSON` `+0.4`, `THIRD_PERSON` `-4.0`, `THIRD_PERSON_MIRROR` mirror + `-4.0`) with `0.1`-step collision stop | `FreeCamera.applyPerspective` | `done` | `alwaysCheck` bypasses `ignoreAll` so it actually stops at solid blocks as documented. |
| CAM-09 | Block collision: `ignoreAll`, `ignoreTransparent` (10 classes), `ignoreOpenable` (8 classes), `ignoreCustom` (IDs + regex `find`), swept AABB | `CollisionPredicates`, `BlockStateBaseMixin` | `done` | Verified against all 388 `26.4.1` block classes + `MarrowBlockBases`. Uses `WorldRead.block_facts`/`block_boxes`/`block_class_name`/`block_state_name` + 256-slot cache + substepping + ReDoS-safe Thompson NFA. |
| CAM-10 | Tripod slots `#1..#9`, per-dimension-type `TripodRegistry`, unloaded-chunk reset, direct slot switching, `resetCamera`, clear on disconnect | `TripodSlot`, `TripodRegistry`, `Freecam` | `done` | Uses exact floor division in `chunk_pos_of` (fixes upstream negative-coord truncation) and `WorldRead.is_loaded`. |
| CAM-11 | Pause camera physics while singleplayer is paused (`Minecraft.isPaused()`, incl. `OptionsScreen` / `F3+Esc`) | `ClientLevel` / `Minecraft.isPaused` | `blocked:GAP-VIS-01` | Currently checks `ui.mc_pause_screen && server_ip.is_empty()`; awaits Pillar J `GAP-VIS-01` (referenced in `GAP-FC-06`). |

## 4. Visuals & Rendering

| ID | Feature | Upstream Source | Status | Notes |
| --- | --- | --- | --- | --- |
| VIS-01 | Hide first-person hand when `!showHand` | `GameRendererMixin.onRenderItemInHand` | `done` | Live via `Gpu.set_hand_hidden`. |
| VIS-02 | Hide vanilla block selection outline when `!allowInteract && !playerControl` | `GameRendererMixin.onShouldRenderBlockOutline` | `done` | Live via `Gpu.set_block_outline_hidden`. |
| VIS-03 | Show/hide local player body at original position (`showPlayer`) | `LevelExtractorMixin`, `EntityRenderDispatcherMixin` | `blocked:GAP-FC-02` | `HostCameraIntent.show_player` ready. |
| VIS-04 | Team-colored glowing outline on local player (`outlinePlayer` + `KEY_OUTLINE_TOGGLE`) | `EnablePlayerOutlineMixin` | `blocked:GAP-FC-02` | `HostCameraIntent.outline_player` ready. |
| VIS-05 | Suppress local player nametag in inventory screen while detached | `AvatarRendererMixin` | `blocked:GAP-FC-02` | Included in `GAP-FC-02` (verify when `camera.entity() == mc.player`). |
| VIS-06 | First-person hand rotation, bob (`xBob`/`yBob`), and packed light shading from detached camera when `showHand == true` | `FirstPersonHandRotationMixin`, `FirstPersonHandShadingMixin` | `blocked:GAP-FC-02` | `x_bob`/`y_bob` + `interpolated_hand_bob` computed in Blood; host hook pending. |
| VIS-07 | Full Brightness (`LightmapRenderState.brightness = 16.0f`) | `FullBrightMixin` | `blocked:GAP-FC-03` | Must run before `RenderpearlFrameAccel.shouldSkipLightmapRender`. |
| VIS-08 | Hide submersion fog (water, lava, powder snow -> `FogType.NONE`) when `!showSubmersion` | `CameraMixin.onGetSubmersionType` | `blocked:GAP-FC-03` | `Gpu.set_fog_override` does not change `Camera.getFogType()`. |
| VIS-09 | Hide `26.4` in-block suffocation overlay while flying through blocks | `InBlockOverlayMixin` (`v1.6.1` #684) | `blocked:GAP-FC-03` | `LevelExtractor.getViewBlockingState` -> `null`. |
| VIS-10 | Hide equipped-item HUD texture overlays (pumpkin blur, powder snow, etc.) | `HudItemOverlayMixin` | `blocked:GAP-FC-03` | Additive `HUD_SUPPRESS_TEXTURE_OVERLAY` bit on `Ui.set_hud_suppress`. |
| VIS-11 | HUD corresponds to `mc.player` (not camera) | `HudPlayerMixin` | `done` | Preserved natively by keeping `mc.getCameraEntity() == mc.player` in `GAP-FC-01`. |
| VIS-12 | Iris hand/shadow mixins | `IrisHandRendererMixin`, `IrisShadowRendererMixin` | `n/a` | Standalone Marrow does not load Iris (and `IrisShadowRendererMixin` is `<1.21.9` only). |

## 5. Input, Player Control, Interactions & Lifecycle

| ID | Feature | Upstream Source | Status | Notes |
| --- | --- | --- | --- | --- |
| INP-01 | Detach player movement input to dummy `ClientInput` (preserving `shift` on detach); restore on `Control Player` or exit | `Freecam.preTick` / `switchControls` / `updateDummyInput` | `blocked:GAP-FC-04` | `capture_movement` & `keep_sneak` ready in `HostCameraIntent`. |
| INP-02 | Redirect mouse look (`MouseHandler.turnPlayer` -> `Entity.turn`) to free camera while `!playerControl` | `EntityMixin.onChangeLookDirection` | `blocked:GAP-FC-04` | `apply_entity_turn` / `apply_turn_deg` ready in `camera.blood`. |
| INP-03 | Physical sneak key for camera descent + freeze logical `ToggleKeyMapping` state on `keyShift` | `KeyStateHolder`, `KeyboardInputMixin`, `KeyMappingMixin` | `blocked:GAP-FC-04` | Physical sneak read is `done` via `Input.action_raw_down(ACTION_SNEAK)`; freezing `keyShift.setDown` awaits `GAP-FC-04`. |
| INP-04 | `freezePlayer` (prevent client-side local player motion while `!playerControl`; never spoof server packets) | `EntityMixin` (`setDeltaMovement`, `moveRelative`, `setPos`, `setPosRaw`) | `blocked:GAP-FC-04` | `HostCameraIntent.freeze_player` ready; server-authoritative teleports must still apply. |
| INT-01 | Block `startAttack`, `continueAttack`, `pickBlockOrEntity`, `useItemOn`, `interact` when `!allowInteract && !playerControl` | `MinecraftMixin`, `MultiPlayerGameModeMixin` | `blocked:GAP-FC-05` | `HostCameraIntent.block_interact` ready. |
| INT-02 | Prevent interacting with or attacking `mc.player` (self-target guard) | `MultiPlayerGameModeMixin.onInteractEntity` / `onAttackEntity` | `blocked:GAP-FC-05` | `HostCameraIntent.block_self_target` ready. |
| INT-03 | `InteractionMode` `CAMERA` vs `PLAYER` pick source & `LocalPlayer.getViewXRot/YRot` (server reach stays authoritative) | `HitTargetSourceMixin`, `LocalPlayerMixin` | `blocked:GAP-FC-05` | `HostCameraIntent.pick_from_camera` ready. |
| LIF-01 | `disableOnDamage` (non-creative health drop disables Freecam) | `LivingEntityMixin.onSetHealth` | `done` | Live via `PlayerVitals.health` + `game_mode != GAME_MODE_CREATIVE`. (Optional same-tick damage+heal refinement via Pillar J `GAP-VIS-03`.) |
| LIF-02 | Disable on respawn / dimension switch (keep per-dimension tripods) | `ClientPacketListenerMixin.onPlayerRespawn` | `blocked:GAP-FC-06` | Cross-dimension (`dim`/`dim_epoch`) and death->alive transitions are `done`; same-dimension non-death `ClientboundRespawnPacket` needs `respawn_seq` (`GAP-FC-06`). |
| LIF-03 | Disable & clear all tripods on disconnect / world swap / shutdown | `MinecraftMixin.onDisconnect`, `Freecam.onDisconnect` | `done` | Live via `player_vitals.is_none()`, `world_epoch` swap, and `on_shutdown`. |
| LIF-04 | Multiplayer server restriction check (singleplayer & hosted LAN exempt) | `Freecam.isRestrictedOnServer` | `done` | Live via `Ui.server_address`. Also fixes upstream's early-return bug so newly restricted active sessions force-disable cleanly. |
| LIF-05 | `LocalPlayer.isControlledCamera()` stays `true` | `LocalPlayerMixin.onIsCamera` | `done` | Preserved natively when `mc.getCameraEntity() == mc.player` (`GAP-FC-01`). |

## 6. GUI, Notifications, Commands, Assets & Localization

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| UI-01 | Native `Freecam Options` screen (7 collapsible categories, inline keybind capture/rebind, sliders, toggles, cyclers, editable string lists, regex error, dependencies, tooltips, per-row `R`, `Reset`/`Cancel`/`Done`, two-step `Escape`, `ui.high_contrast`, HUD exclusion) | `done` | `config_screen.blood` using `kit_vanilla`. |
| UI-02 | Mod Menu integration (`MCAT` metadata, `has_config_screen: true`, `SCREEN_EVENT_OPEN_CONFIG` over title/pause/in-world, `modmenu.descriptionTranslation.freecam`) | `done` | `marrow.blood` + `on_screen_lifecycle`. |
| UI-03 | Actionbar notifications (`enabled`, `disabled`, `tripod.open`, `tripod.close`, `tripod.reset`, `restricted.server`) | `done` | Localized via `Assets.localize` + `Ui.add_client_message(..., CLIENT_MSG_ACTIONBAR)`. |
| UI-04 | Declarative client Brigadier `/freecam [config\|toggle\|status\|reload\|reset]` | `done` | Marrow-native convenience addition (client-only, never sent to server). |
| AST-01 | Mod icon `assets/freecam/icon.png` (256x256) | `done` | Rasterized from upstream `branding/src/main/icon.svg` (`#002a36` / `#00607c`). |
| AST-02 | All 18 upstream locales (`ar_sa`, `de_de`, `en_us`, `es_mx`, `fa_ir`, `fr_fr`, `it_it`, `ja_jp`, `ko_kr`, `pl_pl`, `pt_br`, `pt_pt`, `ru_ru`, `sv_se`, `tr_tr`, `uk_ua`, `zh_cn`, `zh_tw`) | `done` | 100 keys each (1,800 `mloc2` entries total), 0 empty values, 0 em dashes. |

## Summary Counts

- **Total rows:** `73` (`52` `done`, `20` `blocked`, `1` `n/a`)
- **Blocked breakdown:** `GAP-FC-01` (3), `GAP-FC-02` (4), `GAP-FC-03` (4), `GAP-FC-04` (4), `GAP-FC-05` (3), `GAP-FC-06` (1), `GAP-VIS-01` (1).
- **Open `todo` / stubs:** `0`.
