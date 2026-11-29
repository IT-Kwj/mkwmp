# Native UI: our launcher's UI/UX inside the mkw-recomp fork (design, v0 — 2026-11-29)

Branches: `native-ui` in mkwmp and in anarqz/mkw-recomp (from `release-0.1.20-mkwmp`). Study reports in this folder:

| report | what it answers |
|---|---|
| [RECOMP-UI-RE.md](RECOMP-UI-RE.md) | how the fork's start screen, F1 menu, settings and plugin API are built; the seams; API proposal |
| [LAUNCHER-INVENTORY.md](LAUNCHER-INVENTORY.md) | every page of the WPF launcher, CORE / ONLINE / LAUNCHER-ONLY split, design tokens, sizes |
| [INGAME-KIT-AUDIT.md](INGAME-KIT-AUDIT.md) | what the mod's C++ ImGui port of our look (native/probe/src/ingame) already does, what can move |
| [NSW-HOME-REFERENCE.md](NSW-HOME-REFERENCE.md) | the reference project: license, architecture, ideas worth taking |

## 1. Goal and rules

- The fork's own UI (start screen + in-game overlay) looks and behaves like the MKWMP launcher, natively in C++, on
  Windows and native Linux (no Proton needed for the UI).
- **The runtime has nothing about online play.** The MKWMP mod brings all of it through the plugin API:
  - an overlay tab **Online**, present only while the mod is on;
  - home-screen contributions: the **Friends** dock icon / card / sidebar, status badges;
  - **Mods > MKWMP > Options** as a full `[sidebar | content]` page whose sidebar entries the mod chooses.
- Any mod can add overlay tabs, home items and options pages the same way (the existing mod pages/tabs, in our look).
- Start small: phase 1 is the fork with our UI and no online code at all.

## 2. Key facts the design rests on

1. **The fork's UI is already C++ + Dear ImGui 1.91.9.** Start screen = its own process before the game
   (`core/boot/main.c` `run_launcher()` -> `launcher_run()` -> `plat_reexec()` with `MKW_LAUNCHED=1`), SDL3 window +
   SDL_Renderer. F1 menu = ImGui Vulkan backend on the present thread. Both are cross-platform already.
2. **The start screen's logic is mostly UI-free** (setup, update, dump discovery, last run, tools, mods, players, cfg
   expose start + snapshot-state calls). Only the Play sequence (3 copies), boot decisions, the players page and the
   GameBanana tab are tangled in `launcher.cpp`.
3. **The whole UI attaches through two headers** (`launcher.h`, 5 functions; `menu.h`, ~20) called from `main.c`,
   `gfx_present.c`, `gfx_window_sdl.c`. A new UI in new directories coexists with upstream's with 3–4 tiny hunks.
4. **Settings have one table** (`cfg.c`, ~156 rows: key, section, default, domain, live/restart); labels, order and
   cascades are in `settings_tabs.cpp`. Our API 6 recorder (`settings_tab_record` -> `MkwSettingRow`) already turns
   upstream's tabs into ImGui-free row descriptors — the native UI renders from it, so new upstream rows arrive
   without porting. The WPF launcher's `RecompSettings.cs` is a reference for layout only, never a second source.
5. **Game code is safe:** `RT_GAME_ID` hashes only `GEN_FLAGS`, `runtime/cpu/*.h` and `core/boot/gamelib.h`; the
   build globs `runtime/`, so new UI files need no build edit. **Trap:** `tools/build/build.py` is in the setup's
   compile key (`tools/prepare/prepare.py:243`) — editing it recompiles every player's game code. Never touch it.
6. **We already have most of the look in C++:** the mod's `native/probe/src/ingame` (kit.cpp fonts/text/icons,
   page.cpp widgets, focus ring, rows, modals, toasts, OSK) matches the XAML geometry. It is a drawing layer over
   globals, not a library yet.
7. **NSW-Home is GPL-3.0(-only); the fork is MIT** ("from GPL projects, ideas only"). Nothing from NSW-Home goes into
   the fork — ideas only, clean re-implementation. It also mimics a console vendor's menu pixel-for-pixel: none of its
   values, strings, art or name.
