# NSW-Home: reference study for the native C++ launcher port

Read-only study of `C:\Users\alcmo\Projects\_ref\NSW-Home` (shallow clone of github.com/daniel-madrid-07/NSW-Home).
Nothing from it was built or run. Line numbers are from this clone; `src/ui.cpp` is 918 KB, so use them as search anchors.
CRLF line endings: when grepping with `$` anchors add `\r?`.

## 1. License

**GNU GPL version 3.0** (verbatim FSF text in `LICENSE`; `README.md:321-323` says "GNU General Public License v3.0").
No "or later" wording anywhere (README, LICENSE, no SPDX/GPL headers in `src/*`). Treat it as **GPL-3.0-only**.
The LICENSE file carries no copyright line; the author is the repo owner (daniel-madrid-07).

What it means for us:

| Target | Verdict |
|---|---|
| MKWMP (GPL-3.0-or-later) | Copying snippets is legally possible (GPLv3 into a GPLv3+ project), but the combined file/binary can then only be distributed under GPL-3.0 (we lose the "or later" option for that code). Must keep the original notice, mark our changes, and name the source and author in the file header and in the credits. |
| mkw-recomp fork | `LICENSE` is **MIT** (Copyright (c) 2026 Adria). Its README states: "from GPL projects, ideas only". Copying NSW-Home code into it would make the linked binary GPL-3. **So: no code copying into mkw-recomp. Ideas and clean-room re-implementation only.** |
| Linking | Not applicable (it is an application, not a library; the repo has no library target). |

Recommendation: use it purely as a reading reference. Write our own C++ from the behaviour described here. If a specific routine is ever copied into the MKWMP-licensed launcher tree, record file, function and commit in the file header.

Non-license caveats (important, independent of GPL):
- The UI is a **pixel-measured imitation of a game console's HOME menu** ("measured on walkthrough.mp4 at 124.7 s", frame tables read off captures, e.g. `ui.cpp:60-118` palettes, `ui.cpp:1348-1359` ring gradient colour tables, `LL()` at `ui.cpp:4206`). The layout constants, palettes, animation timelines, sounds and wording are another company's look and feel. Do not copy these numbers, and do not copy the "console" visual identity. GPL covers the code, not a right to reuse that trade dress.
- `src/lang_strings.inc` (1.1 MB) maps Spanish source strings to message ids in the console's firmware; the real wording, fonts (`fwfont.cpp`) and sounds (`fwsound.cpp`) are read from the user's own firmware at run time. We have no such source and must not do this. Its i18n mechanism is useful as an idea only (section 2).
- Screenshots in `docs/` show third-party game art. Do not reuse any image, icon (`assets/app.ico`) or the name "NSW-Home".

### THIRD_PARTY.md (dependencies)
- Every build: TweetNaCl adapted in `src/fr_crypto.cpp` (public domain); SHA/HMAC/ChaCha/AES written from specs; amiibo layout follows amiitool (MIT) but code is its own.
- Windows: Microsoft Edge WebView2 SDK (`third_party/webview2/`, BSD-style); everything else is OS (Win32, Direct2D, DirectWrite, WIC, XInput, CNG, WinHTTP).
- Linux/macOS/Android: SDL2 (zlib), Cairo (LGPL-2.1 or MPL-1.1), pixman (MIT), FreeType (FTL or GPL-2.0), libpng, libjpeg-turbo, fontconfig, zlib.

## 2. Architecture

### Overall shape
Single huge translation units, almost no layering: `ui.cpp` (all screens, 20k lines), `main.cpp` (Windows shell, 4.8k lines), `friends.cpp`, `pads.cpp`, `app.h` (shared state/enums, `Btn`, `Sfx` at `app.h:424`). Cross-platform is done by a **Windows API shim**: `src/port/win/windows.h`, `d2d1.h`, `bcrypt.h`... re-implement the few Win32 names the shared sources use, so `ui.cpp` compiles unchanged on Linux/macOS/Android (`CMakeLists.txt:30-35`, `src/port/compat.cpp`). Pragmatic but ugly; we should not copy the pattern.

