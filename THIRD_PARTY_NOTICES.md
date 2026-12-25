# Third-Party Notices

This repository (`MarrowMC/freecam`) is an **unofficial Marrow port** of
[MinecraftFreecam/Freecam](https://github.com/MinecraftFreecam/Freecam). It is
not made by, endorsed by, or affiliated with `hashalite`, Matt Sturgeon, or the
`MinecraftFreecam` project.

## Upstream Provenance

- **Project:** Freecam (`net.xolt.freecam`, mod ID `freecam`)
- **Repository:** https://github.com/MinecraftFreecam/Freecam
- **Homepage:** https://minecraftfreecam.github.io
- **Authors:** `hashalite`, Matt Sturgeon, and contributors (including Crowdin translators)
- **Latest release tag:** `v1.6.1` (`0ae7c2156325afc8bd7b1c7a0241b767fdbd6b04`, 2026-12-10, Minecraft `26.4`)
- **Pinned commit:** `807d14aba855756b11df9ab79ca9c0890f23a437` (`main`, 2026-12-20; `v1.6.1` plus Korean `ko_KR` translations)
- **License:** MIT (verbatim copy in `LICENSE-UPSTREAM`, git blob SHA `cfe1dafe0694925a1d6a09176c6ca26dbe65ca01`)

## Imported and Derived Upstream Assets

- `assets/freecam/icon.png` (256x256 RGBA PNG): rasterized cleanly from upstream
  `branding/src/main/icon.svg` using upstream `branding/build.gradle.kts` colors
  (background `#002a36`, foreground `#00607c`), MIT.
- `assets/freecam/lang/*.json` (18 locales: `ar_sa`, `de_de`, `en_us`, `es_mx`,
  `fa_ir`, `fr_fr`, `it_it`, `ja_jp`, `ko_kr`, `pl_pl`, `pt_br`, `pt_pt`,
  `ru_ru`, `sv_se`, `tr_tr`, `uk_ua`, `zh_cn`, `zh_tw`): flattened from upstream
  `i18n/src/main/<locale>/{config,keybinds,messages,metadata}.toml` (MIT), with
  `freecam.mod.description` mapped to `modmenu.descriptionTranslation.freecam`
  and lowercase `TBL_KEYBIND` aliases added for `key.freecam.control_player.toggle`
  and `key.freecam.outline_player.toggle`.

## Exclusions and Clean-Room Scope

- All `.blood` source files are clean-room implementations written for standalone
  Marrow and Blood `0.0.22`. No upstream Java, Kotlin, Gradle, or CI code is copied
  or executed.
- Upstream Gradle wrapper scripts (`gradlew`, `gradlew.bat`, Apache-2.0) and
  `gradle-wrapper.jar` are excluded.
- Upstream bundled `Cloth Config` and `MixinExtras` dependencies are excluded;
  the configuration screen is implemented natively with Marrow's `kit_vanilla`.
- Loader-specific metadata translation keys (`fml.menu.mods.info.description.freecam`
  and `neoforge.screen.mods.info.description.freecam`) are omitted.
- No nested non-permissive license, sound, font, or texture files exist in the
  pinned upstream repository.
