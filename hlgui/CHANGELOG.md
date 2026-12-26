# Changelog

## [Unreleased]

- Added 6 `@[nogc]` Material 3 Expressive H & HV theme presets at indices `11..16` (`theme_h_daylight()`, `theme_h_obsidian()`, `theme_hv_daylight()`, `theme_hv_midnight()`, `theme_h_wave()`, `theme_h_workbench()`, bringing `theme_preset_count()` to `17`) with slug/alias resolution and matching `ThemeStyle` tokens (`src/theme.hln`, `src/lib.hln`).
- Added expressive pill widget radii when `@theme.corner_radius >= 16` (leaving all 11 legacy presets pixel-unchanged), added `Ui.header_bar_branded(mark, title, subtitle)` with automatic `"HV"` monogram detection in `Ui.header_bar`, and defaulted `examples/demo.hln` to `H Obsidian` (`src/ui.hln`, `examples/demo.hln`).
- Shipped 7 reusable external `.toml` theme packs under `themes/` (`h-daylight.toml`, `h-obsidian.toml`, `hv-daylight.toml`, `hv-midnight.toml`, `h-wave.toml`, `h-workbench.toml`, `h-studio-hub.toml`) verified by `tests/hlgui_test.hln`.
- Added structural `ThemeStyle` tokens (`border_width`, `panel_padding`, `item_gap`, `shadow_blur`, `heading_font`, `body_font`, `show_accent_bar`), `ThemePack`, `Ui.set_style` / `Ui.begin_frame_styled` / `Ui.begin_frame_pack`, and TOML/JSON external theme loading, serialization, and XDG/APPDATA theme discovery (`src/theme_io.hln`).
- Added 6 `@[nogc]` theme presets (`theme_cinema()`, `theme_bauhaus()`, `theme_linen()`, `theme_telemetry()`, `theme_bento()`, `theme_monochrome()`) alongside unified preset lookup/cycling helpers (`theme_preset_count`, `theme_by_index`, `theme_preset_name`, `theme_preset_slug`, `theme_index_from_name`, `theme_by_name`, `theme_list_help`) in `theme.hln`, re-exported from `ui.hln` and `lib.hln`.
- Updated `Ui` controls (`header_bar`, `badge`, `tabs`, `button`, `compact_button`, `accent_button`) to adapt corner radius to `@theme.corner_radius` (preserving existing `10px` presets while supporting sharp `0px` Bauhaus, `4px` Telemetry/Monochrome, `12px` Cinema, and `14px` Bento geometry).
- Added `theme_midnight()` (deep obsidian slate palette with luminous cyan/indigo accents) and `theme_warm_paper()` (warm editorial off-white palette with forest green accents) in `theme.hln`, re-exported from `ui.hln`.
- Added dashboard and data-visualization widgets on `Ui` (`widgets_ext.hln` + `ui.hln`): `stat_card`, `pill_tag`, `stacked_bar`, `donut_chart`, `treemap`, `node_graph`, and `search_input`, along with the `BarSegment`, `TreemapItem`, `GraphNode`, and `GraphEdge` data structs.
- Added headless unit and pixel-readback tests covering the new themes and dashboard visualization widgets.

## 0.2.0

- Split low-level rendering/typography/GPU detection into `hlgraphics` and Wayland/X11 windowing into `hlwin`, linked in `h.toml` via `hlpkg`.
- Upgraded visual styling with anti-aliased FreeType typography (with 8x8 fallback), linear gradients, feathered SDF shadows, crisp top highlights, anti-aliased checkmarks, cursor shapes, and modern dark/light themes.
- Added new immediate-mode widgets: `header_bar`, `badge`, `tabs`, `toggle`, `columns`, `panel_w`, `kv_row`, `compact_button`, and `gradient_preview`.
- Added XWayland / X11 support (`--backend=auto|wayland|xwayland|x11` and `HLGUI_BACKEND`) alongside double-buffered Wayland SHM.
- Added interactive GPU & WSI Inspector tab displaying live Vulkan hardware detection and NVIDIA (proprietary & NVK), Intel (ANV), and AMD (RADV) WSI quirk policies.
- Added live **Shaders & Physics** tab linking `hlshaders` via `hlpkg` onto `hlgraphics/vk`: 64-step 3D SDF raymarched Liquid Mercury metaballs, 4-octave Gerstner 3D Ocean waves, `@[nogc]` Verlet 3D Cloth physics with Cook-Torrance GGX PBR, and switchable PBR materials.

## 0.1.0

- Initial `hlgui` prototype written in H (`src/color.hln`, `src/font8x8.hln`, `src/canvas.hln`, `src/wayland.hln`, `src/ui.hln`, `examples/demo.hln`).
- Added `@[nogc]` 2D SDF framebuffer renderer, native Linux Wayland AF_UNIX client (`wl_shm` + `xdg-shell` + `wl_seat`), immediate-mode widget toolkit, headless PPM export, and unit tests.