### Renderer abstraction (one UI, Direct2D or Cairo)
- The whole UI draws through one small immediate-mode 2D API, `namespace gfx` in `src/gfx.h`: `Begin/End`, `Rect, RRect, RRectStroke, RRectStrokeGrad, Circle, Line, Arc, Triangle`, `Text/TextWrap/TextSpaced/TextWidth`, `Image(Img&, ...)`, `PushClip/PushScale/PushRotate/PushOffset/PopTransform`, `PushLayer(opacity)/PopLayer` (gfx.h:90-200).
- Two backends implement the same header: `src/gfx.cpp` (Direct2D + DirectWrite + WIC, Windows; window target in `src/gfx_window.inc`) and `src/port/gfx_cairo.cpp` (Cairo + FreeType + libjpeg; SDL streams the result into a texture, `main_sdl.cpp:431,496`). `ui.cpp` only does `using namespace gfx;`, so there is no virtual interface; the backend is chosen at link time.
- `gfx_window.inc:1-24`: window target fallback chain (D3D11 default adapter, monitor adapter, WARP, software D2D), device-lost recovery, `PaintFailure` GDI message. A good checklist of failure modes for a rendering layer.
- Cairo backend is not naive: it records each frame as a list of `Step`s (`gfx_cairo.cpp` ~217 `Make`, 1223-1379 `Same/Differences/DrawPart/Replay`) and **redraws only the damaged rectangle** (`FrameDamage` ~1468, `VerifyRedraw` ~1379). That is the "frame display list + damage diff" idea; for a GPU backend it is not needed.

### Layout system
- **Fixed design space 1280x720** (`gfx.h:14-15`), scaled and letterboxed to the window by the render-target transform (`Fit`, `ViewBase`, `ToDesign`, `PixelsPerUnit`, `SideRoom` for ultrawide: gfx.cpp:258-390, gfx_cairo.cpp:1132-1580). Screens never see DPI or window size.
- No layout engine at all: every screen hard-codes coordinates. Lists share a `ListLay` struct (`ui.cpp:4196`, `LL()` 4206, `PanelLay()` 4221) with `LayRows` computing row heights; two style variants return different constant sets.
- `Px()/Snap()` (`ui.cpp:760-766`) turn 1920x1080 pixel measurements into units and snap hairlines to whole pixels.

### Retained vs immediate
**Pure immediate mode.** `ui.cpp:1-2`: "each frame the current screen draws itself and registers its clickable regions." Each frame `ui::Draw` (`ui.cpp:19789`) clears `hits` and `scrollers`, draws the top screen of a `stack` (`std::vector<Scr>`, `ui.cpp:124`), and `AddHit(x,y,w,h,std::function)` (`ui.cpp:463-474`) registers mouse regions. State lives in file-scope globals (`homeRow`, `gi`, `settings`, `dlg`, `entry`...). Settings pages are data: `Row{label,value,act,kind,...}` / `Cat{name, rows() lambda}` / `ListPage` (`ui.cpp:154-187`), rebuilt each frame via `p.cats[p.cat].rows()`.

### Animation system
- No tween library. Three tools:
  1. `Smooth(float& v, target, dt, speed)` (`ui.cpp:480-485`): exponential approach `v += (t-v)*(1-exp(-speed*dt))`, snap within 0.05. Used for every scroll position (`homeScroll`, `allScroll`, `p.scroll`, `catScroll`).
  2. Hand-tabulated timelines: `FrameTable(const float* v, n, seconds)` (`ui.cpp:862`) linear-interpolates per-frame values read off a capture at 60 fps; `SmoothStep`, `Lerp(table)`, `EaseOut2` (`ui.cpp:1870-1880, 17013`).
  3. Timestamps: `double xxxAt` fields compared with global `now` (e.g. `pressAt`, `flow.endAt`, `optOpenAt`, `dlg.openAt`).
- Screen transitions: `struct Transition` + `StartTransition(opening, apply)` + `TransitionCover()` (`ui.cpp:837-930`): fade-out, blank frame, apply (the actual `Push/Pop`), fade-in; the footer stays fixed. `Push/Pop` at `ui.cpp:959/979`.
- Cursor: single focus outline, old one becomes a fading `Ghost` (`ui.cpp:1306-1330`, `Cursor()` 1470, `CursorItem()` 1460); `BumpCursor` nudge at list ends; rotating angular-gradient ring (`RRectStrokeGrad`).
- Redraw policy: `ui::Animating()` (`ui.cpp:19838`) = `now < activeUntil`; `Touch()` (`ui.cpp:476`) extends it 1 s. The loop only renders when foreground, animating, or paint requested (`main.cpp:4747`), otherwise sleeps 100-250 ms. This is how it stays at ~0 CPU idle.

