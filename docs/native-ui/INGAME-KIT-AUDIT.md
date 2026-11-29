# In-game kit audit (native/probe/src/ingame) for a shared `mkwui` library

Date 2026-11-29. Read-only audit; nothing built or run. Line counts: page.cpp 3000, core.cpp 838, model.h 689, kit.cpp 405, cards.h 172, settings.h 165, toasts_basic.cpp 138, internal.h 108, toasts_exact.cpp 83, kit.h 74, fonts.c 21, imconfig_mkwmp.h 15; tests/test_ingame.cpp 1442.

## 1. What the kit implements

Short version: it is not a widget kit. It is a drawing helper layer (kit.cpp/kit.h) plus one 3000-line page (page.cpp) that holds every widget as a free function in an anonymous namespace over one global state struct (`g_ui`, `g_p`). There is no ImGui window or widget use at all: ImGui is a draw-list library only (NewFrame, draw lists, Render, then core.cpp turns the lists into the runtime's triangles). All hit-testing, focus, scrolling and input are hand-written.

| Area | What exists | Where |
|---|---|---|
| Theme tokens | Colours are not tokens in code: the launcher sends its live palette (`OverlayPalette`) in the view JSON, so dark/light/contrast come for free from the C# side. Metrics are hard-coded "stage units" (1080 high; kHeader 126, kHintBar 112, kPaneX, kPanelW 700, toast constants in cards.h). No Brush.* table, no light/dark switch of its own. | model.h `OverlayPalette`, page.cpp `Paint` |
| Fonts | Nunito Regular/SemiBold/Bold/ExtraBold embedded by fonts.c (C23 `#embed`). `BuildFonts(scale)` builds a private `ImFontAtlas` off the present thread; one bake per (weight, em) the page uses (about 20 sizes), baked at the exact pixel size (oversample 1, pixel snap), page bakes capped at 1.5x. Glyph ranges: Latin, Latin Ext-A, Cyrillic, punctuation, arrows. No CJK/Thai/Arabic/Devanagari (falls back to ImGui's glyph). Atlas uploaded via `texture_create`. | kit.cpp 270-405, core.cpp 107-180 |
| Text helpers | `Measure`, `Wrap` (WPF word wrap), `Trim` (CharacterEllipsis), `kLine=1.364` Nunito line-height factor, `Px(em,s)` | kit.h |
| Icons | `DrawIcon`/`FillIcon`: the launcher's Icons.xaml path data (24x24, 38 named icons) stroked with round caps; gamepad button glyphs (A/B/X/Y/LB/RB/Start) drawn by `Glyph` | kit.cpp, page.cpp 648 |
| Widgets (page.cpp, all file-local) | `Button` (Outline/Primary/Secondary/Ghost/Danger/Bottom), `Switch` (120 ms knob slide), `Row` (Plain/Value/Toggle/Chevron, captions), `Section`, `Avatar` + presence dot, `SliderRow`, `BindRow` (3 cells), `Spinner`, `FocusRing` (gradient stroke, `RingColour`), hover/press fills, scroll region (`BeginScroll/EndScroll`: critically damped spring from ScrollMotion.cs, edge padding, `FadeEdges` via vertex alpha, scrollbar), modal (`Ask`, `AskChoice`, scale+fade in), hint bar with button glyphs, on-screen keyboard sheet and centred number pad, friends sidebar (700 wide slide-in), friend/lobby/player rows, cursor, toasts (cards.h model + toasts_exact.cpp, 240 ms slide / 200 ms fade / 220 ms out). | page.cpp |
| Animation | Hand-rolled: `EaseOut/EaseIn` (cards.h), `Glide` spring, `Slide`/`VtxShift`/`VtxScale`/`VtxFade` post-process vertices already emitted (mark + rewrite), timestamps in `g_ui` (`opened_at`, `changed_at`, `modal_since`). No generic tween/animator object. | page.cpp 309-375, 697 |
| Gamepad focus/nav | `Stop` list rebuilt every frame (id + rect + area), `Area` enum (list, pane, modal, panel, keys), `HandleNav(Nav, held)`, repeat handling (slider steps 10 after 1 s), `Hands` (Gamepad/Keyboard/Mouse) switching, pointer hit-testing and wheel, right-stick scroll, A/B/X/Y/LB/RB/Start semantics hard-wired to this page. Focus is by string id. | page.cpp 103-130, 786-860, 1038-1300 |
| Text/i18n | None in the kit. Every string comes from the launcher view (`OverlayTexts`, `FriendsTexts`, `ReportTexts`) or from the runtime (settings rows). Only fallbacks in English. | model.h |
| DPI | One scalar: picture height / 1080 (`scale`, min 0.5). All layout is in stage units times `s`. Fonts rebaked when the scale changes. No per-monitor DPI, no 4:3/ultrawide logic beyond width. | core.cpp 162-170 |
| Images | One: the Game pane's live game picture (`SetGameTexture`, `GamePicture`). Avatars are initials on a disc. | page.cpp 298 |

### Fidelity to the WPF look
Good where it was checked, by intent and by comments citing XAML names: it ports SettingsPage/CategoryList geometry (items 460 wide, 110 high, EdgePadding 130, FadeEdges 120), SettingsRow, ConsoleButton kinds, FocusRing gradient, ModalHost scale 0.96->1, ToastHost metrics, FriendsPanel (700 wide), OnScreenKeyboard, ScrollMotion (GlideTime 0.045 s), Nunito with the launcher's sizes and the 1.364 line factor, Icons.xaml paths, and uses the live palette from the launcher. No shadows (WPF DropShadow effects are not reproduced), no blur (the NSFW/blurred thumbnails and any Acrylic-like backdrop are absent), text rendering is ImGui's atlas (greyscale, snapped) not ClearType/DirectWrite. I did not do a pixel diff; the tests check geometry and timing, not pixels. Assume close for the ported pages and unverified elsewhere.

### Launcher pages already reproduced (of about 45 XAMLs)
Reproduced: overlay main list (launcher entries + runtime settings tabs), Game pane (Quit/confirm, picture), Lobby + lobby player page + Report modal, Settings (runtime tabs through plugin API 6: rows, toggles, choice lists, sliders, bind rows with capture, reset), Friends sidebar (incl. Nextendo variant, add-by-code field), on-screen keyboard and number pad, in-game text entry (nn::swkbd), toasts, modal/choice modal, hint bar.
Not reproduced: Home, Setup/checklist, Mods (ModsPage, browser, store, detail, link, OptionRows), PickerSidebar, Settings sub-pages (Online, Voice, Nextendo, Privacy, PreviousRaces, RacePage, BlockedPlayers, HiddenServers, CameraTest, Appearance), WhatsNew, TopBar, Gallery. The kit has just enough for the overlay's slice.

## 2. Dependencies: plugin/game vs pure UI

The seam is cleaner than the file layout suggests, but only in the "what" not the "where".

Coupled to the plugin API / game / launcher:
- core.cpp (all): `MkwOverlay`, `triangles`, `texture_create/destroy`, `overlay_set/overlay_show/overlay_capture/overlay_picture`, pad/key/mouse event decoding, the font-bake thread, the pollers, the action thread, fault callback, `IngameHost` (`request` to the launcher's local API with the bearer, long polls on /local/v1/toasts and /overlay/view, POST /overlay/action).
- toasts_basic.cpp: `MkwOverlay` rect/text (API 4 fallback). Mod-only; drop from a shared kit.
- settings.h / page.cpp `NavItems`, `ReplayTab`, `SetValue`: `MkwPluginApi.settings_tabs/rows/set`.
- model.h: the launcher's JSON schema (view, toasts, friends, report). Product data, not UI.
- page.cpp: `Act(...)`, `View()`, `Host()`, `NowMs()`, `Log()` calls inside widget callbacks, `ingame.h` entry points, `EntryStart/Wait` (blocks a guest thread), `g_open`, `CloseOverlay` back into core.cpp.
- internal.h / ingame.h: the contract between those.

Pure UI (needs only ImGui + std):
- kit.h / kit.cpp: `Col`, `Px`, `Weight`, `FontSet`/`BuildFonts`/`UseFonts`/`FontFor`, `Measure`, `Wrap`, `Trim`, `DrawIcon`, `FillIcon`. Only external symbols: the four `mkwmp_font_*` arrays from fonts.c. Genuinely move-as-is (plus an `ImFontAtlas` ownership hook, see 3).
- cards.h: toast stack timing model (std only, mutex). Move-as-is for the data; the drawing is in toasts_exact.cpp (ImGui + kit + `ToastBox`; only `internal.h` for declarations). Move with a small header split.
- fonts.c: only if the toolchain supports `#embed` (recomp already uses it in menu_look.cpp, so yes on the shipped toolchains).
- The widget code in page.cpp (lines about 240-760: `Paint`, `Text*`, `RectFill/Line`, `Slide/VtxFade/...`, `FocusRing`, `Button`, `Switch`, `Row`, `Section`, `Avatar`, `Glyph`, scroll regions) is pure ImGui draw-list code but sits in an anonymous namespace and reads `g_ui` (focus, hands, hover, stops) and `g_p` (palette, alpha, scale, draw list). It is extractable, not as-is: it needs `g_ui` split into a reusable `UiState`/`Frame` object.

Candidate split for `mkwui` (C++17: kit.cpp uses nothing newer in the headers I read, but the build is `-std=c++20`; test with 17):

| Move as-is | Adapt | Leave in mod |
|---|---|---|
| kit.h, kit.cpp (fonts, text, icons), fonts.c (+ add a font-data registration API), cards.h (toast model), the imconfig header (as a policy header) | page.cpp widget section, `Stop`/focus/nav core, scroll region + spring, hint bar, modal frame, on-screen keyboard/number pad, toasts_exact.cpp (take palette/metrics via a `Theme` struct, drop `ToastBox` test hook coupling), the triangle `Submit` back end from core.cpp (generic "ImDrawData to MkwDrawList" is reusable by any plugin; the runtime itself uses SDL3/SDLRenderer backends) | core.cpp (all else), toasts_basic.cpp, model.h, settings.h, the page's lobby/friends/report/game-entry screens, ingame.h |

## 3. Dear ImGui versions, config and ABI

- Mod: `native/probe/third_party/imgui` is 1.91.8 (IMGUI_VERSION_NUM 19180), only the core files (imgui.cpp, imgui_draw.cpp, imgui_tables.cpp, imgui_widgets.cpp, headers, stb). No backends.
- Runtime: `mkw-recomp/runtime/third_party/imgui` is 1.91.9 (19190), plus backends/ (SDL3, SDLRenderer3, Vulkan). One minor version apart.
- imconfig: the runtime's is stock (all defaults, no user define seen); the mod's `imconfig_mkwmp.h` (via `-DIMGUI_USER_CONFIG`) sets `IM_ASSERT` to a no-op, disables demo, debug tools, Win32 functions, default shell functions, file functions and obsolete functions. This is a layout-affecting difference only in what is compiled out, not struct layout, but it does mean the two builds are not the same ImGui. For a shared library, the sane config is the mod's (no abort, no file/shell) plus whatever the runtime needs; the runtime uses the ini/IME/clipboard paths of its backends, so one shared `imconfig` needs a per-consumer toggle (the library should not call IO functions).
- Can they share one copy? Source-wise yes: bump the mod to 1.91.9 (the kit uses only draw-list, `ImFontAtlas::AddFontFromMemoryTTF`, `ImFontConfig`, `ImFontAtlasFlags_NoMouseCursors`; these are stable across 1.91.8 to 1.91.9; atlas API changes come in 1.92 (dynamic fonts, `ImFontAtlas` rewrite, `ImTextureRef`) which will break kit.cpp's baking design, so pin both at 1.91.x and plan the 1.92 migration separately). Binary-wise, no: one DLL cannot hand ImGui objects to the other.
- ABI / process-level concerns when runtime and mod DLL each carry ImGui:
  - Symbols: the mod builds with `-fvisibility=hidden` and exports only `mkw_plugin_init`, so its ImGui does not collide with the runtime's on Linux or Windows. Keep that for any mod using `mkwui`. A statically linked `mkwui` in the runtime and again in the mod yields two independent copies and two sets of globals (`GImGui`); this is fine and is the current model.
  - Contexts: each copy has its own `GImGui`; the mod creates its own context and sets it before use (`SetCurrentContext` in core.cpp). Never pass `ImDrawList*`, `ImFont*`, `ImGuiContext*`, `ImFontAtlas*` across the DLL boundary; only the flat `MkwDrawList` vertex arrays (as today). If mods also draw into the runtime's context (a possible "mods use runtime UI" design), the mod must use the runtime's copy of ImGui, which requires exporting an ImGui function table (like `ImGui::SetCurrentContext` + `SetAllocatorFunctions` handshake from the ImGui FAQ) and identical `IMGUI_VERSION_NUM` and `imconfig`. That is fragile; prefer the current "plugin draws its own context, hands over triangles" model, and use `MkwPage` (API 5/6 `settings_tab`) for simple mod options.
  - Allocator: both copies default to `malloc/free` from their own CRT. With the mod built by zig (mingw-w64 CRT `x86_64-windows-gnu`) and the runtime on MSVC/clang CRT, memory must not cross (nothing does today). If a shared kit ever returns owned buffers across the boundary, call `SetAllocatorFunctions` with the host's allocator in both.
  - Font atlas: `FontSet` is per context and per bake thread; the kit builds its atlas off-thread, uploads the pixels through `texture_create`, and stores the handle as `ImTextureID`. A shared library must keep the atlas-ownership/"bake off thread" model explicit: no ImGui calls that need the context on the bake thread. Two copies mean two 16-ish MB atlases in memory at 4K; the runtime's menu uses Roboto, the kit uses Nunito.
  - Static construction/thread-safety: the kit has file-static globals (`g_fonts`, `g_font_lock`) per copy; fine.
  - Compiler/CRT mixing: the mod is built with zig c++ (libc++? check) while the runtime may use MSVC or clang-cl; do not expose `std::` types or exceptions across the boundary. The mod uses `-fno-exceptions -fno-rtti`; the runtime does not necessarily. A shared static lib must compile under both flag sets (no `dynamic_cast`, no `throw`).

## 4. Gaps for a full launcher / runtime UI

The kit covers the overlay's slice; the runtime's launcher and menu need a widget layer, not a page.

1. Retained widget/layout API: everything is immediate-mode with absolute stage coordinates (`Row(spec, x0, y, x1, ...)`, manual y advance). No layout containers (stack/grid/flow), no sizing, no measure/arrange, no clipping stack beyond `g_clip_y0/y1`.
2. Page/navigation model: no page stack, back stack, or transition (only per-element fade/slide by hand). WPF's ViewMap/page frames need `PushPage/PopPage` with focus restoration.
3. Focus system as a library: `Stop` + `Area` + string ids are in `g_ui`. Needs spatial navigation (nearest in direction) instead of mostly-ordered lists, per-container memory, focus scopes and trapping for modals, plus mouse/keyboard-hover equivalence. Current nav is hard-wired to this page's regions.
4. Scrolling lists: one region type (vertical, smooth, edge padding, fade); no virtualization (every row is drawn each frame), no horizontal carousel (WPF `Carousel` style), no scroll anchoring, no sticky headers.
5. Text input: only an on-screen keyboard fed by nav and a handful of HID keys, with a fixed sheet and A-Z 0-9; no real text field widget (caret, selection, IME, clipboard, bidi, shaping), no Steam keyboard hook. The runtime has `text_entry.cpp` and `ui_bidi.cpp`; the kit has no equivalent.
6. Fonts/i18n: Latin/Cyrillic only; the runtime ships Arabic and Devanagari fonts, bidi, and a CJK path (system fonts merged). The kit needs font fallback stacks, runtime language switching and RTL layout mirroring. The launcher XAML sends all strings; a native launcher needs its own string tables and plural/format handling.
7. Images: no thumbnail loader, cache, rounded/cropped image widget, blur/pixelate (needed for the Mods store), animated spinners, SVG brand marks (the runtime already uses nanosvg).
8. Drawers/panels: only the fixed 700-wide friends sidebar; need a generic side drawer with scrim, drag/close and focus handoff.
9. Modal stack: `Modal` is a single slot (a modal replacing another re-uses `opened_at`). Need a stack with z-order, focus restore, backdrop dimming levels.
10. Controls missing: dropdown/combobox, checkbox, radio, tab strip, progress bar, tooltip, context menu, toggle groups, slider with text edit, color picker, list-with-selection, search box.
11. Theming: no token table; light/dark/contrast depends on the launcher's JSON. A native kit needs the Colors.Dark/Light tokens (Brush.Background/Surface/Accent/... listed in Themes/Colors.*.xaml) plus Palette.cs contrast derivation in code.
12. DPI and layout: single 1080-high scale; no per-monitor DPI, no window resize reflow, no safe area or ultrawide handling, no touch/Deck 800p tuning.
13. Accessibility/input glyphs: glyphs are hard-coded Xbox letters; the runtime has `pad_icons` for several layouts.
14. Platform: `fonts.c` needs C23 `#embed` (fine in the runtime's toolchain, already used there); Linux build of the kit is exercised by `build_plugin.py` but the Windows-first rule means the Linux visual path is unverified.

## 5. Test coverage and headless operation

- tests/test_ingame.cpp (1442 lines, about 12 test functions, one `CHECK` macro, no framework): TestModel (JSON parse of launcher fixtures), TestTiers (by API table sizes), TestToastsBasic and TestToastsExact (positions, 240/220/260 ms timing, FPS room), TestPage (nav by synthetic pad/key/mouse events, actions posted), TestSettings and TestSettingsApi5 (runtime settings via fake API 6, sliders, holds, bindings capture), TestFault (draw fault path), TestFriendsModel/TestFriends/TestFriendsNextendo (sidebar, keyboard, add-friend), TestGameEntry (blocking text entry with a second thread).
- How it is headless: the whole mod is dependency-injected. `IngameHost` (request/log/now/sleep/thread_start=NULL) plus a fake `MkwPluginApi` that records `triangles` into vertex lists, textures and rect/text calls; a stub launcher serving real fixture JSON (tests/data/ingame_*.json, written by the launcher's own harness, so the schema is cross-checked); pollers and the action thread are stepped manually (`ToastPollStep`, `ViewPollStep`, `ActionStep`); the clock is injectable (`test::SetClock`); fonts are baked once and kept (`BuildFontsNow`); `PageState()` returns a JSON state line; `test::ScrollTarget/ScrollMax`, `test::Boxes()` expose layout. Run by `python native/probe/build_plugin.py --test-ingame` on a Windows or x86_64 Linux host; CI covers it in probe-linux.yml.
- What it does not check: pixels (no golden images or screenshot diff), the font atlas contents, widget visuals vs the WPF original, `kit.cpp` in isolation (Wrap/Trim/DrawIcon have no direct tests that I saw), mouse hover animation values, latency or 4K scaling, the Basic tier's text, Linux/Proton real runs.
- To keep `mkwui` testable headless:
  1. Keep ImGui as the only dependency and give the library no `MkwOverlay` or plugin header. The adapter that turns `ImDrawData` into triangles stays in the mod (or a small `mkwui-triangles` sub-target).
  2. Inject everything non-UI: clock (`std::function<uint64_t()>`), logger, font data providers, string provider, and the action sink (replace `Act(...)` string POSTs with a callback). Make `g_ui` an instance (`mkwui::Context`) so a test can create several.
  3. Add a software rasteriser golden test: render `ImDrawData` to a PNG with a tiny CPU rasteriser (about 150 lines: triangles with per-vertex colour and texture sampling from the baked atlas), compare against stored goldens with a tolerance, per widget (Button kinds, Switch states, Row kinds, FocusRing, modal, toast card) at 1080p and one other size. That is the missing WPF-fidelity gate; goldens can be hand-checked against the launcher's own screenshots (Gallery page, `Views/Dev/GalleryPage.xaml`, is the natural reference).
  4. Add unit tests for kit.cpp (Wrap, Trim, Measure with a fake font or the embedded Nunito, icon path parsing) and for the focus/nav core with synthetic stop lists (spatial navigation, modal trap).
  5. Run the same test binary in CI on Windows and Linux; add a font-load smoke test with `nunito=false` fallback.
  6. Gate the ImGui version in a static test (`static_assert(IMGUI_VERSION_NUM == ...)`) so a bump to 1.92 fails loudly.

## Recommendation summary
Extract first: kit.h/kit.cpp, fonts.c with a font-registration API, cards.h and toasts_exact.cpp (small header split) into `mkwui`; then carve the page.cpp widget section (lines about 240-760 plus the scroll region, FocusRing, Button/Switch/Row, Modal, hint bar, keyboard) out of anonymous namespaces and `g_ui`. Align both repos on ImGui 1.91.9 and keep the mod's `imconfig` as a shared policy with per-consumer toggles. Build the golden-image rasteriser test before porting the runtime's pages.