8. **Licence of our own code:** the WPF launcher and the ingame kit are GPL-3.0-or-later, and every commit in
   `launcher/src` and `native/probe/src/ingame` is by the project owner, so the owner can release the ported parts
   under MIT for the fork. Needs the owner's explicit OK (§8).

## 3. Technology decision

**Dear ImGui as the drawing layer + our own small retained "kit" on top**, one codebase for both hosts:

| host | process | backend |
|---|---|---|
| start screen | launcher process (before the game) | SDL3 + SDL_Renderer (as today; Vulkan later if needed) |
| overlay | game process, present thread | ImGui Vulkan backend (as the F1 menu today) |

Rejected: NSW-Home-style custom D2D/Cairo renderer (cannot draw through the game's Vulkan present path; licence);
porting WPF via a C# runtime on Linux (the whole point is native).

One pinned ImGui (1.91.9, the fork's copy). The mod moves from 1.91.8 to the same version. 1.92's font changes break
the kit's per-size atlas baking — plan that move separately. **Never share an ImGui context, ImFont, ImDrawList or atlas
across the runtime/mod DLL boundary**; the mod keeps handing flat triangles (API 5 path) for anything it draws itself.

## 4. Architecture in the fork

New directories only; upstream's `ui/launcher`, `ui/menu` stay byte-identical so rebases stay cheap (upstream adds
~200 lines/day of UI churn there).

```
runtime/ui/kit/      theme tokens (light/dark/contrast), fonts (Nunito + Noto CJK fallback), icons (24x24 paths),
                     widgets (row kinds, tile, dock button, sidebar, list, drawer, modal stack, toast host, OSK,
                     hint bar), focus/nav (stops, groups, spatial nav, restore on back), springs/easing, i18n
runtime/ui/shell/    registry (pages, tabs, home items, toasts, owner = 0 core | plugin id), page stack +
                     transitions, window host (start screen), overlay host (in game), input mapping (pad layout,
                     touch tap-on-release, mouse, keyboard)
runtime/ui/pages/    core pages registered with owner 0: Home, Settings (rendered from the recorder), Mods,
                     Checklist, What's New, Welcome/Setup, Players/Profiles, Tools, Update, About
runtime/plugin/ui_ext.c   the "ui" plugin extension (§6)
```

Dispatch at the seams behind `MKW_UI=native|classic` (mkw.ini `[ui] shell`), default `native` in our fork,
`classic` = upstream's screens untouched (a fallback while we port, and the diff we would offer upstream later).

The kit comes from the mod's ingame code: move as-is kit.h/kit.cpp, fonts.c (+ registration hook), the toast timing
model, the imconfig policy; adapt the widget part of page.cpp (globals -> an instance, palette/metrics -> a `Theme`);
build what is missing (layout containers, page stack + transitions, spatial nav, real text field with IME/clipboard,
RTL/CJK font fallback, image/thumbnail widget, virtualized lists, drawers, modal stack, dropdown/tabs/tooltip,
per-monitor DPI, controller glyphs). Afterwards the mod links the same kit sources (pinned copy) for its own drawings.

Design tokens are the launcher's (LAUNCHER-INVENTORY §4): stage 1080 units high, light `#EBEBEB/#FFFFFF/#2B2B2B`
accent `#1E64E6`, dark `#2A2A2D/#434349/#F3F3F3` accent `#5CB8FF`, contrast 0.6/1.0/1.5/2.0 with 4.5:1 text, Nunito
56/42/34/30/25/21, row 104, header 126, hint bar 112, margin 72, tile 372, radii 12/14/20/18/30, no shadows, page 220 ms
cubic-out, modal 200 ms, panel 240/180 ms, toast 240 ms, picture-into-Play-tile 480/350 ms. Strings: the launcher's 15
flat JSON catalogs for our chrome; upstream's `i18n/ui/*.po` for the setting rows the recorder produces.

## 5. What goes where

| launcher feature (72 rows, LAUNCHER-INVENTORY §2) | destination |
|---|---|
| CORE (37): home + dock, Settings frame + 6 game pages, appearance, mods, checklist, what's new, file picker, OSK, modals, generic toasts, welcome flow, language | fork `ui/pages` + `ui/kit` |
| ONLINE (24): friends panel, lobby, previous races, report, blocked players, server picker, Nextendo, profile/PIN, privacy consent, voice & camera, friend toasts, seat/queue states | MKWMP mod, through the ui extension: `Online` overlay tab, Friends home item, Options page with sidebar |
| LAUNCHER-ONLY (11): overlay window tricks, self-updater, tray/autostart, Wine handling, winmm/mod install, runtime pinning, launch port, overlay shortcut | dropped (the runtime is the app now); the overlay shortcut becomes a core overlay setting |

Mixed rows: the welcome flow's game step is CORE; its consent/name steps become a mod-contributed welcome page.

## 6. Plugin "ui" extension (proposed API, not upstream's version numbers)

Shipped as a named extension (`api->extension("ui", 1)`) so it does not consume upstream's plugin API numbers.

- **Declarative, recorded build pass.** A mod's `build(ui, ctx)` callback only appends descriptors (rows, buttons,
  lists, cards, text, images by texture id) and reads last frame's interactions by id; the runtime lays them out and
  draws them in our look. Mods inherit theme, focus, gamepad, touch, i18n and DPI for free, and look native.