### Focus / gamepad navigation
- Input is normalised to `enum class Btn` (Up/Down/Left/Right/A/B/X/Y/L/R/Plus...) from XInput (`pads_win.cpp`, `main.cpp`) or SDL_GameController (`main_sdl.cpp:686-770`), with stick-to-dpad repeat in `pads.cpp`. `OnButtonImpl(Btn)` (`ui.cpp:19684`) first handles a dialog (`DialogButton`), then dispatches by `stack.back()` to per-screen `XxxButton(Btn)` handlers (`ui.cpp:19695-19726`).
- Focus is **explicit integer state per screen** (no focus graph): home `homeRow/gi/si` (`ui.cpp:131-133`), list `ListPage.cat/row/inRows/sub` (`ui.cpp:176`), OSK `entry.oskRow/oskCol/oskX`. `ListButton` (`ui.cpp:5441`) is the model: two columns [category | rows], Right/A enters rows, Left/B leaves, `NextRow(rows, row, d)` skips headings/disabled/gaps, a slider consumes Left/Right, a `Users` row has a sub-cell index, reaching the end plays `Sfx::Bump`.
- Mouse is a second input path that moves the same state: `MousePress/MouseMove/MouseStop/MouseFrame` (`ui.cpp:605-760`) with touch-style drag and coast on lists (`Scroller`, `MouseDrag`, `ui.cpp:498-600`); wheel is mapped to Up/Down (`OnWheel`, `ui.cpp:19779`).
- Footer hints (`Hint{glyph,label,Btn}`, `DrawHints`, `ui.cpp:1132-1230`) are also clickable and cross-fade on screen change.

### Text rendering and fonts
- D2D backend: DirectWrite `IDWriteTextFormat` cache by (size, weight) (`gfx.cpp:484`), layouts cached by `CacheKey` (`gfx.cpp:583-700`), custom in-memory font via `SetFont`, per-language font via `SetLanguageFont(ttf, systemFamily, locale)` (`gfx.cpp:202`), faux-bold `SetTextEmbolden`, text scale. Ellipsis trimming and wrap built in.
- Cairo backend: FreeType faces, own shaping/line-break (`Shape`, `Build`, `Lay`, `gfx_cairo.cpp:737-945`), glyph outline cache (`GetGlyph` 584), fontconfig fallback per codepoint (`MatchSystemFont` 426-487), CJK line-break rules (`lang.cpp:693-735`).
- Text goes through an optional `TextFilter` hook (translation) and `TextTap` hook (accessibility reader).

### Image loading / thumbnail cache
`struct Img {path|mem, maxSize, fitW/fitH, bmp, generation, failed, ahead}` (`gfx.h:27-53`): decode lazily on first `Image()` call, cache the GPU bitmap inside the `Img` itself, re-create when `generation` changes (device lost), `failed` flag to avoid retrying. `Preload(Img&)` + a single worker thread (`AheadWork`, `gfx.cpp:832-925`) decodes to premultiplied BGRA ahead of time; `Decoded()` lets a page spread first decodes over frames. Friends' pictures use `jpegOnly` + square <=256 px guard (`kStrictSide`) because the bytes are untrusted. Worth copying as an idea: per-widget `Img` handle with lazy decode, worker thread, generation counter.

### i18n
`lang.h/lang.cpp`: source language is Spanish; every drawn string is looked up at draw/measure time via `lang::Tr(es)` through `gfx::SetTextFilter`. Table: `lang_strings.inc` (F lines = firmware-message ids, O lines = own translations); `%1..%9` / `%#1` patterns for runtime-built strings (`Match`, `ByPattern`, `lang.cpp:343-455`); falls back to Spanish and records `Missing()`. Also date/clock/number formatting per language (`Clock/Date/Number`, `lang.cpp:737-800`). The idea to keep: **string key = source text with %N placeholders + draw-time lookup + a Missing report**. Our project already has `mkw-recomp\i18n`, so reuse that rather than this.

