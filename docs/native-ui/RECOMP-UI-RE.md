# mkw-recomp UI: reverse-engineering notes for the native UI rewrite

Date 2026-11-29. Read-only study of `C:\Users\alcmo\Projects\mkw-recomp`, branch `native-ui` (= `release-0.1.20-mkwmp`: upstream `v0.1.20` + 9 commits of ours, `c5da15e`..`10b58db`). Nothing was built or run. Paths are relative to the mkw-recomp repo unless they start with `mkwmp/`. Companion: `docs/native-ui/INGAME-KIT-AUDIT.md` (the mod's own in-game kit).

What I read in full: `ui/launcher/launcher.cpp` entry, main loop, main page and mod options page; `ui/menu/menu.cpp`, `menu.h`, `menu_sdl.cpp`, `menu_look.cpp`, `option_rows.h`, `settings_tabs.h`; `plugin/mkw_plugin.h`, `plugin.h`, `mod_page_ui.cpp`, `ui/launcher/mod_page.cpp`; `core/base/cfg.h`; every launcher module header. Read in part: `settings_tabs.cpp` (Screen, Graphics, Sound, Hacks, tab bar, recorder), `option_rows.cpp` (top, save path), `plugin_overlay.cpp` (top, drawing, API 6), `plugin.c` (UI entries, loader), `cfg.c` (table head), `gfx_present.c` (overlay path), `tools/build/build.py` (`game_id`, sources), `tools/prepare/prepare.py` (step keys). Not read: bodies of `launcher_update.cpp`, `mods.cpp`, `mods_browse.cpp`, `launcher_browse.cpp`, `binds_page.cpp`, `wheel_page.cpp`, `text_entry.cpp`, the Controls/General/Advanced tab bodies, `input.c` beyond the gate functions. Statements about those come from their headers and READMEs.

---

## 0. Findings that change the plan

1. **The game id is safe.** `RT_GAME_ID` hashes only `GEN_FLAGS`, `runtime/cpu/*.h` and `runtime/core/boot/gamelib.h` (`tools/build/build.py:192-202`). No UI file feeds it.
2. **But `tools/build/build.py` must not be edited for UI work.** It is in `COMPILER` (`tools/prepare/prepare.py:243`), which keys the setup's `compile` step (`prepare.py:431-446`). Any byte change there makes every player's setup recompile the game code after the update. The build globs every `.c`/`.cpp` under `runtime/` (`build.py:179-185`) and puts every folder with a header on the include path (`build.py:318`), so new UI files need no build edit. Excluding old files does (see 5.4).
3. **There is already a renderer-independent description of every settings row**: the API 6 recorder (`option_rows.h:114-133`, `settings_tabs.cpp:918-933`). The tab functions make no ImGui call in recorder mode (`option_rows.cpp:95-99`, `settings_tabs.cpp:755`, `binds_page.cpp:274,282`). A new UI can render `MkwSettingRow`s and leave upstream's `tab_*()` functions untouched, which is where upstream's churn is.
4. **The launcher's logic is already mostly split from its drawing.** Setup, update, find-dumps, last-run, tools, libs and child processes are ImGui-free modules with "start + snapshot state" APIs (table in 5.2). The drawing is concentrated in `launcher.cpp` (522 ImGui references of 2415 lines), `mods_browse.cpp` (107), `launcher_browse.cpp` (43), `launcher_players.cpp` (40).
5. **Mod pages are not crash-isolated today.** Only overlay drawings run under `plat_guard_run` (`plugin_overlay.cpp:698-707, 857`). `plugins_tab_draw` (`plugin.c:125-129`) and the launcher's `mod_page_draw` (`ui/launcher/mod_page.cpp:88-98`) call the plugin bare, inside open ImGui stacks.
6. **The start screen runs in a different process from the game** (`core/boot/main.c:771-774`), and there the mod's library is loaded only when the player presses Options, and only `mkw_mod_page` is called (`mod_page.cpp:1-6, 71-82`). Home-screen contributions need a new launcher-side load point and export.
7. **Upstream is at plugin API 4; 5 and 6 are ours** (`git show v0.1.20:runtime/plugin/mkw_plugin.h` says 4). An upstream "API 5" would collide by number. API 7 should stop consuming upstream's number space (see 6.5).

---

## 1. Start screen (`runtime/ui/launcher`)

### 1.1 Process model and entry

| Step | Where |
|---|---|
| `main` decides whether the launcher runs: no `MKW_LAUNCHED`, no `MKW_NO_LAUNCHER=1`, and either `--launcher` / `--gb-install`, or a player build with no linked game code, or `MKW_START_SCREEN=always` | `core/boot/main.c:705-723` |
| `run_launcher`: `cfg_init`, opens `logs/launcher.log`, installs the crash handler, resolves romfs / profile / exefs with the game's own precedence and pushes them in through three setters | `main.c:737-770`, setters `launcher.cpp:2097-2105` |
| `launcher_run()` returns `LAUNCHER_QUIT` 0 / `LAUNCHER_PLAY` 1 / `LAUNCHER_FAILED` 2 | `launcher.h:8-10`, `launcher.cpp:2220-2415` |
| Hand-off to the game: `plat_setenv("MKW_LAUNCHED","1")` then `plat_reexec()`. The game claims its address space in a fresh process; nothing of the launcher survives | `main.c:772-774`, `platform.h:290` |
| Skipped entirely in Steam Big Picture / Gaming Mode unless it has something to say (files missing, re-setup, code mod to build, last run fatal, View/Select held): it then does what Play does and returns `LAUNCHER_PLAY` without a window | `launcher.cpp:2179-2204` |
| No window possible: starts the game anyway if files are there, else a message box | `launcher.cpp:2209-2218` |

The interface between `main.c` and the launcher is 5 functions (`launcher_run`, `launcher_set_romfs/exefs/profile`, `launcher_gb_install`) plus `launcher_refresh_romfs` called back into `main.c` (`main.c:729-735`). That is the first seam.

### 1.2 Window and renderer

- Own SDL3 window with **`SDL_Renderer`** (not the game's Vulkan device), Dear ImGui 1.91.9 with the `imgui_impl_sdl3` + `imgui_impl_sdlrenderer3` back ends (`launcher.cpp:7-8, 44-45, 2238-2239`; version in `third_party/imgui/imgui.h`).
- `open_window` (`launcher.cpp:2029-2085`): app id hint, optional X11 driver for Steam, `SDL_Init(VIDEO)` with a fallback, gamepad (+ haptic for wheels) subsystems, 1280x720 times the display content scale capped at 90 % of the usable area, `RESIZABLE | HIGH_PIXEL_DENSITY | HIDDEN`, fullscreen when started from Steam's console UI, vsync on, minimum 960x540 scaled. The window is shown after frame 1 is drawn (`launcher.cpp:2396`).
- One global state struct `L` (`launcher.cpp:86-124`) and about 15 file statics (`g_gpu`, `g_romfs`, `g_exefs`, `steam_card`, ...).

### 1.3 Main loop (`launcher.cpp:2292-2398`)

Per frame: snapshot `setup_state()`; handle "play after setup"; `SDL_PollEvent` loop (custom `picked_event` for dialog results, quit, gamepad hot-plug, F11 fullscreen, `SDL_ConvertEventToRenderCoordinates`, `ImGui_ImplSDL3_ProcessEvent`); `restyle(menu_look_scale(pixel height))`; NewFrame; backdrop; page switch; page fade; `ImGui::Render`; `opt_save_tick(0)`; clear, `RenderDrawData`, present. Vsync-paced, redraws every frame (no idle wait). Background work is in worker threads / child processes whose state is polled by value each frame.

### 1.4 Pages

A plain enum and a `switch`, no page objects, no stack (`launcher.cpp:84, 2359-2366`). `browse_active()` replaces the current page with the file browser (`launcher.cpp:2358`).

| Page | Function | Lines | Notes |
|---|---|---|---|
| `PAGE_MAIN` | `page_main` | 919-1066 | Left column: logo + title, last-run notice, Play + profile chip, controllers row, Settings / Game files / Mods / Tools / Quit, shortcut card. Update card top right, file state bottom left, Discord + GitHub marks and version bottom right. Logic is inline: Play calls `mods_code_changed`, `setup_start`, `mods_merge_sync`, `mods_before_play` (955-971) |
| `PAGE_SETTINGS` | `page_settings` | 1129-1137 | `panel_begin` + shared `settings_tabs()` + Back row |
| `PAGE_FILES` | `page_files` and helpers | 1139-1498 | Setup steps, source pick, copy/link cards, found dumps, progress, failure card, game folder chooser, GPU card (829-857) |
| `PAGE_MODS` | `page_mods`, `page_mod_options` | 1500-1855 | Installed / GameBanana tabs, import, conflicts modal, per-mod Options (1562-1583, 1673-1674) |
| `PAGE_PLAYERS` | `page_players` | 1119-1127 | Body in `launcher_players.cpp` (ImGui + `players.h` calls mixed) |
| `PAGE_TOOLS` | `page_tools` | 1857-2008 | Saves backup, shortcuts, Add to Steam (+ `steam_art_draw` 630-727), version / check / undo update, report, logs |

Shared page chrome: `panel_begin` (full-window page, content column capped at 1500 px at 1080, title + right note, `launcher.cpp:1080-1102`), `panel_back_row` (1105-1117), `card_begin/end` (498-530), `hot_button` + `eased` hover animation (337-375), `focus_ring`, `play_button`, `menu_item`, `accent_button`, `confirm_modal` (1537). There is no top bar, dock or sidebar concept: the main page is one column.

Test hooks are woven through the file as `getenv("MKW_LAUNCHER_*")` (documented `launcher.cpp:14-36`; `parse_test` 295-311). Upstream's CI / agents use them for screenshots, so a rewrite loses those tests unless it re-implements `MKW_LAUNCHER_SHOT`.

### 1.5 Size and split

`launcher.cpp` is 132 KB / 2415 lines, about 85 static functions, one translation unit holding: the chrome, 6 pages, Steam art rendering, GPU listing, and glue to every logic module. Split around it:

| File | Lines | ImGui refs | Role |
|---|---|---|---|
| `launcher.cpp` | 2415 | 522 | Everything drawn except the items below |
| `mods.cpp` | 955 | 4 | Mods logic (scan, toggle, import, merge, conflicts); only `mods_risk_draw` draws (`mods.cpp:68`) |
| `mods_browse.cpp` | 676 | 107 | GameBanana tab: logic and drawing mixed |
| `launcher_update.cpp` | 517 | 0 | Update check / fetch / apply / revert |
| `launcher_browse.cpp` | 327 | 43 | In-window file browser (drawing + directory listing) |
| `launcher_setup.cpp` | 172 | 0 | `prepare.py` child process, progress parsing |
| `launcher_players.cpp` | 167 | 40 | Profiles page body + player accessors |
| `libs_fetch.cpp` | 112 | 0 | DLSS / FSR library download |
| `mod_page.cpp` | 98 | 1 | Loads a mod's library, calls `mkw_mod_page` |
| `launcher_backdrop/brand/logo/look.cpp` | 88 / 78 / 60 / 76 | drawing | Background, SVG brand marks (nanosvg), logo + intro, palette |
| `launcher_tools/finddumps/lastrun/proc.cpp` | 88 / 84 / 75 / 77 | 0 | Jobs, dump discovery, last-run classification, process spawn |

### 1.6 Input

- Keyboard, mouse: ImGui's SDL3 back end. `NavEnableKeyboard | NavEnableGamepad` (`launcher.cpp:2234`). Gamepad navigation is the back end's own (SDL gamepads), not the game's input layer.
- `hot_button` needs `ImGuiButtonFlags_EnableNav` for the controller to reach drawn buttons (`launcher.cpp:360-364`). Back is Esc or the east face button (`launcher.cpp:1068-1070`). L/R or Q/E switch settings tabs (`settings_tabs.cpp:856-859`).
- Touch: no code of its own. SDL's synthetic mouse events reach ImGui, which only tags the source (`third_party/imgui/backends/imgui_impl_sdl3.cpp:355-383`). No gestures, no kinetic scroll.
- Text: ImGui `InputText`; under Steam's gamepad UI the launcher sets `SDL_HINT_ENABLE_STEAM_SCREEN_KEYBOARD` (`launcher.cpp:2013-2027`). No on-screen keyboard of its own in the launcher.
- File dialogs: SDL's, or the built-in browser where they cannot open (`launcher_browse.h:11-23`).

### 1.7 Fonts, i18n, DPI

- Fonts (`ui/menu/menu_look.cpp`): Roboto Medium embedded with C23 `#embed` (path relative to the file, `menu_look.cpp:20-24`), Noto Sans Arabic (presentation forms only) and a private-use Devanagari syllable font merged in (`menu_look.cpp:28-56`), CJK and Thai glyphs merged from a **system font** found by `plat_font_path` (`menu_look.cpp:113-128`; `platform/linux_sys.c:115`, `win32_sys.c:510`). Base 26 px at 1080 lines; the launcher adds 30, 36 and 60 px bakes (`launcher.cpp:313-324`). The atlas is rebuilt when the scale or the language changes (`menu_look_fonts_stale`, `menu_look.cpp:98`). ImGui 1.91.9 has no shaping: Arabic goes through `ui_bidi.cpp` hooked into `imgui_draw.cpp` (a local patch to third-party code, marked `mkw-recomp:`), Hindi through pre-composed syllables.
- i18n: one catalog keyed by the `UiTextId` enum (`gfx/nvn/host/ui_text.h`), read with `menu_text(id)` in the menu language and `ui_text(id)` in the game language. Sources are gettext files `i18n/ui/*.po` (24 languages + `mkw.pot`), compiled into the binary by `tools/i18n/catalog.py` at build time (`build.py:41-42`). Adding a string means adding an enum id and the catalog entry; our fork already added ids this way (`ui_text.h` +1, every `.po` +4 lines).
- DPI: there is no DPI logic beyond one scalar, `menu_look_scale(h) = max(h, 720) / 1080` on the **pixel** height of the output (`menu_look.cpp:60`). `io.DisplaySize` is set in pixels with framebuffer scale 1 (`launcher.cpp:2341-2342`), mouse events are converted to render coordinates (`launcher.cpp:2332`). The style is `ScaleAllSizes(scale)` from a base style (`launcher.cpp:313-317`). Layout constants are "units at 1080" times `s`.

---

## 2. In-game menu (`runtime/ui/menu`)

### 2.1 Drawing over the game

| Stage | Where |
|---|---|
| Present path builds a `MenuTarget` (instance, device, queue, swapchain format and size, picture rect, HDR flag, VMA) and calls `menu_overlay_frame` **before** recording | `gfx/nvn/host/gfx_present.c:984-990`, struct `ui/menu/menu.h:45-58` |
| `menu_overlay_frame`: lazily creates the ImGui context and the **`imgui_impl_vulkan`** back end (dynamic rendering, own descriptor pool sized `16 + PLUGIN_OVERLAY_SETS`, `ImageCount = 9`), rebuilds fonts on scale / language change, drains input, lays out plugins' overlays, the menu, the perf overlay, notices and the number pad, then `ImGui::Render` and `plugins_overlay_submit` | `menu.cpp:717-817`, back end `menu.cpp:200-229` |
| Returns 0 without touching ImGui when nothing is shown (menu closed, no perf overlay, no notice, no keypad, no plugin overlay) | `menu.cpp:726-737` |
| Plugin textures staged into the present's own command buffer | `gfx_present.c:1003` |
| Optional blit of the game picture for a plugin page | `gfx_present.c:1046-1067` |
| `vkCmdBeginRendering` on the swapchain view (LOAD), `menu_overlay_draw(cb)` = `ImGui_ImplVulkan_RenderDrawData`, end | `gfx_present.c:1072-1090`, `menu.cpp:819-827` |
| HDR10 swapchain: the UI is drawn into an RGBA8 image and composed at paper white | `gfx_present.c:1068-1071, 1086`, `gfx/vk/device/vk_hdr_ui.c` |

ImGui runs only on the present thread under the present lock (`menu.h:17-18`). Layer order inside one frame: plugin overlays (their own draw lists, inserted under ImGui's, `plugin_overlay.cpp:871-885`), then menu, perf overlay, notices, number pad (`menu.cpp:793-801`).

`layout_menu` (`menu.cpp:327-373`): dim rect, one centred window (88 % x 86 %, capped 1400x820 at 1080), title + version, `settings_tabs()`, bottom row Continue / Quit. `menu.cpp` also owns the F10 perf overlay (`menu.cpp:377-715`), which is half the file.

### 2.2 Input capture and gating

- Open state: `g_open` atomic guarded by `open_lock`; `change_open` calls `input_menu(open)` (`menu.cpp:53-72`). `menu_toggle` first asks `plugins_menu_redirect()` (API 6) and refuses while the number pad is up (`menu.cpp:78-83`).
- Window thread: `gfx_window_sdl.c:179` calls `menu_sdl_event`. A plugin overlay with capture gets the event first as an `MkwInputEvent` (`menu_sdl.cpp:56-115`); else F1 toggles, Esc opens, F10 cycles the perf overlay, and while the menu is open a **fixed subset of keys** (`key_of`, `menu_sdl.cpp:23-51`), mouse position / buttons / wheel go into a 256-entry queue (`menu.cpp:87-105`). There is **no text input path** to the runtime's own menu (only the capturing plugin gets `SDL_EVENT_TEXT_INPUT`, `menu_sdl.cpp:78-87`).
- Pad: `pad_events` reads `input_pad_read` and maps Switch buttons to ImGui gamepad keys, left stick to D-pad with hysteresis (`menu.cpp:128-165`).
- Game side: three flags `g_block`, `g_menu`, `g_plugin` in `input/input.c:675-704, 736, 790`; state 1 zeroes the game's input, state 2 waits for release so the closing press does not reach the game (`input_menu` 690, `input_plugin` 698).
- The game keeps running while the menu is open. Suspension exists only through the plugin API (`focus_set`).

### 2.3 Settings rows: how a row is described

Hand-written immediate-mode code over a typed table. Three layers:

1. **`cfg.c` table** (`core/base/cfg.c:33-46`, rows 46-439): `S(key, ini_section, default, values, LIVE|RESTART)`; `values` is `"0|1"`, an enum list, a range `"0..300"`, or NULL for free text. `K`/`KS` rows are known keys without a menu row. Exposed as `CfgMeta` via `cfg_meta` / `cfg_meta_at` (`cfg.h:63-70`).
2. **`option_rows.cpp` widgets** (`option_rows.h:66-105`): `opt_toggle`, `opt_choice` (names parallel to the meta's value list), `opt_choice_list` (caller-built list), `opt_slider`, `opt_slider_auto`, `opt_button`, `opt_info`, `opt_group`, `opt_text`, `opt_bind_row`, plus modifiers `opt_disable_next`, `opt_indent`. Each row reads `cfg_value`, writes through `apply` -> `cfg_set` / `cfg_reset` and schedules the save (`option_rows.cpp:284-303`). Two-pane layout: rows 58 % left, description right (`option_rows.cpp:124`).
3. **`settings_tabs.cpp` tab functions**: `tab_screen` (182-209), `tab_graphics` (400-494), `tab_sound` (496-508), `tab_controls` (560), `tab_general` (612), `tab_advanced` (684), `tab_hacks` (791-815). They hold what no table has: order, label / description ids, machine-built lists (GPUs `row_gpu` 100, window sizes 71, languages 115, LAN interfaces 597), greying rules (`opt_disable_next` e.g. 438; `locked_next` for `hacks_lock` 177-179), notes computed from live state (`present_note` 164, `libs_note` 383, `vk_vram_full` 434), cascades (Quality preset writes four keys, `row_quality` 270; Auto-set / Undo 305-350; library downloads `libs_sync` 362).

Tab bar and order: Screen, Graphics, Sound, Controls, General, mod tabs, Advanced, Hacks (`settings_tabs.cpp:845-852`), drawn with `BeginTabBar` (854-907). Mod tabs come from `plugins_tab_count/title/draw` and only exist in the game process.

Live vs restart: `CfgMeta.live`. In the in-game menu a restart row gets an "after restart" note (`option_rows.cpp:72-73`); in the launcher (`OptLook::quiet`) the note is dropped and a changed value gets a dot (`option_rows.h:36-39`, `option_rows.cpp:270-273`). Environment-fixed keys are greyed (`cfg_from_env`, `option_rows.cpp:70-71`).

### 2.4 Theme (`menu_look.cpp`, `launcher_look.*`)

- In-game: `menu_look_style` (`menu_look.cpp:63-83`): `StyleColorsDark` plus about 13 colours (dark green panels, gold accent), rounding 14 / 8, padding. Row colours are a second structure, `OptLook kMenuLook` (`option_rows.cpp:30-40`), with 20 colour slots and a radius.
- Launcher: its own palette as `#define LOOK_*` (`launcher_look.h:12-29`, blue-grey + one blue), `launcher_look_style`, and `launcher_look_rows` passed to `opt_look` (`launcher.cpp:2237`). Mod pages hard-code a third copy of the launcher colours (`plugin/mod_page_ui.cpp:26-32`).
- So "theme" today is three unrelated colour sets and a base `ImGuiStyle` scaled by one factor. No tokens, no light theme, no typography scale beyond 26 / 30 / 36 / 60.

---

## 3. Settings model

| Question | Answer |
|---|---|
| File | `<game dir>/mkw.ini` (`cfg.c:543`), found at start by `find_ini` (`cfg.c:1072`). Game dir = `MKW_GAME_DIR` or the launcher's stored choice, else beside the exe (`cfg.h:19-27`) |
| Format | `key = value`, `#` / `;` comments, `[section]` lines only group; keys are the variable name without `MKW_`, case-insensitive (`cfg.c:1-4`) |
| Precedence | Environment `MKW_*` > `mkw.ini` > device profile (Steam Deck, Steam console: `cfg.c:573-632`, e.g. `CONSOLE` = fullscreen) > table default (`cfg.h:4-6, 72-75`) |
| Definition | One table, `rows[]` in `cfg.c:46-439`: about 156 `S` rows (menu-visible metadata) and about 197 `K`/`KS` rows (debug keys). By section: input 60, display 32, performance 27, hacks 10, launcher 8, graphics 5, audio 4, language 4, diagnostics 3, none 3. 97 live, 59 restart (counted by regex, approximate) |
| Read | `cfg_get` (raw), `cfg_value` / `cfg_int` / `cfg_int_in` / `cfg_double` / `cfg_bool` (with the table default) (`cfg.h:75-85`). Lock-free readers (`cfg.c:6-8`) |
| Write | `cfg_set` (any thread, marks dirty, bumps `cfg_version`), `cfg_reset` (remove key), `cfg_save` rewrites only the changed lines and keeps comments, inserting a new key under its section (`cfg.h:38-58`, `cfg.c:920-1037`) |
| Save timing | 400 ms after the last change, and forced when the menu closes or the launcher exits (`option_rows.cpp:294-303`, `menu.cpp:727, 802`, `launcher.cpp:2372, 2399`) |
| Live apply | Pull model: consumers compare `cfg_version()` with the value they last saw and re-parse (`cfg.h:41-43`; example `menu.cpp:439-449`). The window follows through `window_settings_live()` on the present path (`gfx_present.c:981`) |
| Mod settings | Separate store: `<player dir>/mod-settings/<mod>.ini`, `key=value`, atomic write, keys `[A-Za-z0-9._-]{1,64}`, values one line up to 1024 bytes (`plugin/mod_settings.h`) |
| Players | `core/base/players.c` (`players_list`, `player_create`, `player_name`); the active one is `MKW_PLAYER` in `mkw.ini` (`launcher_players.cpp:34-49`) |

**Is there a single table to drive a new UI from?** Not a static one. `CfgMeta` gives key, default, value domain and live/restart, but no label, description, tab, group, order, dependency or dynamic list. Those live in the `tab_*()` code. The usable single source is the **recorder**: `settings_tab_count()`, `settings_tab_name(tab)`, `settings_tab_record(tab, &sink)` (`settings_tabs.h:22-26`) replay a tab into `MkwSettingRow` records (`mkw_plugin.h:183-203`: kind, flags, id, label, desc, note, value, value_text, choices, slider range/step/format, bind cells), and the same call with `inject_id` / `inject_value` applies a change with all of the tab's follow-ups (`plugin_overlay.cpp:729-735`). The mod's in-game page already renders every core tab from this (`mkwmp/native/probe/src/ingame/page.cpp`, per the kit audit). It works in the launcher process too: nothing in `settings_tab_record` depends on the game (the HDR rows ask `settings_hdr_window`, GPU list comes from `settings_list_gpus`). Limits: it is a per-call replay (strings valid only during the callback), row ids are cfg keys or `##action` names, and the Advanced reset needs the caller's own confirmation (`settings_tabs.cpp:755`).

---

## 4. Plugin API today (versions 1 to 6)

Header `plugin/mkw_plugin.h` (471 lines), `#define MKW_PLUGIN_API_VERSION 6` (line 28). Loader `plugin/plugin.c`: every `*.dll` / `*.so` in `mods/<mod>/plugin/` for each mod in `MKW_MODS` (`plugin.c:452-480`), `mkw_plugin_init(api, version, &message)` (`plugin.c:416-449`). Limits: 32 plugins, 8 settings tabs, 16 overlay drawings, 64 textures (`plugin.c:38, 96`; `plugin_overlay.cpp:50-51`). The API table has **no context argument**, so per-plugin entries are generated as 32 trampolines each (`plugin.c:194-211, 324-333`).

### 4.1 UI-related entries by version

| Ver | Entry | What it does | Threads / limits | Ref |
|---|---|---|---|---|
| 1 | `notice(utf8, seconds)` | One line at the top middle; a newer notice replaces it | any thread | `mkw_plugin.h:253-255`, `menu_notice.cpp` |
| 1 | `overlay_set(draw, user)` / `overlay_show(draw, on)` | Registers / shows a per-frame drawing under the runtime's menu | set only in init; draw on present thread | `:256-260`; `plugin_overlay.cpp:102-130` |
| 1 | `MkwOverlay.rect / text / text_size` | Runtime-drawn filled rects and text in the menu font | | `:100-107`; `plugin_overlay.cpp:626-636` |
| 2 | `language`, `profile_name`, `setting_get/set` | Menu language, player, the mod's per-player ini | any thread | `:262-270` |
| 2 | `settings_tab(title, draw)` | A tab in the F1 menu's settings, after General; `draw(const MkwPage*)` each frame | init only; menu thread; must not block | `:276-280`; `plugin.c:105-132` |
| 2 | export `mkw_mod_page(const MkwPage*)` | The start screen's Options page for the mod | launcher process; no init call | `:426-510`; `mod_page.cpp` |
| 2 | `on_exit` | Callback at a normal game end | | `:271-275` |
| 3 | `native_image_create/touch` | Images the game's own UI samples (not runtime UI) | | `:282-292` |
| 4 | `input_filter(filter, user)` | Sees and edits each player's pad before the menu shortcut and the game | game threads, no waiting | `:294-299`; `plugin.c:215-237` |
| 4 | `menu_open(open)` | Opens / closes the runtime menu | any | `:300-302`; `plugin.c:239-241` |
| 4 | `frame_capture(max_w, max_h, cb, user)` | Next shown frame, scaled down, RGBA8 | cb on present thread | `:303-308`; `plugin.c:243-289` |
| 4 | `focus_set(in_focus, suspend)` | Tells the game it lost focus, optionally suspends it (HOME-menu behaviour) | any | `:310-319` |
| 4 | `quit()` | Ends the game as the menu's Quit | any | `:320-322` |
| 5 | `MkwOverlay.triangles(lists, n)` | The plugin's own vertex / index / command lists (ImGui layout), copied and validated | present thread | `:44-67, 112-114`; `plugin_overlay.cpp:641-684` |
| 5 | `texture_create / update / destroy` | RGBA8 textures up to 8192, uploaded in the present's command buffer, never blocking | any thread; 64 | `:324-334`; `plugin_overlay.cpp:184-345` |
| 5 | `overlay_capture(draw, flags)` + `MkwOverlay.events / pad / flags / dt` | The drawing takes keyboard, mouse, pad (and text with `MKW_CAPTURE_TEXT`); game reads idle input | one drawing at a time | `:335-343`; `plugin_overlay.cpp:132-182, 796-866` |
| 5 | `key_state(code)` | A key held now (for a shortcut from the pad filter) | any | `:344-347` |
| 5 | `overlay_on_fault(draw, cb, user)` | Told when a drawing faulted and was turned off | init only | `:348-353`; `plugin_overlay.cpp:709-719` |
| 5 | `overlay_picture(draw, max_height)` + `MkwOverlay.picture` | The live game picture as a texture for this frame | not on HDR | `:354-358` |
| 5 | `MkwOverlay.perf[4]` | Where the runtime's FPS line / panel is | | `:126-128` |
| 6 | `settings_tabs(names, max)` | Localised names of the 7 core tabs | any | `:361-364` |
| 6 | `settings_rows(tab, cb, user)` | Replays a tab as `MkwSettingRow`s | only inside an overlay drawing | `:365-368`; `plugin_overlay.cpp:772-777` |
| 6 | `settings_set(tab, id, value)` | Changes a row as the menu would; queued (64) off-thread | any | `:369-376`; `plugin_overlay.cpp:729-783` |
| 6 | `settings_confirm_reset`, `settings_status` | Reset all; "could not save" text | | `:377-381` |
| 6 | `menu_redirect(open, user)` | The plugin holds F1 / Esc / pad shortcut: its page opens instead, the runtime menu never does | any | `:382-392`; `plugin.c:316-346`, `menu.cpp:81` |
| 6 | `hacks_lock(locked)` | Disables cheat-capable hacks while online, returns start-only hacks that are on | any | `:393-402`; `core/hacks/lock.c` |

### 4.2 How a mod adds UI today

| Surface | Mechanism | Drawn by | Layout the mod controls |
|---|---|---|---|
| Settings tab in the F1 menu | `settings_tab` in init | **Runtime** ImGui widgets through the `MkwPage` function table (`mod_page_ui.cpp:285-340`): heading, text, note (5 colours), separator, same_line, disabled sections, busy, checkbox, input (password / digits), choice (combo), slider, button, list rows with up to 4 buttons, equal columns (max 4) | A single scrolling content pane inside the menu window. No sidebar, no icons, no images, no custom focus order, no badges. Tab position fixed (after General) and registration is init-only, so it cannot appear or disappear at run time |
| Options page on the start screen | export `mkw_mod_page` | Same `MkwPage` | **Content pane only**: inside the Mods panel's child window, with the launcher's title and Back row around it (`launcher.cpp:1575-1581`). Reached only through Mods > mod > Options |
| Anything over the game | `overlay_set` + `overlay_show` | API 4: runtime `rect` / `text`. API 5: **the mod's own ImGui** (or any UI lib) turned into triangles; fonts as a mod texture | Full screen, the mod's own look, input, navigation and text entry |
| The whole in-game menu | `menu_redirect` + overlay + `settings_rows` | The mod | Full replacement; this is what MKWMP ships (overlay page with Game / Lobby / Settings / Friends, per the kit audit) |
| Toast | `notice` | Runtime | One line, no icon, no stacking. The mod draws its own toasts with triangles instead |
| Home screen (cards, dock, sidebar, badges) | **none** | | |

Details that matter for a redesign:

- `MkwPage` widgets return their result in the same frame (true immediate mode) and identify themselves by `key` or label (`mkw_plugin.h:480-507`). The page function runs **inside** the runtime's ImGui frame with `PushID` / `PushTextWrapPos` open (`mod_page_ui.cpp:331-339`); the facade closes lists / columns / disabled sections the plugin left open on a normal return only.
- `MkwPage.redraw` just pushes an SDL user event (`mod_page_ui.cpp:57-63`); both hosts redraw every frame anyway.
- In the launcher `mod_page_open` keeps every loaded library loaded forever (`mod_page.cpp:33`) and never calls `mkw_plugin_init`.
- Overlay drawings get their own `ImDrawList` and are inserted under ImGui's lists (`plugin_overlay.cpp:836-840, 871-885`). The triangle path validates every command and index against the copy (`plugin_overlay.cpp:649-677`).

---

## 5. Seams and module boundary

### 5.1 Where the UI is attached (the cut points)

| # | Call site (non-UI file) | Calls into UI | Hunk size if redirected |
|---|---|---|---|
| A | `core/boot/main.c:734, 760, 768, 770, 771` | `launcher_set_*`, `launcher_gb_install`, `launcher_run` | none if the new launcher keeps these 5 names |
| B | `gfx/nvn/host/gfx_present.c:990, 1003, 1048, 1084` | `menu_overlay_frame`, `plugins_overlay_record`, `plugins_overlay_picture_take`, `menu_overlay_draw` | none if names kept |
| C | `gfx/nvn/host/gfx_window_sdl.c:179` | `menu_sdl_event` | none if name kept |
| D | `input/input.c` | `menu_toggle`, `menu_is_open`, `input_menu` back | none |
| E | `plugin/plugin.c:369-393` | `menu_notice`, `plugin_overlay_*`, `plugin_settings_*` | ours already |
| F | `sdk/swkbd` | `text_entry_*` (number pad) | none |
| G | core / gfx -> `menu.h:79-94` | what the menu asks back: `gfx_window_apply_settings`, `gfx_window_request_close`, `gfx_window_present_mode`, `vk_fg_uneven`, `vk_tmp_menu_state`, `vk_rfx_menu_state`, `vk_vram_full` | keep |

The contract is small and already C: `launcher.h` (5 functions) and `menu.h` (about 20). A new UI layer that exports the same symbols needs **zero hunks** in upstream's non-UI files.

### 5.2 Logic that is reusable unchanged

| Logic | API (all snapshot-by-value, thread inside) | File | UI-free? |
|---|---|---|---|
| Setup / prepare (`prepare.py` child, 8 steps, progress, error codes, generation counter) | `setup_available`, `setup_tool`, `setup_start`, `setup_cancel`, `setup_state`, `setup_step_index` | `launcher_setup.h:7-27` | yes |
| Update check / download / prepare-beside / apply / relaunch / undo | `update_check_start`, `update_fetch_start`, `update_state`, `update_apply`, `update_relaunch`, `update_previous`, `update_revert`, `update_just_installed`, `updates_managed_externally` | `launcher_update.h` | yes |
| Dump discovery (`finddumps.py`) | `finddumps_start`, `finddumps_list` | `launcher_finddumps.h` | yes |
| Last-run classification | `lastrun_start`, `lastrun_state`, `lastrun_dismiss` | `launcher_lastrun.h` | yes |
| Tools jobs (saves backup, Steam shortcut) | `tool_start`, `tool_state` | `launcher_tools.h` | yes |
| Optional libraries | `libs_fetch_start`, `libs_state` | `libs_fetch.h` | yes |
| Child processes | `proc_spawn`, `proc_wait`, `proc_read` | `launcher_proc.h` | yes |
| Mods: scan, enable, import, variants, merge (nup layering / overlay order), conflicts, code-mod rebuild mark, save copy before play | `mods_*` (30 functions) | `mods.h:39-102` | yes, except `mods_risk_draw` (`mods.cpp:68`) and `mods_name_buf` (a buffer for an ImGui field) |
| Players / profiles | `players_list`, `player_create`, `player_name`, ... | `core/base/players.h` | yes |
| Settings | `cfg_*`, and the recorder `settings_tab_record` | `cfg.h`, `settings_tabs.h` | yes in recorder mode |
| GPU check | `vk_gpu_check.h` (`VkGpuReport`) | used at `launcher.cpp:246-293` | yes |
| Mod settings store | `mod_settings_get/set` | `plugin/mod_settings.h` | yes |

An external-launcher switch already exists upstream: `RECOMPLAUNCHER=1` makes the runtime leave updates alone (`launcher_update.cpp:228-234, 428`). It is the precedent for "the outer product owns this", and MKWMP's WPF launcher can use it today.

### 5.3 Coupling that must be cut

| Coupling | Where | What to do |
|---|---|---|
| Play's sequence is inline UI code, duplicated three times: `mods_code_changed` -> `setup_start`, else `mods_merge_sync` + `launcher_player_dir` + `mods_before_play` -> result | `launcher.cpp:955-971`, `2197-2203`, `2295-2305` | One `launch_play()` in a logic file returning `PLAY`, `NEEDS_SETUP`, or an error |
| Start-up decisions (which page first, re-setup after update, URL scheme registration, start-screen skip) live in `launcher_run` | `launcher.cpp:2220-2291`, `2179-2204` | A `launcher_boot()` producing a "boot plan" struct the UI reads |
| Setup-state JSON parsing, files-gone detection, GPU list, shortcut creation, Steam art rendering inside `launcher.cpp` | `136-193`, `246-293`, `545-555`, `630-727`, `860-895` | Move to logic files; Steam art needs a renderer and stays UI-side |
| Global `L` and `g_*` statics shared by all pages | `launcher.cpp:86-124` | Split into `AppState` (logic) and per-page view state |
| `launcher_players.cpp`: list, name edits, create, remove and ImGui in one file | whole file | Split accessor / mutations from the page |
| `mods_browse.cpp`: GameBanana fetch, thumbnails as `SDL_Texture`, and the page | whole file | Split; textures need a renderer-neutral image handle |
| `SDL_Renderer*` and `SDL_Window*` passed into pages (`mods_browse_draw(exe_dir, ren)`, `launcher_brand_icon(L.ren, ...)`, `browse_dialog(L.win, ...)`, `settings_hdr_window`) | `launcher.cpp:1045, 1606, 2072, 2280` | An image / texture service in the UI layer with two back ends (SDL_Renderer, Vulkan) |
| The settings pages draw directly with ImGui and keep statics for focus and the description pane | `option_rows.cpp:45-60`, `settings_tabs.cpp:820-822` | Do not port; render recorder rows instead (5.5) |
| The F1 menu, perf overlay, notices and number pad share one function and one ImGui frame | `menu.cpp:717-817` | Keep the frame owner; make menu / perf / notices / keypad / plugin layers registered "layers" |
| Three palettes, one of them duplicated in `mod_page_ui.cpp` | 2.4 | One theme-token table |
| Test hooks via `getenv` in page code | `launcher.cpp:14-36` and about 25 call sites | Central "automation" shim, or accept losing upstream's screenshot tests |
| The plugin API table has no context pointer | `plugin.c:194-211` | New entries take a handle (6.3) |

### 5.4 Proposed boundary

```
runtime/
  ui/kit/        NEW  theme tokens, fonts, widgets, focus/nav, scroll, modal, toasts, icons (no SDL, no Vulkan, no cfg)
  ui/shell/      NEW  registry (pages, tabs, home items, toasts) + two hosts:
                        host_window.cpp  own SDL window (start screen)
                        host_overlay.cpp present-path overlay (in game)
  ui/pages/      NEW  core pages registered into the registry: home, setup, mods, profiles, tools, settings(rows from recorder)
  ui/launcher/   upstream: keep the logic files; launcher.cpp and the *_look/_logo/_backdrop drawing retired
  ui/menu/       upstream: keep settings_tabs.cpp, option_rows.cpp (recorder), binds_page, wheel_page, text_entry;
                 menu.cpp's layout retired, its Vulkan back end and perf overlay kept or moved
  plugin/        registry bridge: plugin API 7 calls land in ui/shell's registry
```

Registry (C linkage so `plugin.c` and C++ pages both use it):

```c
typedef struct UiPage    { const char *id, *title; int layout; void (*build)(UiBuilder *b, void *user); void *user; uint32_t owner; } UiPage;
typedef struct UiTab     { const char *id, *title, *icon, *page; int where, order, visible; uint32_t owner; } UiTab;
typedef struct UiHomeItem{ const char *id, *title, *subtitle, *icon, *page; int slot, order; UiBadge badge; uint32_t owner; } UiHomeItem;
int  ui_page_register(const UiPage *);      int ui_tab_set(const UiTab *);
int  ui_home_item_set(const UiHomeItem *);  void ui_remove_owner(uint32_t owner);   /* a faulted or disabled mod */
void ui_toast(const UiToast *);
```

Core pages register with `owner = 0`; plugins through the API bridge with their slot. `ui_remove_owner` is what makes mod contributions appear and disappear at run time and what a fault calls.

Rules for the boundary: logic files include no ImGui and no `ui/kit`; `ui/kit` includes no `cfg.h`, no SDL, no Vulkan; pages may call logic and `ui/kit`; only the two hosts touch SDL / Vulkan. Nothing under `ui/` names a network service of ours.

**Old vs new in one binary.** The build compiles every file under `runtime/`, so retired upstream UI files and the new ones would both be linked. Options, cheapest first:

1. Keep the old files compiled and give the new UI new symbol names, with a 3-line dispatch at seams A, B, C (`if (ui_native()) ...`). Costs 4 small hunks in upstream files and dead code in the binary, but no `build.py` edit (finding 0.2) and upstream's UI keeps working as a fallback (`MKW_UI=classic`).
2. Empty the old files with `#if !MKW_NATIVE_UI` guards. Hunk per file, rebases conflict in every one.
3. An exclude list in `build.py`. Changes the setup's compile key for every player. Avoid, or bundle with a release that changes game code anyway.

Option 1 is the one that keeps rebases cheap.

### 5.5 Settings in the new UI

Render `MkwSettingRow`s from `settings_tab_record` in both hosts. Needed work on our side only: (a) allow the call outside an overlay drawing for the runtime's own pages (it already is: the `t_drawing` check is in the plugin wrapper, `plugin_overlay.cpp:773`, not in `settings_tab_record`), (b) a persistent copy of a tab's rows per frame instead of callback-scoped strings, (c) the binding capture UI (`binds_capture_tick`, `plugin_overlay.cpp:799`) and wheel calibration rows, (d) the reset confirmation. Upstream keeps adding rows in `settings_tabs.cpp` (109 lines in the last three releases) and they will appear in our UI with no port.

---

## 6. Plugin API 7 proposal

### 6.1 Requirements and constraints

| Need | Constraint found in the code |
|---|---|
| (a) Home-screen cards, dock icons, sidebar entries, badges | Launcher process, no game, no `mkw_plugin_init`; today the library is not even loaded there until Options is pressed |
| (b) Overlay tabs appearing when the mod is enabled | `settings_tab` is init-only and position-fixed; tabs are drawn by `BeginTabBar` in upstream code |
| (c) Options pages with their own sidebar + content | `MkwPage` is a single content pane |
| (d) Toasts | `notice` is one replaceable line |
| Crash isolation | `plat_guard_run` abandons the call where it faulted; held locks and open ImGui stacks stay as they were (`platform.h:307-312`) |
| ABI | Mod is built with zig (mingw CRT), ImGui 1.91.8, `IM_ASSERT` off; runtime with llvm-mingw / clang, ImGui 1.91.9, stock config (kit audit, section 3) |
| Same page in two processes | Launcher (SDL_Renderer) and game (Vulkan, present thread, must not block) |

### 6.2 Declarative vs immediate

| | Declarative (mod hands descriptors; runtime renders in its look) | Immediate with a shared ImGui context / draw callback |
|---|---|---|
| Look matches the runtime's new UI | By construction | Only if the mod links the same kit and theme; drifts |
| ABI surface | Plain C structs, strings, ids | `ImGuiContext`, `ImFont`, `ImDrawList` layouts, `IMGUI_VERSION_NUM`, `imconfig`, allocator: all must match exactly across two toolchains |
| Crash isolation | The mod's callback touches no UI state; a fault leaves nothing half-open; the runtime drops that owner's items | A fault mid-frame leaves Begin/End, ID and clip stacks open in the runtime's context; recovery needs `ErrorRecoveryTryToRecoverState` and is not reliable |
| Works in the launcher process | Yes, same structs | Yes, but the mod must cope with two back ends |
| Navigation (pad focus, back, L/R), i18n fonts (CJK, Arabic, Hindi), accessibility | Runtime's, once | Each mod re-implements (the kit audit lists what the mod had to hand-write) |
| Present-thread cost | Bounded by the runtime | Unbounded mod code on the present thread |
| Rich custom pages (lobby with avatars, live picture, friend list animations) | Needs enough widgets, or an escape hatch | Free |
| ImGui upgrade (1.92 font rewrite) | Invisible to mods | Breaks every mod |

The existing `MkwOverlay.triangles` path (API 5) is already the right form of "immediate": the mod's own context, only flat vertex arrays cross the boundary. Sharing a context adds risk and no capability.

### 6.3 Recommendation

**Declarative builder for registration and for page content, plus a canvas escape hatch built on the API 5 triangle path. Do not expose an ImGui context.**

"Declarative" here means a *recorded build pass*, the mirror image of the API 6 recorder: the runtime calls the mod's `build(ui, user)`; the builder functions only append row descriptors to a runtime-owned buffer (no ImGui, no locks held), and return the interaction that row received **on the last rendered frame** (looked up by id). The runtime then renders the buffer with its own widgets. The mod keeps the comfortable immediate style (`if (ui->button(...))`), the runtime keeps full control of look, layout, focus and safety. One frame of latency on results is the only behavioural difference from `MkwPage`.

Why the build pass rather than a static tree: mod pages are data-driven and change every frame (friends, lobby, sign-in state); a diffable retained tree would need ids and update calls for every change. The recorded pass is a tree rebuilt per frame, without the mod owning any of it.

### 6.4 ABI sketch

```c
#define MKW_PLUGIN_API_VERSION 7

/* v7 adds exactly one field to MkwPluginApi (append-only rule, mkw_plugin.h:8, 208): */
    const void *(*extension)(const char *name, uint32_t min_version);   /* NULL: not offered */
/* and one optional export, called in BOTH processes (launcher at start for enabled mods; game after mkw_plugin_init): */
MKW_PLUGIN_EXPORT int mkw_ui_init(const struct MkwUiApi *ui, uint32_t ui_version, const char **message);

enum { MKW_UI_HOST_LAUNCHER = 1, MKW_UI_HOST_GAME = 2 };
enum { MKW_ICON_NONE, MKW_ICON_NAMED, MKW_ICON_TEXTURE };
typedef struct MkwIcon  { uint32_t kind; const char *name; uint32_t texture; } MkwIcon;      /* name: the kit's icon set */
enum { MKW_BADGE_NONE, MKW_BADGE_DOT, MKW_BADGE_COUNT, MKW_BADGE_TEXT };
typedef struct MkwBadge { uint32_t kind, tone; int32_t count; const char *text; } MkwBadge;  /* tone: MKW_NOTE_* */

/* (a) home screen */
enum { MKW_HOME_CARD = 1, MKW_HOME_DOCK, MKW_HOME_SIDEBAR, MKW_HOME_STATUS };
typedef struct MkwHomeItem {
    uint32_t size, slot;                 /* MKW_HOME_* */
    const char *id;                      /* stable, unique per mod: set again to update, the runtime copies */
    const char *title, *subtitle;        /* UTF-8, the mod's own translation */
    MkwIcon icon;  MkwBadge badge;
    int32_t order;                       /* among mods' items; core items keep their places */
    uint32_t flags;                      /* MKW_ITEM_DISABLED, MKW_ITEM_BUSY, MKW_ITEM_HIDDEN */
    const char *page;                    /* a page id to open on activate, or NULL ... */
    void (*activate)(void *user); void *user;   /* ... then this, on the UI thread, guarded */
} MkwHomeItem;

/* (b) tabs, in the overlay and in the start screen's settings */
enum { MKW_TAB_OVERLAY = 1, MKW_TAB_SETTINGS = 2 };
typedef struct MkwTab {
    uint32_t size, where;                /* MKW_TAB_* bits */
    const char *id, *title;  MkwIcon icon;  MkwBadge badge;
    int32_t order;  uint32_t flags;      /* MKW_ITEM_HIDDEN to take it out without unregistering */
    const char *page;
} MkwTab;

/* (c) pages */
enum { MKW_LAYOUT_CONTENT = 1, MKW_LAYOUT_SIDEBAR_CONTENT = 2 };
struct MkwUi;
typedef struct MkwPageDesc {
    uint32_t size, layout;
    const char *id, *title;
    void (*build)(const struct MkwUi *ui, void *user);  void *user;   /* guarded; must not block */
} MkwPageDesc;

/* the builder: valid during build() only; every function is append-only and UI-state free */
typedef struct MkwUi {
    uint32_t size, host;  float scale;  int opened;  const char *language, *profile_name;
    /* sidebar (MKW_LAYOUT_SIDEBAR_CONTENT): returns 1 while this entry is the selected one */
    int  (*nav_item)(const char *id, const char *label, const MkwIcon *icon, const MkwBadge *badge);
    void (*nav_group)(const char *label);
    /* content */
    void (*section)(const char *title);
    void (*text)(const char *text);                 void (*note)(int tone, const char *text);
    void (*busy)(const char *text);                 void (*disabled)(int on);
    int  (*toggle)(const char *key, const char *label, const char *desc, int def);     /* bound to the mod's settings */
    int  (*choice)(const char *key, const char *label, const char *desc,
                   const char *const *values, const char *const *names, int n);
    int  (*slider)(const char *key, const char *label, const char *desc, double lo, double hi, double step, double def, const char *fmt);
    int  (*field)(const char *key, const char *label, const char *hint, int max_bytes, int flags);
    int  (*action)(const char *id, const char *label, const char *value, int kind);     /* 1: pressed last frame */
    int  (*row)(const char *id, const char *title, const char *detail, const MkwIcon *icon,
                const MkwBadge *badge, const char *const *buttons, int nbuttons);       /* 1 + button, or 0 */
    void (*list_begin)(const char *id, const char *empty_text);   void (*list_end)(void);
    void (*open_page)(const char *page_id);         void (*back)(void);
    int  (*confirm)(const char *id, const char *title, const char *text, const char *ok, const char *cancel); /* 0 open, 1 ok, 2 cancel */
    /* escape hatch: a box of the content pane the mod draws itself, API 5 style */
    void (*canvas)(const char *id, float height, MkwOverlayFn draw, void *user);
} MkwUi;

/* (d) toasts */
typedef struct MkwToast {
    uint32_t size, tone;                 /* MKW_NOTE_* */
    const char *id;                      /* same id replaces the shown one (progress, item changes) */
    const char *title, *text;  MkwIcon icon;
    float seconds;                       /* 0: the runtime's default */
    const char *action_label;  void (*action)(void *user);  void *user;
} MkwToast;

typedef struct MkwUiApi {
    uint32_t size, version, host;
    void *ctx;                                               /* this plugin: pass it back, no per-slot trampolines */
    const char *language, *profile_name, *mod_dir, *mod_name, *port_version;
    void (*log)(void *ctx, const char *fmt, ...);
    int  (*setting_get)(void *ctx, const char *key, char *out, size_t cap);
    int  (*setting_set)(void *ctx, const char *key, const char *value);
    int  (*page)(void *ctx, const MkwPageDesc *p);           /* any thread from here on; all copy their strings */
    int  (*tab)(void *ctx, const MkwTab *t);                 /* set or update by id */
    int  (*home_item)(void *ctx, const MkwHomeItem *h);
    void (*remove)(void *ctx, const char *id);               /* a tab or home item */
    int  (*toast)(void *ctx, const MkwToast *t);
    void (*invalidate)(void *ctx);                           /* a thread changed what a page shows */
    uint32_t (*texture_create)(void *ctx, int w, int h, const uint8_t *rgba, int row_bytes, int flags);  /* both hosts */
    void (*texture_destroy)(void *ctx, uint32_t texture);
    void (*on_fault)(void *ctx, void (*cb)(void *user), void *user);
} MkwUiApi;
```

How each requirement maps:

- **(a) Home**: in the launcher process the runtime loads each enabled mod's library at start and calls `mkw_ui_init` with `host = LAUNCHER`. The mod registers e.g. a `MKW_HOME_SIDEBAR` item "Friends" with a count badge and a page id, and updates it from its own thread by setting the same id again. Disabled mods are never loaded, so their items do not exist.
- **(b) Online tab**: `tab(ctx, {where = MKW_TAB_OVERLAY, id = "online", title = "Online", page = "online"})` at `mkw_ui_init` in the game. Because `tab` and `remove` are callable any time, the tab can also come and go with sign-in state. The runtime contains no "Online" string.
- **(c) Options page**: `MKW_LAYOUT_SIDEBAR_CONTENT`; `nav_item` returns 1 for the selected entry and the mod emits that entry's content. The runtime draws both columns, handles focus between them, Back, and scroll.
- **(d) Toasts**: runtime-owned stack, same call in both hosts, id-based replace for real-time item / speed toasts.
- **Legacy**: `settings_tab` and `mkw_mod_page` keep working by adapting `MkwPage` onto the builder (each `MkwPage` function is a subset of `MkwUi`). `overlay_*`, `menu_redirect`, `settings_rows` stay as they are for mods that draw everything themselves.

### 6.5 Versioning

- Keep the two existing rules: structs grow only at the end and carry `size`; a field exists when its offset is below `size` (`mkw_plugin.h:8, 208`).
- Put all of API 7's UI in a **named extension** (`api->extension("ui", 1)` in the game; `mkw_ui_init` receives the same table) with its own `version`. `MkwPluginApi` then grows by one pointer. Upstream is at API 4 and may ship its own 5; with the extension query, our UI surface no longer depends on the integer, and the same mechanism can absorb our 5 and 6 later if upstream's numbers collide. Offer `extension` upstream as a small PR.
- Every struct the mod hands in starts with `size`; the runtime reads only what is below it. Every id is a string, so nothing depends on registration order.
- A mod built for 7 on a runtime at 6: `api->size` does not reach `extension`, or `mkw_ui_init` is never called; the mod falls back to `settings_tab` / `mkw_mod_page` / its overlay.

### 6.6 Crash isolation

| Call | Guard |
|---|---|
| `mkw_ui_init` (both hosts) | `plat_guard_run`; on fault the mod's UI is skipped, logged, and shown as a problem line on its Mods row |
| `build(ui, user)` | `plat_guard_run`. The builder appends to a per-owner arena and takes no runtime lock, so abandoning it mid-way leaves nothing held (the condition `platform.h:310-311` states). On fault: discard the arena, `ui_remove_owner(owner)`, show "this mod's page stopped" in its place, call `on_fault` under a second guard (as `plugin_overlay.cpp:709-719`) |
| `activate`, toast `action`, `canvas` draw | `plat_guard_run`, same handling; `canvas` reuses the existing overlay path including `opt_sink_abort`-style cleanup |
| Legacy `settings_tab` / `mkw_mod_page` | Through the adapter they become guarded too, fixing finding 0.5 |

Limits to state plainly (they are the existing ones, `mkw_plugin.h:348-352`): no protection against a stack overflow, an endless loop on the UI / present thread, memory the mod corrupted before faulting, or the mod's own threads. A watchdog on `build` time (log and drop the owner above some budget) is cheap and worth adding for the present thread.

Check before relying on it in the launcher: `plat_guard_run` is implemented with the process crash handler (`platform/win32_mem.c:171-240`, `linux_mem.c:510-600`), which `run_launcher` installs via `plat_crash_hook` (`main.c:744`). I did not verify that the guard works before `mem_init`; it needs a test in the launcher process on both systems.

Trust note: loading enabled mods' native code in the launcher at start is new behaviour (today it happens only on Options). The Mods page already labels plugins as native code (`launcher.cpp:1710`) and has a risk acknowledgement (`mods_risk_draw`); loading should stay limited to mods the player enabled.

---

## 7. Linux

| Area | State |
|---|---|
| Start screen window, renderer, ImGui back ends | Cross-platform (SDL3, `SDL_Renderer`). Wayland specifics already handled: hidden-until-first-frame (`launcher.cpp:2393-2396`), render-coordinate conversion (2330-2332), X11 driver for Steam (`cfg.h:90-98`) |
| In-game overlay | Cross-platform (Vulkan + `imgui_impl_vulkan`), no platform code in `ui/menu` except the two items below |
| Platform layer | `platform/linux_*.c` and `win32_*.c` behind `platform.h`: `plat_guard_run`, `plat_lib_open`, `plat_font_path`, `plat_open_folder`, `plat_url_scheme`, `plat_reexec`, files |
| File dialogs | SDL dialogs with the built-in browser as fallback; mandatory under gamescope (`launcher_browse.h:1-4`) |
| Text entry with a controller | Steam's on-screen keyboard hint (`launcher.cpp:2013-2027`); none outside Steam |
| Fonts | Embedded Latin / Cyrillic / Arabic / Devanagari; CJK and Thai need a system font (`plat_font_path`), boxes otherwise (`menu_look.cpp:100-101`) |
| Plugins | `.so` vs `.dll` only (`mod_page.cpp:25-29`, `plugin.c`) |
| Update | Linux replaces the AppImage (`launcher_update.cpp:70, 404, 433`); Windows renames files to `*.old` (`launcher_update.h:27-37`) |
| Pad battery | Linux extra source (`launcher.cpp:72-74, 216`, `input/linux_power.c`) |

Windows-only in the UI path: optional DLSS / FSR libraries (`libs_fetch`, `settings_tabs.cpp:363`; README "Windows only, where the runtime loads them"), RenHDrum rows (`settings_tabs.cpp:575`), console-window hiding for child processes (`launcher_proc.cpp:8`), the Win32 path-length message (`launcher.cpp:1288-1289`), drive letters in the browser (`launcher_browse.cpp:20, 57, 141, 237`), the driver-help text variant (`launcher.cpp:850-854`). All are `#ifdef`s inside otherwise shared files; none blocks a shared UI.

For the rewrite: a new UI built on SDL3 + ImGui draw lists + the two existing back ends is portable by default. What would not be: anything taken from WPF behaviour that leans on the OS (DirectWrite text, acrylic / blur, drop shadows, system file pickers, IME). CJK text entry needs SDL text input + IME candidates on both systems, which the runtime's own menu does not have today (2.2).

---

## 8. Risks

### 8.1 Game id and re-setup

| Item | Feeds | Changes when UI changes? |
|---|---|---|
| `RT_GAME_ID` / `mkwgame.id` | sha256 of `GEN_FLAGS` (v2 normalised to v3) + `runtime/cpu/*.h` + `runtime/core/boot/gamelib.h`, CRLF-normalised, first 16 hex (`build.py:192-202`); compiled into the runtime (`build.py:320`) and the game library (`build.py:278`), written beside the dist (`build.py:545`) and by the setup (`gamecode.py:186`); checked at load (`gamelib.c:17, 68-71`) | **No**, unless a UI change touches `runtime/cpu/*.h` or `gamelib.h` |
| `RT_GAME_ABI` | `gamelib.h:10` (constant 2) | No |
| Setup step keys `generate` / `compile` | `game_id` + version + `code_key` over `recomp/*.py`, `recomp/patches-mkw*.txt`, **`tools/build/build.py`**, `tools/prepare/gamecode.py` (`prepare.py:208-214, 239-243, 431-446`) | **Yes if `build.py` is edited**: the id stays, but every player's game code is regenerated / recompiled on first start after the update |
| Plugin-facing `api->game_id` | `RT_GAME_ID` (`plugin.c:425`) | No |
| `MkwCpu` prefix of the CPU state | `mkw_plugin.h:30-36`, in `runtime/cpu/cpu.h` | Do not touch |

Rules for the UI work: no edits under `runtime/cpu/`, to `gamelib.h`, to `recomp/`, to `tools/build/build.py` or `tools/prepare/gamecode.py`. New sources, headers, fonts (`#embed` with a relative path) and `.po` strings need none of them. Add a CI check that prints `build.game_id()` and the two `code_key`s before and after, and fails on a difference.

Related: adding `UiTextId`s changes `ui_text.h`, which is not hashed. Fine.

### 8.2 Upstream merge cost

Measured churn (`git diff --shortstat`, `runtime/ui` + `runtime/plugin`):

| Range | Days | Files | + / - |
|---|---|---|---|
| upstream v0.1.17..v0.1.20 | 8 | 40 | +1540 / -74 |
| upstream v0.1.19..v0.1.20 | 1 | 12 | +349 / -4 |
| ours v0.1.20..HEAD (ui, plugin, i18n) | | 41 | +1845 / -57 |
| ours, whole repo | | 63 | +2429 / -74 |

Where upstream changes: `launcher.cpp` (+122), `settings_tabs.cpp` (+109), `menu.cpp` (+73), `menu_look.cpp` (+39), and new files (browser, libs fetch, wheel page, bidi, perf lows). Upstream moves fast and mostly **adds rows, pages and logic**, rarely restructures.

| Strategy | Rebase cost | Feature drift |
|---|---|---|
| Rewrite upstream's UI files in place | Conflicts in the hottest files every release | None, but each release is a manual re-port |
| New UI in new directories, old files untouched, dispatch at seams A/B/C (5.4 option 1) | 3 or 4 small hunks in `main.c`, `gfx_present.c`, `gfx_window_sdl.c`; our existing API 5/6 hunks | New upstream settings rows arrive free through the recorder; new launcher logic arrives free in the logic files; a new upstream **page or card** (e.g. a future wheel wizard in `launcher.cpp`) must be re-drawn by us |
| Same, and upstream the seams (`extension` query, registry, guarded mod pages) | Shrinks over time | Same |

Keeping rebases cheap, concretely:

1. Never reformat or move upstream files. Our files live in `ui/kit`, `ui/shell`, `ui/pages`.
2. Reach upstream logic only through its existing headers (5.2). Where logic is trapped in `launcher.cpp` (5.3), copy it into a new logic file of ours rather than cutting it out of upstream's, and note the upstream function it mirrors so a rebase can diff it.
3. Keep our recorder patch (`option_rows.cpp`, +337) as the only edit in the settings code; propose it upstream.
4. Per release, run a "what did upstream add to the UI" checklist: `git diff vA..vB -- runtime/ui/launcher/launcher.cpp runtime/ui/menu/settings_tabs.cpp gfx/nvn/host/ui_text.h` to list new pages, rows and strings.
5. Keep `MKW_UI=classic` working as the fallback and as the reference when a new upstream feature has no native page yet.

### 8.3 Other risks

| Risk | Detail | Mitigation |
|---|---|---|
| "Nothing online in the runtime" vs what upstream ships | LAN play rows and keys (`settings_tabs.cpp:597`, `cfg.c:96-97`), GameBanana browser and 1-Click URL scheme (`mods_browse.cpp`, `launcher.cpp:2116-2127, 2260`), GitHub update check, Discord link (`launcher.cpp:1035`), library downloads. These are network features of upstream's, not ours | Decide the rule's scope: "no MKWMP service in the runtime" is satisfiable; "no network" is not without removing upstream features |
| Present-thread budget | The overlay is laid out and recorded on the present path under the present lock (`menu.cpp:717`, logged cost `menu.cpp:823-826`) | Build passes bounded and timed; font bakes off-thread (the kit already does this) |
| Two ImGui copies (runtime 1.91.9, mod 1.91.8) | Fine while only triangles cross the boundary; a shared kit linked into both must not pass ImGui objects | Keep hidden visibility in the mod; pin 1.91.x in both; plan the 1.92 atlas migration separately |
| Text shaping | Arabic and Hindi work only through upstream's patch in `imgui_draw.cpp` and custom fonts; a new font (Nunito) has no Arabic / Devanagari / CJK | Keep Roboto + the merged scripts as fallback ranges in the new atlas; reuse `ui_bidi` |
| HDR | UI must be drawn into the RGBA8 target and composed (`vk_hdr_ui.c`); `overlay_picture` is unavailable on HDR | Keep the existing path; test the new theme's contrast at paper white |
| Screenshot tests | Upstream's `MKW_LAUNCHER_SHOT` / `MKW_MENU_TEST` hooks drive CI shots | Re-implement the two entry hooks in the new hosts |
| Loading mod code in the launcher | New attack / crash surface before the game | Enabled mods only, guarded, and a "start without mods" key combo |
| `plat_guard_run` in the launcher process | Unverified before `mem_init` | Test first (6.6) |
| Memory note "no in-game UI from the mod" | API 7's runtime-rendered tabs and toasts are consistent with it (the mod draws nothing); `canvas` is the exception | Decide whether `canvas` ships in v7 or later |

---

## 9. Suggested order of work

1. Seams with no behaviour change: `launch_play()`, `launcher_boot()`, guarded legacy mod pages. Small, upstreamable.
2. `ui/kit` from the mod's kit (per the audit) + theme tokens; host_window with a Home page only, behind `MKW_UI=native`.
3. Settings pages from the recorder in both hosts.
4. Registry + `extension("ui", 1)` + `mkw_ui_init`; port MKWMP's Online tab and options page to the builder; toasts.
5. Remaining core pages (setup, mods, profiles, tools), then retire `launcher.cpp` from the default path.