- **Registrations** (`MkwUiApi`, every entry takes a `ctx` pointer — today's table has none):
  `page` (layout `CONTENT` or `SIDEBAR_CONTENT` with `nav_item`s), `tab` (overlay tab, e.g. `Online`), `home_item`
  (dock icon / home card / sidebar entry / badge), `toast`, `remove`. Dynamic: add/remove at any time, so `Online`
  appears when the mod is on.
- **Both processes.** New optional export `mkw_ui_init` called in the start-screen process and in the game. Today a
  mod library loads in the start screen only when Options is pressed: home items need an enabled mod loaded at start.
- **Crash isolation:** every callback under `plat_guard_run`; a fault drops that owner's items and shows one notice.
  Today mod pages are NOT guarded (`plugin.c:125-129`) and `plat_guard_run` before `mem_init` in the start-screen
  process is unverified — test first.
- **`canvas` (in v1):** a region the mod fills with triangles (API 5 path) for what descriptors cannot express
  (camera tiles); the runtime clips it to the region and guards the callback.

## 7. Phases

| phase | scope | done when |
|---|---|---|
| 0 | `ui/kit` extracted from the mod's ingame code, Theme tokens, headless tests (instance state, injected clock/strings/fonts, CPU rasteriser + golden images per widget, GalleryPage.xaml as reference), CI on Windows + Linux | kit gallery renders in a test window on both OSes |
| 1 | start screen: `ui/shell` window host + core pages (Home, Settings from the recorder, Mods, Checklist, What's New, Welcome/Setup, Profiles, Update, About); Play sequence de-duplicated into one logic call; `MKW_UI` switch | the fork boots to our Home, plays, nothing online inside; classic still selectable |
| 2 | overlay: F1/shortcut opens our overlay (game picture shrink into Play tile, core tabs: Game, Settings, Mods, Quit) on the Vulkan path | in-game overlay = our look; upstream menu still under `classic` |
| 3 | "ui" extension + MKWMP mod contributions: `Online` tab, Friends home item + sidebar, Options `[sidebar \| content]`, toasts; mod's own ingame page moved onto the extension | mod off = no trace of online anywhere; mod on = today's online features |
| 4 | Linux native packaging, retire the WPF launcher's duplicated pages (or keep it as a thin installer), fork release `0.1.2x-mkwmp` with the native UI | user's call on the WPF launcher's fate |

UI-only fork builds never change the game id, so testing is "swap mkw.exe".

## 8. Decisions (user, 2026-11-29)

1. **Licence:** the ported launcher/ingame UI code is released under **MIT inside the fork** (the owner is its sole
   author); MKWMP itself stays GPL-3.0-or-later. Nothing from NSW-Home, ideas only.
2. **"Nothing online" = no online *play*.** The fork keeps everything upstream has, LAN play included (mkw-recomp
   supports LAN; MKWMP supports online). Everything about MKWMP's online servers (server picker, seat, friends, lobby,
   voice/camera, report, privacy, names...) lives in the MKWMP mod: Mods > MKWMP > Options and the `Online` tab.
3. **`canvas` ships in v1** of the "ui" extension, beside the descriptors (crash-guarded like every callback).
4. **The WPF launcher becomes a thin Windows installer/updater** after phase 4: first install (dump, fork runtime,
   mod) and updates of the fork and the mod; all its pages go away.