### DPI scaling
None per-screen: the fixed design space + a single scale; `PixelsPerUnit()` exposes the scale for hairlines/decoding size (`Img.fitW/fitH` decode to exact pixels). Text scale/embolden are separate accessibility knobs (`SetTextAccess`).

### Theming (light/dark, two styles)
`struct Theme {bg,text,sub,line,title,accent,tile,btn,icon,dialog,sep,shadow,panel,focusBg,avRing,allMark}` returned by `Th()` (`ui.cpp:60-118`): `cfg.dark` x `cfg.menuStyle (1|2)` x optional high-contrast `A11yTheme()` (`ui.cpp:7254`). `S2()` branches in layout/animation code make the two styles genuinely different designs, not recolours. Also gfx-level `SetColorFilter(invert|grey)`.

### Sound
`Sfx` enum (`app.h:424`), `PlaySfx` (`main.cpp:3584`, `main_sdl.cpp:1028`), software mixer with preloaded clips (`sfxmix.h`, `mixqueue.h`, `MixLoadClips main.cpp:345`); clips are read from firmware or generated (`fwsound.cpp`). Called inline at every focus move/bump/ok/back.

### Main loop
Windows: `wWinMain` (`main.cpp:4564`), `MsgWaitForMultipleObjects` with 0/100/250 ms timeout (`main.cpp:4745-4803`), pump messages, `PollPads()`, then `ui::Draw(time, min(dt,0.1))` + `gfx::End()`. SDL: same structure (`main_sdl.cpp:1760-1812`, `SDL_WaitEventTimeout`). Background work (scan, friends, update, netplay) runs on threads with `XxxFrame()` pump calls at the top of `ui::Draw` (`ui.cpp:19791-19795`).

## 3. Console-home patterns worth copying as IDEAS

- **Home** (`DrawHome` `ui.cpp:3325`, `HomeButton` 3868): vertical "rows" of focus (`homeRow`: 0 user, 1 games, 2 system buttons); horizontal tile strip with smooth scroll to keep the focused tile in view (`homeScroll` + `Smooth`, 3420), a "press" animation before launch (`StartPress` 1585, `pressAt`), a "running" badge on the tile of the game in use (`DrawRunningMark` 3041). For us: one row of big "profile / mod / room" tiles, focus scroll, press then launch.
- **Dock / system buttons** (`SysBtn`, `DrawS1SysButton` 3249, `DrawStatus` 1669 for clock/battery/network): a bottom bar of round icon buttons plus a status strip. For us: Settings, Friends, Voice, Mods, Quit as a dock.
- **All software grid** (`DrawAll` 3995, `AllLay`, `Glide`): tile grid with scrolling cursor. For us: room/track browser.
- **User page / friends** (`DrawUser` 16566, `DrawUserS2` 16276, `UserButton` 16457, `DrawUserProfile` 15570, `DrawUserRows` 15392, `ui_friends.inc`): sections down the left (`USection`), rows right, a profile header with avatar disc (`DrawAvatar` 298, `DrawDisc` 15372, `DrawPersonDisc` ui_friends.inc:484), friend list with last-played game art (`DrawFriendGameArt` ui_friends.inc:602), friend-code pad (`FSub::Pad`, `fPad`), request cards with Accept/Reject (`fReqBtn`), unsolicited consent dialog (`FriendsConsent` ui_friends.inc:989), "edit picture" framing screen (`DrawAvatarFrame` 16126, `PicFrame` in gfx.h). Sub-pages are `FSub`/`USub` enums with saved focus restore (`fSavedRow/fSavedScroll`).
- **Settings [sidebar | content]** (`ListPage`, `DrawListBody` 5096, `DrawRow` 4743, `DrawSwitch` 4687, `DrawListBody` category column with its own `catScroll`): left column of categories with accent bar, right column of typed rows (`RK::Plain/Toggle/Radio/Slider/Text/Panel/Table/Gap/Storage/Users`), a grey `note` under rows, a `Picker` popup for choices (`Picker` 4409, `DrawPicker` 4440), and "text continues below the last row, so Down scrolls the page" (`p.over`). Declarative `Row`/`Cat` + one renderer is the main transferable design.
- **Virtual keyboard** (`TextEntry entry` 220, `OskLayout/OskKey/OskAct`, `OskMove` 17678, `OskPress` 17661, `EntryButton` 17714, `DrawOsk` 17773, `DrawEntry` 17884): rows of keys with relative widths, cursor remembers its x column across rows (`oskX`), 3 pages x 3 shift states, B erases typed chars first and only then cancels, `numeric/min/max/counter` options, opens with focus on "Accept".
- **Toasts / notices**: there is no general toast queue. A small rounded box with icon and text (`DrawNotice` `ui.cpp:13803`, `NoticeW` 13799) is drawn in the corner (`ui.cpp:19827-19831`), and for the in-game case a separate small layered window is rendered offscreen via `gfx::Snapshot` (`gfx.h:76-80`, "the small notice shown over a game"). Modal dialogs: `Dialog dlg` (`ui.cpp:200`), `DrawDialog` 17254, `DialogButton` 17423, with `busy` spinner and `deafUntil` (ignore input briefly when it appears by itself). For us: build a proper toast queue (id, text, icon, ttl, slide/fade) on top of the same "rounded box + icon + text" primitive.
- **Controller applets** (`DrawPads` 14740, `DrawPadsS2` 14658, `DrawPadTest` 9298, `DrawPadCal` 9445, `DrawRemap` 9708, `DrawPadMap` 10288, `PadsConfigApply`, `padcfg.cpp`, `pads.cpp`): controller order/assign screen with up-to-4 slots, input test with live stick/button view, stick calibration, button remapping with "press the button" capture. Relevant to our racing-wheel settings in the start screen.
- **Hints bar** `DrawHints` 1153 and per-screen hint lists.
- **Lock/sleep/Who screens**: `DrawWho` 16693 (profile chooser), `DrawLock` 8496 (PIN), `DrawSleep` 8586.
- **Embedding the game's picture in its window (Windows)**: not an embed and not a copy of frames. The launcher stays a normal window and the emulator runs in its own window, which is kept exactly underneath/inside it (`ViewerFit`, `main.cpp:1335`); a **DWM thumbnail** (`DwmRegisterThumbnail(hwnd, gameHwnd)`, `main.cpp:1263`) of the emulator's render-surface child (`RenderSurface(game)`) is composited into the launcher's window at the "picture rectangle" with opacity fading (`DwmUpdateThumbnailProperties`, `main.cpp:1276-1321`, `PictureRect` ~1225). The menu paints black beneath it (`main.cpp:1328`). On SDL builds the emulator frame is captured into a streaming texture (`main_sdl.cpp:431-496`). **Not applicable to us**: our overlay runs inside the game process and the game picture is already the Vulkan swapchain image; we just draw our UI over it (alpha, dim, blur optional). The only reusable idea is the fade/crossfade timing and "draw black under the picture when the source disappears".

## 4. NSW-Home's approach vs Dear ImGui (our situation)

NSW-Home is effectively "own tiny immediate-mode 2D API + hand-written immediate widgets + a software/GPU backend per OS". It is NOT a retained scene graph, so the real comparison is "custom immediate 2D layer + bespoke widgets" vs "ImGui + heavy styling".

What a custom renderer approach gives:
- Total visual control: rounded shapes, gradient strokes, layers with group opacity (`PushLayer`), per-glyph fading, pixel-snapped hairlines, 3D-ish tile press, custom focus ring, cross-fading ghost cursors, fixed 16:9 design space that always looks identical.
- Gamepad-first navigation designed in from day one (explicit focus state, consistent hints, sounds).
- Predictable animation (one `now`/`dt`, explicit timelines).

What it costs (and ImGui already solves):
- NSW-Home's cost is huge: ~20k-line `ui.cpp` of global state and magic numbers; a second backend (Cairo) written to match the first; text shaping, fallback, CJK breaking, ellipsis, wrapping, IME-less text entry all hand-rolled. For two small clients and a Vulkan path we would re-implement all of it.
- No accessibility beyond what it hand-built (`SetTextTap`).
- Mouse/touch is a retrofit (`AddHit` lists), no text selection/clipboard except special cases.

Key constraint: **the in-game overlay must draw through the game's Vulkan present path.** NSW-Home's backends (D2D/Cairo) cannot do that; D2D would need interop textures into the swapchain and Cairo is CPU only. Whatever we choose must render into a Vulkan command buffer. Dear ImGui's `imgui_impl_vulkan` already does that in mkw-recomp, and the SDL3 start screen already uses ImGui. Hence:

Recommendation: **stay on Dear ImGui and build our own widget/theme/nav layer on top of it** (a thin "NSW-Home-like" layer written by us), rather than writing a Vulkan 2D renderer:
1. Use ImGui's `ImDrawList` as the "gfx" API (AddRectFilled with rounding, AddBezier, PathArcTo, AddImageRounded, AddText, PushClipRect). That is exactly the `gfx::` surface NSW-Home exposes; the missing pieces are group opacity (`PushLayer`: emulate by multiplying alpha through a style stack, or render to an offscreen texture only for rare cases), stroke gradient (build polyline with vertex colors via `PrimWrite`/`AddConvexPolyFilled` with per-vertex colors), and rotation/scale transforms (apply to vertices after the draw, via `ImDrawList` vertex range transform helper, as ImGui's own "ShadeVertsTransformPos").
2. Own the **navigation model**: ImGui's `NavEnableGamepad` + `NavEnableKeyboard` already gives focus graph navigation; use `SetItemDefaultFocus`, `SetKeyboardFocusHere`, `ImGuiNavMoveFlags`, and render our own focus ring from `ImGui::GetItemRectMin/Max` of the nav-highlighted item (`g.NavId`) instead of ImGui's default frame. Where we need NSW-Home's strict two-column/row semantics (settings [sidebar|content]), keep our own explicit `cat/row` ints like `ListPage`, because explicit state is easier to test and to animate.
3. Port ideas (declarative `Row/Cat` settings description, Smooth/FrameTable/Transition, ghost cursor, hint bar, OSK with column memory, toast queue) as small helpers over ImGui. Both the SDL3 start screen and the Vulkan in-game menu then share one widget library compiled against `imgui` only.
4. Fonts: ImGui's FreeType + `ImFontGlyphRangesBuilder` + merging a CJK/Arabic/Devanagari font (mkw-recomp already ships Roboto, Noto Sans Arabic, Noto Sans Devanagari) replaces NSW-Home's DirectWrite/FreeType shaping. Note: ImGui does not shape RTL/complex scripts; mkw-recomp's existing i18n already handles that or needs HarfBuzz via `imgui_freetype` plus `ImGuiFreeTypeBuilderFlags`/Dear ImGui's new dynamic font support.
5. DPI: use ImGui's `FontScaleMain`/`style.ScaleAllSizes` + a fixed virtual-resolution mapping (design space 1280x720 like NSW-Home) via `io.DisplayFramebufferScale` and a single scale factor; do not hard-code pixels.
6. Idle CPU: ImGui is immediate, so copy NSW-Home's `Animating()/Touch()` idea (render only on input or while animating) for the start screen; in-game overlay renders every frame anyway.

When a retained custom renderer would be better: only if we needed one codebase that renders both through Vulkan and a non-GPU path (Cairo-like), or pixel-identical fixed designs for several backends. We do not.

Net: **adopt NSW-Home's structure of ideas, not its renderer.** The "gfx" layer in our case is `ImDrawList` + a small set of our own helpers.

## 5. What to read in NSW-Home when porting each area (ideas only, then write our own)

| Area | Read these first |
|---|---|
| Navigation / focus | `ui.cpp:19684` `OnButtonImpl` (dispatch), `ui.cpp:5441` `ListButton` (two-column list nav, slider, sub-cell, bump), `NextRow` (nearby, search `NextRow(`), `ui.cpp:3868` `HomeButton` (row/tile focus), `ui.cpp:4149` `AllButton` (grid), `ui.cpp:17423` `DialogButton`, `ui.cpp:17714` `EntryButton`; mouse `ui.cpp:605-760` `MousePress/MouseMove/MouseFrame`; pad polling `pads.cpp`, `pads_win.cpp`, `main_sdl.cpp:686-780` (SDL_GameController to `Btn`); hints `ui.cpp:1132-1230` |
| Animations | `ui.cpp:480` `Smooth`; `ui.cpp:837-930` `Transition/StartTransition/TransitionCover`; `ui.cpp:959/979` `Push/Pop`; `ui.cpp:1306-1500` cursor + `Ghost` + `BumpCursor`; `ui.cpp:1579` `StartPress`/`PressFx`; `ui.cpp:862` `FrameTable`; `ui.cpp:17013` `EaseOut2`; `ui.cpp:3975` `Glide`; `ui.cpp:19838` `Animating`/`Touch` and `main.cpp:4745-4803` render-when-needed loop |
| Settings pages | `ui.cpp:154-187` `Row/Cat/ListPage`; `ui.cpp:4196-4260` `ListLay/LL/PanelLay`; `ui.cpp:4602-4672` `RowBox/LayRows`; `ui.cpp:4687` `DrawSwitch`; `ui.cpp:4743` `DrawRow`; `ui.cpp:5096` `DrawListBody`; `ui.cpp:4409/4440` `Picker/DrawPicker`; `ui.cpp:5347` `DrawOptionsPanel` (slide-in panel); `BuildSettings` (search for it; builds the real settings data); `padcfg.cpp/h` for controller settings; `DrawPage` 7977 (info page) |
| Friends page | `ui_friends.inc` (107 KB): `FSub` states line 17, `DrawFriendDisc` 526, `DrawFriendGameArt` 602, `FriendsConsent` 989, `FriendsToggleSharing` 1002, `FriendsWantFrame` 680 (what to fetch), friend-code pad `fPad`; `ui.cpp:15136` `USection`, `15392` `DrawUserRows`, `15570` `DrawUserProfile`, `16276` `DrawUserS2`, `16457` `UserButton`; data side `friends.h/.cpp`, `fr_dht.cpp`, `fr_crypto.cpp` (P2P/DHT; our service is different, skip) |
| Toasts / dialogs | `ui.cpp:13793-13814` `kNoticeH/NoticeW/DrawNotice`; `ui.cpp:19827-19831` where it is drawn; `gfx.h:76-80` `Snapshot` (overlay window pictures); `ui.cpp:200` `Dialog`; `ui.cpp:17225-17260` `DrawDialogClassic/DrawDialog`; `ui.cpp:17046` `DrawDim` (dim the screen under a dialog) |
| Virtual keyboard | `ui.cpp:220-259` `TextEntry`; `ui.cpp:17600-17760` `OskLayout/OskType/OskErase/OskShiftNext/OskPageNext/OskPress/OskMove`; `ui.cpp:17773` `DrawOsk`; `ui.cpp:17884` `DrawEntry` |
| Image cache | `gfx.h:27-53,150-190` `Img`; `gfx.cpp:832-1060` `AheadWork/Preload/TakeAhead/Decode/Image/ImageSize/Decoded` (D2D) and `gfx_cairo.cpp:2181-2350` (Cairo) |
| Text/i18n | `gfx.cpp:484-820` (DirectWrite cache), `gfx_cairo.cpp:289-945` (FreeType shaping, fallback, wrap), `lang.h`, `lang.cpp:624` `Tr`, `lang.cpp:343-455` pattern matching, `lang.cpp:693-735` line-break rules |
| Theme | `ui.cpp:60-118` structure only (do not copy the colour values); `ui.cpp:7254` `A11yTheme`; `a11y.cpp/h` |
| Render robustness | `gfx_window.inc:1-60` fallback chain and diagnostics log |

## Practical porting plan (derived)
1. Define our own tokens (colors, radii, spacing, durations) in one `Theme` struct; no values from NSW-Home.
2. Build small ImGui helpers: `ui::Row` kinds (toggle, radio, slider, text, value, gap, note), `ui::ListPage` (sidebar + rows with explicit focus), `ui::Dialog`, `ui::Toast` queue, `ui::Osk`, `ui::HintBar`, `ui::Cursor` (ghost fade), `ui::Smooth`/`Transition`.
3. Keep screens data-driven (`std::function<std::vector<Row>()>`) so the C# page definitions translate 1:1 from our WPF view-models.
4. Share the widget library between the SDL3 start screen and the Vulkan in-game overlay; the only per-target code is the ImGui platform/render backend.
5. Reuse mkw-recomp's existing i18n and fonts; skip anything tied to console firmware.
