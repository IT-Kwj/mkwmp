# MKWMP launcher inventory, for the native (Dear ImGui) port

Read-only study of `launcher/` (WPF, .NET 10) as of branch `native-ui` (HEAD 77bbef6, launcher 1.6.4).
Sources: `launcher/src/Mkwmp.App` (views, view models, themes, controls, input, overlay), `launcher/src/Mkwmp.Core` (logic),
and above all `launcher/docs/DESIGN.md` (the design system's own spec, 750 lines: read it first when porting) and `launcher/docs/OVERLAY.md`.
Paths below are relative to `launcher/src/Mkwmp.App` unless they start with `Core/` (= `launcher/src/Mkwmp.Core`).
All sizes are "stage units" (see 4.2): the UI is laid out on a 1080-unit-high stage, scaled to the window.

---

## 0. How the launcher is built (what the port must reproduce)

- One window = `MainWindow.xaml`, a stack of layers on a 1920 x 1080 "stage" (bottom to top):
  0 base (`TopBar` on home only, `PageHost` = the page stack, 112-high `HintBar`);
  `GameWorkPill` (top-centre chip while the game downloads / sets up);
  1 friends panel (`SlideHost`, right, 700 wide, own hint bar);
  1b drawer (`SlideHost`, right, 1020 wide; used only by Mod detail);
  2 `BottomSheet` (content-height, 30 px top radius);
  3 `ModalHost` (card 1080 wide, dimmed page);
  3b file/folder picker (`PickerSidebar`, right, 1180 wide, above modals);
  4 `OnScreenKeyboard`, `ToastHost` (top right, 640 wide);
  5 `OverlayFx` canvas (the game picture shrinking into the Play tile).
- MVVM: `ShellViewModel` (13 partial files, ~1.9k lines) owns `Navigator` (page stack, routes in `ViewModels/Navigation.cs`),
  layers (`LayerViewModel`: modal, sheet, drawer, friends, picker, keyboard) and toasts. A page is `PageViewModel` with
  `Hints`, `OnButton`, `OnBack`, `OnEnter/OnLeave`, `Recreate()` (language change). View <-> VM mapping is `Views/ViewMap.xaml`.
- The UI only talks to `Core/ILauncher.cs` (811 lines); `Design/DesignLauncher*.cs` is a full fake of it (`--demo`) that drives screenshots
  (`shot.ps1`). A port can reuse the same idea: a fake state provider + `--shot` harness.
- Everything is data-driven by "state re-read on every change" (`OnStateChanged -> RaiseAll`); lists are updated in place so focus survives.

---

## 1. Page / screen inventory

Legend: pad = gamepad. Global pad map (all pages): D-pad/left stick move focus (auto-repeat), A = activate, B = back
(top layer closes, else `Page.OnBack()`, else page pop), Y/RB = friends panel, Start = Settings ("Options"), X/LB/Back = page-specific
(`OnButton`). Keyboard: arrows, Enter/Space, Esc/Backspace, F/E friends, F1 settings, X/Q/F2 page buttons, F11 fullscreen.
There are **no shoulder-tab bars** in the launcher: LB/RB are page-specific (RB = friends, LB = shift on the OSK, LB/RB = places/list in the picker).
The "category list" of Settings is a left rail that is entered with Left/Right (focus selects the category), not with shoulders.

### 1.1 Shell chrome

| Piece | Purpose / sub-sections | Widgets | In / out | Pad | Source |
|---|---|---|---|---|---|
| TopBar (home only, 188 high) | left: player's avatar disc + online friends' avatars (each opens friends panel, presence dot, request count); right: clock (40 SemiBold), network icon (Wi-Fi bars/wired/off), battery % + icon | `Avatar`, `NetworkIcon`, `BatteryIcon` | shown when page `ShowTopBar` (home) | avatars are a focus group | `Controls/TopBar.xaml`, `Controls/Display.cs` (NetworkIcon, BatteryIcon), `Controls/AvatarImages.cs`, `Platform/SystemStatus.cs` |
| HintBar (112 high; "in panel" variant) | left: input picture (gamepad with green "connected" dot, or keyboard); right: hints = disc glyph + label (34 px), shrink together if too wide; tap = press that button | `HintGlyph` (Xbox / PlayStation / Switch / keyboard labels per the game's `button_icons`), `Viewbox` | per page `Hints`; layers bring their own | not focus stops | `Controls/HintBar.xaml`, `Controls/Display.cs`, `ViewModels/Navigation.cs` (`Hint`) |
| GameWorkPill | spinner + title + percent while the game download or setup runs; click opens `GameWorkModal` | `Spinner`, chrome button | `ShellViewModel.GameWork.cs` | not a focus stop | `MainWindow.xaml`, `ViewModels/GameWorkModal.cs` |
| PageHeader (all non-home pages, 126 high) | icon, title (42 Regular), rule, optional right content (`PageDots`) | `PageHeader`, `PageDots` | each page | - | `Themes/Controls.xaml` |
| ToastHost | stack, top right, 640 wide: disc icon + title (28 Bold) + body (24); kinds Info/Success/Warning/Error/Friend* | `Border` card (radius 18) | `Shell.ShowToast`, launcher `Toasted` events | non-interactive | `Controls/ToastHost.xaml`, `Core/ILauncher.cs:738` (`ToastKind`) |
| Windows tray / notifications | tray icon, hide-to-tray, native toast when window hidden | Win32 | `Desktop/*` | - | `Desktop/TrayIcon.cs`, `Desktop/DesktopIntegration.cs` |

### 1.2 Top-level pages (routes in `Navigation.cs` `Routes`)

| Page | Purpose and sub-sections | Widgets | Navigation | Pad | Source |
|---|---|---|---|---|---|
| **Home** (`home`) | carousel of 4 372x372 tiles (Play / Get Mods (GameBanana) / Checklist "Ready to Play" / Update), title of focused tile above, status line (spinner or tone dot + text, server/Nextendo account text, Nextendo sign-in banner or invitation card), dock pill of round 104 buttons: Play, [Game menu in overlay], Friends (lock/Nextendo variants, request dot), Fullscreen, Mods, Settings, [Quit game], Power | `Tile`, `DockButton`, `Spinner`, `ConsoleButton`, `Card`, `SmoothScrollViewer` (Carousel) | start page; Settings, Mods, Checklist, WhatsNew, Friends layer, Power modal | A on tile; B in overlay = back to game | `Views/HomePage.xaml(.cs)` (187 + 179), `ViewModels/HomeViewModel.cs` (577) |
| **Settings** (`settings`, `settings/online`) | left rail (520 wide) + right pane. Categories: Profile, Nextendo, Online, Game, Voice & Camera, Notifications, (separator) Appearance, Updates, Support, About; plus one category per page of the game's own settings (Screen, Graphics, Sound, Controls, General, Advanced) added under "Game". Panes described in section 1.3 | `CategoryList`, `SettingsRow`, `ConsoleSlider`, `SectionHeader`, `ToggleSwitch`, `ConsoleButton`, text fields, `Card` notes | Home dock / Start; sub-pages pushed from rows | focus selects category; Right enters pane; X in profile/voice pages (PIN eye, camera test) | `Views/Settings/SettingsPage.xaml` (415), `ViewModels/SettingsViewModel*.cs` (~1.7k) |
| **Setup / welcome flow** (`setup`) | first run, steps Welcome, Online (Nextendo sign-in), Name, Game (download runtime / own copy / setup / MKWMP files), Done; MKWMP-server steps (Server picker, Register, Consent, PIN) reused by Settings > Online and Privacy Policy | `SetupPage` (483), `PageDots`, `ServerList`, `PinField`, `PrivacyPolicyPanel`, `MarkdownView`, art images `Assets/Art/step-*.png`, `welcome-hero.jpg` | resumes at first open step; ends at Home | Next/Back/Skip; X reveals PIN | `Views/Setup/SetupPage.xaml`, `ViewModels/SetupViewModel*.cs` (667+382) |
| **Checklist "Ready to Play"** (`checklist`) | rows: Runtime, Game copy, Game version, Game setup, MKWMP files, Launcher update, Online (+ "Other" blocker); each with state ok/needed/warning/working/na, status line and fix button; summary header | custom rows, progress | Home tile, PLAY when blocked, Settings > Game | A runs the row's fix | `Views/ChecklistPage.xaml`, `ViewModels/ChecklistViewModel.cs`, `Core/PlayChecklist.cs` |
| **What's New** | changelog (`CHANGELOG.md` built in), update banner | markdown-ish text | Settings > Updates/About, Home update tile | scroll | `Views/WhatsNewPage.xaml`, `ViewModels/WhatsNewViewModel.cs` |
| **Mods** (`mods`) | "Get" buttons (GameBanana, Install from a link, Install from a file), "Installed" section with filter chips (All/On/Off/Code/Update...), mod rows (name, detail, size, chips Code / Update / Options), Y = turn all off/on, X = toggle focused, restart note | `ConsoleButton` chips, rows | Home dock/tile; ModDetail drawer; Browse; Link | X toggle, Y all, A opens drawer | `Views/Mods/ModsPage.xaml` (199), `ViewModels/ModsViewModel.cs` (711) |
| Mods > GameBanana list (`mods/browse`) | search/browse GameBanana (paged), sort | card grid | from Mods or Home store tile | A opens a mod page | `Views/Mods/ModBrowserPage.xaml`, `ViewModels/ModBrowserViewModel.cs` (333), `Core/Mods/GameBanana.cs` (508) |
| Mods > mod page (store) | one GameBanana mod: description, files, install | `ModStorePage` | from list | A install | `Views/Mods/ModStorePage.xaml`, `ModPageViewModel` |
| Mods > Install from link (`mods/link`) | paste a URL (on-screen keyboard) | text box | from Mods | - | `Views/Mods/ModLinkPage.xaml`, `ModLinkViewModel` |
| **Gallery** (`gallery`, dev) | every control and icon on one page | all | `--page gallery` | - | `Views/Dev/GalleryPage.xaml` (96) |

### 1.3 Settings panes and sub-pages

| Pane / page | Contents | Widgets | Source |
|---|---|---|---|
| Profile | local gamertag (<= 16, A-Z a-z 0-9 _ -), note; with MKWMP profile: PIN row (masked, eye), change/keep name, delete profile (destructive, confirm) | text field, `PinField`/`PinEntry`/`PinReveal`, rows | `SettingsPage.xaml`, `Parts/ProfileForm.cs`, `Views/Settings/Pin*.xaml` |
| Nextendo | account state, sign in / create account (opens browser, waits with spinner, Cancel), friend code, facts | `NextendoPane`, `NextendoFacts` | `Views/Settings/NextendoPane.xaml`, `SettingsViewModel.Nextendo.cs`, `Core/Net/Nextendo*.cs` |
| Online | Nextendo on top; "Use MKWMP servers instead" switch; with it: server list (latency bars, ms, region, version, players, queue; refresh; hide-with-Y), typed address, server card (status, Disconnect=Danger button), Privacy Policy row (state mark), Report Abuse row, Connect to another server, register/profile/PIN, announcer (name for the in-game announcer), Hidden Servers row | `OnlinePane`, `ServerList`, `LatencyBars`, `ServerPicker` | `Views/Settings/OnlinePane.xaml` (293), `ServerList.xaml`, `Parts/ServerPicker.cs` (304), `SettingsViewModel.Online.cs`, `SettingsViewModel.Announcer.cs` |
| Game | game copy / folder rows, "Set up game", "Repair/Install MKWMP files", "Check", own-launcher row, rebuild, overlay shortcut (Guide / Select+Start / Select-hold), seat mode (start / online), launch command, game port, Steam, then the game's own settings link | rows, text fields, `ChoiceList` | `Views/Settings/GamePanel.xaml`, `Parts/GameForm.cs`, `Parts/GameCopy.cs`, `SettingsViewModel.GameSettings.cs`, `SettingsViewModel.Shortcut.cs` |
| Game settings pages ("gs") | Screen, Graphics, Sound, Controls, General, Advanced (see section 3) | `SettingsRow` Toggle/Chevron, `ConsoleSlider`, text field | `SettingsPage.xaml` lines ~260-310, `SettingsViewModel.GameSettings.cs` (340) |
| Voice & Camera | "Use voice in private rooms" -> mic device, mic volume, test mic (toggle), hear myself, output device, output volume, test output; "Use camera in private rooms" -> show my camera, camera device, test camera (page); muted players (unmute, report) | `VoicePane`, `Dependents` (hide-when-off) | `Views/Settings/VoicePane.xaml`, `SettingsViewModel.Voice.cs` (472), `Parts/DeviceTests.cs` |
| Notifications | friend online / playing / requests toggles, test toast; Background: close to tray, start with system | toggle rows | `SettingsPage.xaml` 320-345 |
| Appearance | Theme (light/dark), Contrast (low/normal/high/higher), Fullscreen toggle, Language (15) | rows -> `ChoiceList` | `SettingsPage.xaml` 349-360 |
| Updates | version, install update, check now, channel (stable/beta), return to stable, What's New, notes | rows, spinner | `SettingsPage.xaml` 362-390, `UpdateModal.cs` |
| Support | report a bug (bundle), save logs, open issues, debug mode, guide, repo (stars) | rows | `SettingsPage.xaml` 392-408, `Core/Diagnostics/*`, `Core/SupportBundle.cs` |
| About | what, GPL, "not affiliated", mkw-recomp credit rows (repo, creator, license, fork), links | rows | `SettingsPage.xaml` 410-435 |
| Sub-pages pushed from Settings | `ChoiceList` (generic pick-one page with caption per option), `CameraTestPage`, `ReportPage` (Report Abuse), `BlockedPlayersPage`, `HiddenServersPage`, `PinReveal`, `PreviousRacesPage`, `RacePage`, `RacePlayerPage`, `LobbyPage`, `LobbyPlayerPage`, Privacy Policy (SetupPage in privacy mode) | | `Views/Settings/*.xaml` |

### 1.4 Layers (panels, drawers, sheets, modals)

| Layer | Purpose | Details | Source |
|---|---|---|---|
| Friends panel (700, right, Y/RB/F) | header + summary; "my code" + Copy (Nextendo); add-friend field + Add; sections Requests (Accept/Decline), Friends (name, presence state, friend code), Sent (Cancel); buttons "Current Lobby" and "Previous Races"; locked / empty states (`OnlineLocked`, art `empty-friends.png`) | `FriendsPanelViewModel` (568), `FriendsPanel.xaml` (228), `Core/FriendsPanelModel.cs`; B closes, A opens friend row menu | |
| Drawer (1020, right) | Mod detail: toggle, version/author, options (same rows as game settings via `OptionRows`), update, uninstall (Y) | `ModDetailViewModel`, `Views/Mods/ModDetailPage.xaml`, `OptionRows.xaml` | |
| File / folder picker (1180, right) | places rail, crumbs, path box, entries list (virtualized `EntryList`), "Use This Folder"; X use, Y hidden files, LB/RB rail/list, B up/close | `Views/PickerSidebar.xaml`, `PickerViewModel` (750), `Core/Files/*` | |
| On-screen keyboard | opens for every text box (A on focused box with pad / touch); charset Any/Gamertag/Digits, max length counter, title; X backspace, Y space, LB shift (2x caps), Start OK, B cancel | `Controls/OnScreenKeyboard.xaml`, `KeyboardViewModel` (307), `Input/TextEntry.cs` | |
| Bottom sheet | generic `LayerViewModel` sheet (30 px top radius) | `Controls/Containers.cs` | |
| Modals (card 1080 wide) | Confirm / Message / Progress (cannot dismiss) / Choice; Power (hide to tray, minimize, exit full screen, quit; asks if a seat is held); Quit game; Update (`UpdateModal`: available, downloading, restarting, notes); Runtime download (`RuntimeModal`: bytes, speed, ETA, Cancel); `GameWorkModal`; `NextendoSignInModal`; `PinModal`; crash report modal (`ShellViewModel.Crash.cs`); debug-mode notice; language picker | `Controls/ShellParts.cs` (ModalHost), `ViewModels/Modals.cs`, `UpdateModal.cs`, `GameWorkModal.cs` | |
| Overlay mode (launcher over the running game) | the game's last frame shrinks into the Play tile (see 4.5); Play tile becomes "Back to the Game" (661 wide, badge "In game"), dock "mkw-recomp menu", "Quit game"; PLAY/STOP and fullscreen hidden | `MainWindow.Overlay.cs`, `Overlay/*` (OverlayController, GameWindow, GuideWatcher, InGameToasts, OverlayArt), `Core/Overlay/*` (2.2k) | |

Illustration assets (`Assets/Art`): `logo.png`, `welcome-hero.jpg`, `step-{consent,done,game,name,online,pin,server}.png`,
`empty-{crash,friends,mods,offline,servers}.png`. App icon `mkwmp.ico`, `mkwmp-256.png`.

---

## 2. Classification: CORE / ONLINE / LAUNCHER-ONLY

CORE = belongs in the recomp app (native UI in the fork). ONLINE = moves into the MKWMP mod (Online tab, home cards/sidebar entries, mod options page).
LAUNCHER-ONLY = exists only because the launcher is a separate program from the game; not ported (or replaced by something trivial).
"CORE*" = the look and flow are ported but the content shrinks (noted).

| # | Feature / page | Class | Notes for the port |
|---|---|---|---|
| 1 | Home screen: tile carousel, title, dock pill, status line | CORE | Home becomes the recomp main menu. Tiles: Play (resume/start race), Mods, Checklist, Update/What's New. Online cards are injected by the mod |
| 2 | Home Play tile / PLAY command (start game, session states Starting/Joining/Queued/Seated) | CORE* | In-process the game is already running; Play = leave menu. Seat/queue states are ONLINE (row 40) |
| 3 | Home dock: Settings, Mods, Fullscreen, Power | CORE | Power -> Quit game / Close menu |
| 4 | Home dock: Friends button (lock / Nextendo variants, request dot) | ONLINE | Mod-contributed dock entry |
| 5 | Home status line (tone dot, text) | CORE | Mod can add its own segment (server/Nextendo) |
| 6 | Home status: server text, Nextendo account, sign-in banner, invitation card | ONLINE | |
| 7 | Home tile "Get Mods (GameBanana)" | CORE | |
| 8 | Home tile "Checklist" | CORE | |
| 9 | Home tile "Update" | CORE | runtime/mod updates; the launcher self-update part is row 62 |
| 10 | TopBar: clock, network, battery | CORE | |
| 11 | TopBar: own avatar + friends' avatars with presence | ONLINE | |
| 12 | HintBar + HintGlyph (Xbox/PS/Switch/keyboard glyphs) | CORE | the game already has `button_icons`; reuse |
| 13 | PageHeader, SectionHeader, PageDots | CORE | |
| 14 | Settings page frame [rail \| content] | CORE | also reused by the mod options page |
| 15 | Settings > Game settings: Screen | CORE | table, section 3 |
| 16 | Settings > Game settings: Graphics | CORE | |
| 17 | Settings > Game settings: Sound | CORE | |
| 18 | Settings > Game settings: Controls (incl. pad layout, button icons, wheel) | CORE | keybinds not in the table (3.4) |
| 19 | Settings > Game settings: General | CORE | |
| 20 | Settings > Game settings: Advanced | CORE | |
| 21 | Settings > Appearance: theme, contrast, language | CORE | |
| 22 | Settings > Appearance: Fullscreen (launcher window) | LAUNCHER-ONLY | the game's own `fullscreen` setting (row 15) replaces it |
| 23 | Settings > Support: report a bug (bundle), save logs, debug mode, guide, issues, repo | CORE | |
| 24 | Settings > About (GPL, credits, links) | CORE | |
| 25 | Settings > Updates: runtime/mod version rows, check now | CORE* | |
| 26 | Settings > Updates: launcher channel (stable/beta), return to stable, self-update modal | LAUNCHER-ONLY | `Core/Updates/*`, `Mkwmp.Update`, `Mkwmp.Updater` (2.0k lines C#), `UpdateModal` |
| 27 | Settings > Profile: local gamertag | ONLINE | name shown to others; offline play does not need it |
| 28 | Settings > Profile: PIN, change name, delete profile | ONLINE | |
| 29 | Settings > Nextendo (sign in, create account, friend code) | ONLINE | |
| 30 | Settings > Online: Nextendo vs MKWMP servers, server list, address, Disconnect | ONLINE | |
| 31 | Settings > Online: Privacy Policy / consent page | ONLINE | |
| 32 | Settings > Online: Report Abuse, Blocked players | ONLINE | |
| 33 | Settings > Online: Hidden Servers, announcer | ONLINE | |
| 34 | Settings > Voice & Camera (devices, volumes, tests, camera test page, muted players) | ONLINE | voice/camera switches are mod settings already (`ModSettings.cs`) |
| 35 | Settings > Notifications: friend toggles + test toast | ONLINE | |
| 36 | Settings > Notifications: close to tray, start with system | LAUNCHER-ONLY | `Desktop/*`, `Core/Autostart.cs` |
| 37 | Settings > Game: game copy / folder rows, setup, repair, check rows | CORE | recomp already has game setup (NUP dump); port the flow |
| 38 | Settings > Game: overlay shortcut (Guide / Select+Start...) | LAUNCHER-ONLY | exists to summon the launcher over the game (`OverlayShortcut.cs`) |
| 39 | Settings > Game: launch command, game port, Steam row, seat mode start/online | LAUNCHER-ONLY | `Launcher.Game.cs`, `Launcher.Session.cs` |
| 40 | Seat / queue / session (Starting, Joining, Queued #n, Seated) | ONLINE | `Core/Net/Seat*.cs`, `Launcher.Session.cs`, mod owns it |
| 41 | Server picker (latency bars, nearest 5, refresh, hide) | ONLINE | `ServerPicker.cs`, beholder list |
| 42 | Friends panel (add, accept, decline, cancel, code, copy) | ONLINE | becomes an Online-tab sidebar / drawer |
| 43 | Current Lobby page + player page | ONLINE | |
| 44 | Previous Races (last 5, 48 h) + race + race player pages | ONLINE | `Core/RaceHistory.cs` |
| 45 | Report Abuse page | ONLINE | |
| 46 | Blocked players page | ONLINE | |
| 47 | Camera Test page | ONLINE | |
| 48 | Friend toasts (online, playing, request) | ONLINE | the in-game toasts exist already in the mod (`LAUNCHER_API.md`) |
| 49 | Generic toasts (info/success/warning/error) | CORE | |
| 50 | OnlineLocked card ("Configure online first") | ONLINE | the mod simply hides its tab until configured |
| 51 | Welcome flow: Welcome step | CORE | |
| 52 | Welcome flow: Game step (download runtime, own copy, setup) | CORE* | runtime download part is LAUNCHER-ONLY (row 56) |
| 53 | Welcome flow: Name, Online (Nextendo), Server, Register, Consent, PIN | ONLINE | first-run online wizard lives in the mod |
| 54 | Welcome flow: Done | CORE | |
| 55 | Checklist page and rows: Game copy, Game version, Game setup | CORE | |
| 56 | Checklist rows: Runtime (download/pinned version), MKWMP files, Launcher update | LAUNCHER-ONLY | |
| 57 | Checklist row: Online (account / offline) | ONLINE | |
| 58 | What's New page | CORE | |
| 59 | Mods page, installed list, filter chips, enable/disable, restart note | CORE | |
| 60 | Mod detail drawer + mod options rows | CORE | the same row table the mod options page uses |
| 61 | GameBanana browser, mod page, install from link / file | CORE | |
| 62 | File / folder picker | CORE | native file dialogs are poor on Deck / Wine; keep own picker |
| 63 | On-screen keyboard | CORE | |
| 64 | Modals: confirm, message, progress, choice, quit game | CORE | |
| 65 | Modals: Power (hide to tray, minimize), tray menu | LAUNCHER-ONLY | |
| 66 | Modals: Update modal (self-update), Runtime download modal, GameWorkModal + pill | LAUNCHER-ONLY | game-copy setup progress (the `GameWorkModal` use for setup) stays CORE as a progress modal |
| 67 | Crash report modal and crash incident store | CORE | `Launcher.Crash.cs`, `Core/Diagnostics/*` (the game now crashes itself) |
| 68 | Overlay mode (window over the game, Guide watcher, game frame capture, pause, Quit Game) | LAUNCHER-ONLY | native menu is in-process; only the *animation look* is kept (4.5) |
| 69 | Mini-features of the shell: tray, Windows notifications, Wine detection, WineAutomation, WineRendering | LAUNCHER-ONLY | `Desktop/*`, `Platform/*` |
| 70 | Launcher installing / removing the winmm proxy and the mod (`GameForm` install/uninstall mod, `WinMm.cs`), recomp version pinning, `RuntimeInstaller`, `RuntimeManifest`, `Probe.cs`, `LocalApi` bridge | LAUNCHER-ONLY | the mod becomes a plugin of the fork; the local API disappears (in-process calls) |
| 71 | Language picker + 15 catalogs | CORE | |
| 72 | Design/DesignLauncher*.cs demo fake + `shot.ps1` harness | CORE (dev tooling) | port as a `--demo` fixture |

Tally (counted by script over the table above):
**CORE 37, ONLINE 24, LAUNCHER-ONLY 11** (72 rows; "CORE*" counted as CORE; rows 52 and 66 are mixed and counted by their main class).

---

## 3. Settings coverage: is it a reusable data table?

### 3.1 The table
`Core/Targets/MkwRecomp/RecompSettings.cs` (916 lines) `RecompSettings.Build(version, deck, console, ...)` returns a
`GameSettingsSchema` (`Core/Targets/GameSettings.cs`, 202 lines): **pure data**, no UI. It describes the mkw-recomp `mkw.ini` keys.

- Pages (`GameSettingsCategory(Id, Title, Icon, Settings, Note, Advanced)`): `screen` (Fullscreen icon), `graphics` (Star), `sound` (Volume),
  `controls` (Gamepad), `general` (Globe), `advanced` (Settings, `Advanced=true`, quieter). Plus a page `Note` (e.g. "Changes apply next time").
- Row types (`GameSettingKind`): **Toggle** (38 factory calls), **Choice** (46; options with value + label, optionally `Sets` = a preset that also sets other keys, e.g. "Quality"), **Range** (17; min/max/step/unit, decimals derived from step), **Text** (2; max length + regex).
  Counts are `GameSetting.Toggle|Choice|Range|Text(` call sites in the file; some are helpers that make several rows or version-dependent ones, so the live row count per version is lower (about 70 to 90).
- Per row: `Id` (= mkw.ini key), `Label`, `Description`, `Default`, `RequiresRestart`, `Group` (heading inside a page), `VisibleWhen` (key + values; the UI **hides** dependents, never greys them), `Locked` (reason, e.g. env var `MKW_FPS`), `Options`, `Min/Max/Step/Unit`, `MaxLength/Pattern`.
- Logic that comes along and is already tested (`Tests/GameSettingsTests.cs` 941 lines): `Effective(values)`, `IsVisible`, `Changes(id, value)` (validation + preset expansion + reset to default), version gating (0.1.15, 0.1.16, 0.1.18-0.1.20 add or drop rows), Steam Deck defaults (`fullscreen=1`, `window_size=1280x800`, `vk_present=fifo`, `resolution=720`), "online hacks" (`TURBO, TURBO_SPEED, FREEZE_KEYS, SEED, INPUT_SCRIPT`) stripped from `mkw.ini` before an online start, ini section placement (`Sections` map, `RecompIni.cs`).
- Localization: `gs.*` keys (344 in `en.json`); ids and English live in the table, translations come from mkw-recomp's own `i18n/ui/*.po` where present (`RecompSettings.Texts()` exports the key list).
- Rows the table does NOT cover: key / button **bindings** (`bind_*`; the launcher has no keybind row type, it sends you to the game's own Controls menu), the graphics-card list (Vulkan device picker), HDR system key, wheel axis numbers, the Hacks tab, `MKW_HACK_PAD`.

### 3.2 UI mapping (`SettingsViewModel.GameSettings.cs`, `Views/Mods/OptionRows.xaml`, `SettingsPage.xaml` 260-310)
`GameSettingRow` (view model) -> `SettingsRow Kind="Toggle"` / `SettingsRow Kind="Chevron"` (Choice: opens `ChoiceList` page with option captions) / `ConsoleSlider` (Range, `DisplayText` shows unit) / `TextBox` in a `Field` border (Text). A dot (10 px accent) marks a value that differs from default; "Reset all" row at the bottom. Mod options use the **same row view** (`OptionRows.xaml`) fed by the mod's `options.json`.

### 3.3 Reusing it for the native port
Yes: the schema is already UI-agnostic data and maps 1:1 onto 4 ImGui row widgets (checkbox/toggle, combo-or-page, slider with unit, input text). Two cautions:
1. Inside the fork the real source of truth is mkw-recomp's `cfg.c` + its own settings menu (the table exists to mirror it, with a comment "cfg.c `sections`"). Do not port the C# table as a second definition; either generate the C++ row table from the same data (export `RecompSettings.Texts()` plus a JSON dump of `Build(...)`) once, or bind rows to the cfg registry directly and keep the C# table only as a test oracle.
2. A **keybind** row type and a **button/action** row type (reset, rebuild, open picker) are needed natively; the launcher puts actions outside the table as plain `SettingsRow` commands.
The mod's own options need the same four types plus action rows; see `launcher/docs/MODS.md` 1.3 and 2.4 (`options.json`) and `Core/Targets/MkwRecomp/ModSettings.cs` (flat `key=value` file `profile/mod-settings/mkwmp.ini`).

### 3.4 Summary of row types in the whole UI
| Row type | Control | Where |
|---|---|---|
| Toggle | `SettingsRow Kind=Toggle` (A flips; caption says what "off" means) | everywhere |
| Value (read only) | `SettingsRow Kind=Value` | version, theme |
| Chevron / choice | `SettingsRow Kind=Chevron` -> `ChoiceList` page or modal `Choice.AskAsync` | language, contrast, devices, seat, channel, game choices |
| Plain action | `SettingsRow` with icon + command | test sound, check updates, save logs |
| Destructive | `SettingsRow IsDestructive` / `ConsoleButton Danger` (+ confirm) | delete profile, disconnect, uninstall |
| Slider | `ConsoleSlider` (Left/Right change while focused, step `SmallChange`, default 5, unit %) | volumes, range game settings |
| Text | `TextBox` (on-screen keyboard, `Placeholder`, `Charset`, `MaxLength`) | name, address, command, announcer |
| PIN | `PinField` (dots as shapes + eye) | profile |
| Dependents | `c:Dependents Of=switch` (hidden while off, never greyed) | voice, camera, game rows |
| Keybind | none (not in the launcher) | to build natively |

---

## 4. Design system tokens

### 4.1 Look and rules (from `launcher/docs/DESIGN.md` section 1)
Console-system-menu feel: light grey background, white rounded cards, near-black text, one blue accent, thin grey rules, lots of room, readable at 3 m. Ours only (no console maker glyphs; hint buttons are plain discs with a letter; icons drawn for the launcher). No `Effect` (no blur, drop shadow), no transparency window; only transforms and opacity animate, 120-240 ms; the only endless animations are the focus ring and the spinner. **No shadows anywhere** (the focus "halo" is two wide faint strokes).

### 4.2 Stage and scaling
Stage is always **1080 units high**; width = window aspect x 1080 (16:9 -> 1920, 16:10 -> 1728, never below 1600: narrower windows scale by width). Scale = window height / 1080 via `Stage` LayoutTransform (`MainWindow.xaml.cs`, `StageHeight=1080`, `MinStageWidth=1600`). Window default 1280x720, min 800x500. Check pages at 1920x1080, 1280x800, 2560x1440. In ImGui: set a global scale (`io.FontGlobalScale` / a style scale) = height/1080 and lay out in these units.

### 4.3 Colours (`Themes/Colors.Light.xaml`, `Colors.Dark.xaml`; the same 25 keys; #AARRGGBB)

| Key | Light | Dark | Use |
|---|---|---|---|
| Background | #FFEBEBEB | #FF2A2A2D | page, sheets, panels |
| Surface | #FFFFFFFF | #FF434349 | white cards, text boxes |
| SurfaceAlt | #FFF6F6F6 | #FF3A3A3F | quiet cards, dock pill |
| Modal | #FFF0F0F0 | #FF3E3E44 | modal card |
| Text | #FF2B2B2B | #FFF3F3F3 | |
| TextMuted | #FF6C6C6C | #FFB1B1B6 | captions |
| TextFaint | #FFAEAEAE | #FF737378 | disabled |
| Accent | #FF1E64E6 | #FF5CB8FF | values, selection, primary fill |
| AccentSoft | #1F1E64E6 | #2E5CB8FF | tinted pill |
| OnAccent | #FFFFFFFF | #FF0F1A26 | text on accent |
| Rule | #FFC6C6C6 | #FF5E5E64 | 1.5 px rules |
| Bar | #FF2B2B2B | #FFF3F3F3 | the 5x34 bar of a section header |
| Good / Warn / Bad | #FF16A34A / #FFD98200 / #FFE0352B | #FF3DD27A / #FFFFB933 / #FFFF6B61 | status |
| Dim | #73000000 | #99000000 | scrim behind layers |
| Focus.Fill | #FFFFFFFF | #FF4E4E55 | focus card under the ring |
| Track | #FFCFCFCF | #FF646469 | switch / slider / progress track |
| Knob | #FFFFFFFF | #FFFFFFFF | |
| Hover / Pressed | #0D000000 / #1A000000 | #12FFFFFF / #24FFFFFF | pointer feedback |
| Glyph / OnGlyph | #FF2B2B2B / #FFEBEBEB | #FFF3F3F3 / #FF2A2A2D | hint discs / letters |
| Toast | #FFFFFFFF | #FF4E4E55 | toast card |
| Outline | #FF8A8A8A | #FF8E8E94 | control outlines (2.5 px) |

Fixed colours: dock tints Friends `#FFF08A1A`, Fullscreen `#FF0E9DB8`, Mods `#FF2F9E5B`, Game menu `#FF5B5BD6`, Quit game `#FFE5484D`; Play dock button fill = Accent, tint = OnAccent.
Tile art: gradients generated from a seed (`GeneratedArt`, `#0`..`#7` select a gradient; names hash to colour for avatars); `Controls/Display.cs`/`Converters.cs` `ArtConverter`.

**Contrast steps** (`Themes/Palette.cs`, Settings > Appearance > Contrast): low 0.6, **normal 1.0**, high 1.5, higher 2.0. Each raised surface (Surface, SurfaceAlt, Modal, Focus.Fill, Toast) and line (Rule, Track, Outline) has its difference from Background multiplied by the factor; if the result leaves 0..255 (light theme's white cards) the Background moves instead; Hover/Pressed alpha is multiplied; OnGlyph = Background; Text and TextMuted are pushed toward black/white until WCAG 4.5:1 on every surface; Accent never moves (>= 3:1). Pure function, trivially portable (WCAG luminance + contrast ratio in the same file).

**Focus ring colours** (`Controls/FocusRing.cs`): Blue `#2F74FF`, Cyan `#58D3FF`, Violet `#9A6BFF`, Pink `#FF8BC2`; linear gradient (0,0)-(1,1) stops Blue 0, Cyan 0.22, Blue 0.42, Violet 0.62, Pink 0.82, Blue 1; rotated about the centre 0 to 360 degrees in **5 s, forever, at 30 fps**; fade-in opacity 0.2 to 1 in 140 ms; ring thickness 5 (6 on Tile); halo = two wider faint strokes of the same gradient at opacity 0.13 and 0.22; the focused control also gets a `Focus.Fill` card behind it. Ring corner radii: 12 controls, 14/16 cards, 28 tiles, 30 switch, 60 and 200 for round buttons.

### 4.4 Typography (`Themes/Typography.xaml`, `Themes/Fonts.cs`, `Assets/Fonts`)
Font: **Nunito** (OFL) Regular, SemiBold, Bold, ExtraBold TTF. CJK fallback chain: Noto Sans JP, KR, SC, TC (Regular + Bold subsets made by `tools/make-cjk-fonts.py`, containing the everyday characters plus all catalog characters); the order follows the locale (ja: JP,SC,TC,KR; ko: KR,JP,SC,TC; zh-Hant: TC,SC,JP,KR; default SC,TC,JP,KR). Thai, Arabic, emoji fall to system fonts. Arabic/RTL is not supported. ImGui: merge the fonts with `MergeMode`, pick the glyph ranges / order per locale, build atlas at scale.

| Style | Size | Weight | Notes |
|---|---|---|---|
| Display | 56 | ExtraBold | welcome word |
| Title | 42 | SemiBold (PageHeader uses Regular) | |
| Heading | 34 | SemiBold | card and modal titles, Text.Accent = accent coloured |
| Body | 30 | Regular, wraps, LineHeight 42 | default control text |
| Caption | 25 | Regular, muted, wraps, LineHeight 36 | |
| Small | 21 | muted | smallest allowed |
Other literal sizes in use: hints 34, row labels 32, section header 28 (+5x34 bar, 16 gap, rule 1.5), clock/battery 40, toast title 28 Bold / body 24 (LineHeight 32), status 27 SemiBold, tile title 38 ExtraBold, dock label under focused button, home focused-tile title 36 Regular accent, game-work pill 24, in-row value Text.Value = Body in accent.

### 4.5 Metrics, radii, spacing
- Row height `Metric.RowHeight` **104**, header **126**, hint bar **112**, top bar 188, page margin **72** left/right, row inner padding 32, focus card is 10 wider than its row each side (so lists need >= 12 padding).
- Radii: `Radius.Card` 14, `Radius.Tile` 20, `Radius.Control` 12; button 12; switch track 21 (pill), checkbox 7 (2.5 border); slider track 5-6; progress 6; toast 18; avatar/dock round (circle); pills 18-22; bottom sheet 30 top corners; focus ring tile 28; status pill 24 (`Pill` style, height 48), card padding 32,26.
- Sizes: Tile 372x372 margin 14,0 (overlay variant 661 wide); DockButton 104 (round); Avatar 88; ConsoleButton height 88, MinWidth 280, padding 44,0 (compact variants 54-78 high); Spinner 44; switch track radius 21 (knob slides 34 units in 120 ms); outline 2.5 px; rule 1.5 px; SettingsRow label 32; Settings rail 520 wide, content `*`; modal card 1080 wide; friends panel 700; drawer 1020; picker 1180; toast column 640 (margin 0,40,48,0, 14 gap); OSK content height.
- Settings rows: 104 min height, caption under the rule; section header margin-top 44; "Note" caption style 25.

### 4.6 Animations (all of them)
| What | Duration | Easing | Source |
|---|---|---|---|
| Focus ring spin | 5 s loop, 30 fps cap | linear | `FocusRing.cs:80` |
| Focus ring appear | 140 ms opacity 0.2 -> 1 | linear | `FocusRing.cs:83` |
| Page transition (`PageHost`) | translate X 220 ms + opacity 0 -> 1 in 180 ms | CubicEase EaseOut; `from` = +/- offset by `NavKind` (forward from right, back from left) | `Controls/PageHost.cs:93-95` |
| Modal | backdrop opacity 140 ms; card opacity 160 ms; card scale 0.96 -> 1 in 200 ms | CubicEase EaseOut | `Controls/ShellParts.cs:91-95` |
| Side panels / sheets (`SlideHost`, `BottomSheet`) | 240 ms in, 180 ms out | CubicEase EaseOut in / EaseIn out | `Controls/Containers.cs:178` |
| Toast | slide X 120 -> 0 in 240 ms (CubicEase Out) + opacity 200 ms; leave fade 220 ms | | `ToastHost.xaml` |
| Tile hover/focus pop | scale 1 -> 1.045 in 130 ms (and back) | linear | `Controls.xaml:661` |
| Switch knob | 120 ms | linear | `Controls.xaml:236` |
| Spinner | 0.9 s loop | linear | `Controls.xaml:911` |
| Home title above focused tile | opacity 140 ms in / 90 ms out | | `HomePage.xaml.cs:198` |
| Scrolling (`Input/ScrollMotion.cs`) | critically damped spring `GlideTime 0.045 s`; flick coast `CoastTime 0.4 s`; stick drive `DriveTime 0.07`, ramp 1.2 s; stick speed 1600 units/s x boost 2.2 (up to 3520); wheel 80 units/notch; `SpeedFactor 5/3`, `LineSize 16`; settles to whole units | per-frame, velocity never jumps | `Input/ScrollMotion.cs` |
| Focus move repeat | first 340 ms, then 95 ms easing to 48 ms over 1.5 s | | `ScrollMotion.cs:251-261` |
| **Overlay open** (game picture -> Play tile) | **480 ms** total, driven by one parameter `at` 0..1 | see below | `MainWindow.Overlay.cs` |
| **Overlay return** (home -> game picture) | **350 ms** | InOutCubic | |

Overlay open recipe (one scalar `at`, 0..1; rect clip + two transforms + opacities, no layout; `Travel = 0.8`, `TileRadius = 20`):
- `move = OutCubic(at / 0.8)`; picture rect = lerp(full stage rect, target * settle, move), `settle = 0.98 + 0.02 * OutCubic((at-0.8)/0.2)` (arrives 2 % small, then settles); corner radius = `20 * move` (scaled by target height / 372).
- Target = home's Play tile bounds (`HomePage.PlayCardBounds`); if home is not underneath, a centred card 0.34 of the stage.
- Play tile fades in under the picture: `play = Smooth((at-0.66)/0.14)`; picture fades out `1 - Smooth((at-0.82)/0.18)`.
- Staggered home parts: top bar `OutCubic((at-0.08)/0.46)`; hints `OutCubic((at-0.32)/0.48)`; status `OutCubic((at-0.30)/0.46)`; dock `OutCubic((at-0.20)/0.50)`; tile n `OutCubic((at-0.14-0.06*n)/0.44)`; focused title and ring follow the tile.
- Return: `move = InOutCubic(at)`; rect lerps target -> full; radius `corner*(1-move)`; picture `Smooth(at/0.12)`; play tile `1 - Smooth((at-0.10)/0.06)`; every other part `1 - InCubic(at/0.6)`. Buttons are ignored while it runs; a watchdog fires at duration + 700 ms.
In ImGui implement `OutCubic(t)=1-(1-t)^3`, `InCubic`, `InOutCubic`, `Smooth(t)=t*t*(3-2t)` (clamped), draw the game's last frame texture with `AddImageRounded` into the interpolated rect.

### 4.7 Icons and images
- **Vector, not a font, not bitmaps**: `Themes/Icons.xaml` 76 lines, one SVG-path-like `Geometry` per icon on a 24x24 grid, round-capped 2 px strokes (stroke 1.8-2.4 used per site), drawn by `c:Icon` in the current text colour. Names: Home Play User Friends FriendsLocked UserPlus Mic MicOff Camera CameraOff Volume Headset Settings Power Download Refresh Fullscreen Window Globe Signal SignalOff ChevronRight ChevronLeft ChevronDown Check Close Plus Minus Menu Info Warning Bell Flag Folder Moon Sun Trash Exit Star Lock Search Shield Clock Block Keyboard Kart Trophy Backspace Shift Stop Tray, plus Package, File, EyeOff (used in views); solid: `IconFill.Gamepad Play Star User`. Port: convert path strings to ImGui `AddPolyline` / SVG path rasterised at load (nanosvg) or pre-rendered to an atlas; the data is path-only so a small SVG-path parser (M L H V Z, arcs/curves as present) is enough.
- PNG art in `Assets/Art` (list in 1.4); avatars: generated discs with initials, or downloaded pictures at 128/256 px (`Controls/AvatarImages.cs`); cover art for the Play tile from the game (`Core/Targets/MkwRecomp/RecompCover.cs`).
- Sounds: **none** (no `SoundPlayer`, wav or media use anywhere in `Mkwmp.App`; the only audio is the mic/speaker *test* in Voice & Camera).

---

## 5. Input and accessibility

### 5.1 Gamepad (`Input/*`, 1.9k lines)
- `GamepadInput.cs` (402): XInput (`xinput1_4.dll`, fallback `xinput9_1_0.dll`) polled at 60 Hz on the UI thread; raises `Pressed(PadButton)`; D-pad and left stick (threshold 0.55) repeat while held; right stick scrolls (speed, not distance); silent when the window is not active (the game has the pad). `InputKind { Gamepad, Keyboard, Mouse }` tracks what was touched last and decides hint glyphs.
- `SdlPads.cs` (359): for pads XInput does not see (Switch Pro, Joy-Con, DualSense) loads a private copy of the game's own `SDL3.dll` on its own thread, only while the launcher is in front; XInput pads win. Not needed natively: the fork already has SDL3 input; reuse the game's `input_map` and the game's `pad_layout`.
- `PadLayout.cs` (235): the only place that decides which physical button is A/B: `pad_layout = auto | nintendo | xbox` (also `playstation`, `keyboard` for button icons). Switch layout: east button = A (confirm), south = B. Auto: Switch if SDL labels the right button A (Switch Pro, Joy-Con, handhelds), else Xbox. Steam Input virtual pad (28de:11ff) resolves to the real pad via `SteamVirtualGamepadInfo`; SDL's swap of Switch face buttons is undone once. A launcher action must never need the Guide button or View+Menu.
- `PadButton` roles: A confirm, B back, X/Y page-specific, LB/RB, Start (settings), Back. Overlay summon: the Guide button, Select+Start or Select-held (`Core/Overlay/OverlayShortcut.cs`) - not needed once the menu is in-process; the fork's existing `menu_shortcut` applies.

### 5.2 Focus model (`Input/FocusNav.cs` 346, `Controls/FocusRing.cs`)
Every visible enabled button / text box / slider / list item is a **focus stop** automatically; the nearest stop in the pressed direction wins; sideways prefers the same line; attached properties: `IsDefault` (first focus when a page/layer opens), `IsGroup` (remembers last focused stop; re-entering returns there; a `CategoryList` returns to its selected entry), `IsStop`, `Skip`, `IsBanner`, `IsColumn`. When a stop is taller than its list, what the scrolling list *shows* counts. Focus is never lost: when the focused control disappears a stop of the top layer takes it within 250 ms (`_focusGuard`); closing a layer returns focus to where it was; going back to a page restores focus and scroll position (views kept alive while on the stack). The focus indicator is always the "focus card" (white or Focus.Fill card + rotating ring); never draw another. ImGui equivalent: keep a per-layer "last focused id" stack, use `ImGuiConfigFlags_NavEnableGamepad` and custom nav highlight, plus a focus-guard on frame end.

### 5.3 Pointer, touch, keyboard
- Touch = mouse (WPF promotes; under Wine/gamescope already mouse). One rule (`Input/Tap.cs`, `TapTracker.cs`, slop **10 DIP of the window**): a press that stays within the slop is a tap and acts **on release**; leaving the slop makes it a drag for the rest of the press (button takes no click, `SmoothScrollViewer` scrolls, flick coasts 0.4 s). Never act on mouse-down; drag stays with sliders, scroll bars, text.
- Hints are clickable for mouse/touch. Scrims (dim layers) close their layer on tap.
- Keyboard: full parity (see global pad map). Text boxes: with a real keyboard type directly; with pad or touch (and in Deck Game Mode / Wine with a controller) A or touch opens the on-screen keyboard; Enter or OK raises `TextEntry.Submitted`.
- Placeholder text is drawn by the box itself where the text starts (never a TextBlock over it); label beside/above the box, never only placeholder.
- Window: F11 fullscreen; close-to-tray (Windows); Deck Game Mode detection (`SteamGamepadUI`, `GAMESCOPE_WAYLAND_DISPLAY`, `XDG_CURRENT_DESKTOP=gamescope`).

### 5.4 Scaling and accessibility
Stage scaling (4.2); Contrast setting (4 steps, WCAG 4.5:1 enforced for text, 3:1 accent); status never by colour alone (icon + word: green check "Accepted", amber warning "Not accepted"); minimum text 21 units (about 21 px at 1080p); focus ring always visible; no motion that cannot be skipped except the 5 s ring turn; larger text = change stage (no separate text-scale setting). No screen-reader support, no sound cues.

### 5.5 Languages (15)
`Core/Locales.cs` (70 lines) is the one list: **en, de, es, fr, it, nl, pl, pt-BR, pt-PT, tr, ru, ja, ko, zh-Hans, zh-Hant** (no Arabic: no RTL layout). Chosen by `UiSettings.Locale`, else closest to the system (`Locales.Closest`: pt-BR only for Brazil, zh-Hant for TW/HK/MO, any Spanish -> es), else en; `--locale` overrides.
Strings live in **flat JSON catalogs** `i18n/<locale>.json` (1698 keys each, identical key set; `"key": "text"`, `{name}` placeholders, no plural forms: write texts that read for any number). Not resx. Runtime: `Strings.cs` (App, 86 lines: `S["key"]`, `S.Format("key", ("n","3"))`, indexer notifies `Item[]`, culture-aware `Number`), core texts via `Core/Strings.cs` (555 lines; **no English in code**, each text is a `core.*` key, `CoreStrings.Use(S.Find, culture)`), fallback chain: language -> English -> the key. English is embedded in the Core assembly so tests/headless speak English; `CatalogTests` fails on a missing key, a different placeholder set or an empty text. A language change needs no restart (pages are `Recreate()`d).
Key prefixes in en.json (counts): core 430, gs 344 (game settings), settings 301, setup 106, mods 97, home 54, picker 48, friends 42, update 33, lobby 26, nextendo 24, overlay 22, servers 20, races 15, checklist 13, quitgame 11, crash 11, gamecopy 11, report 11, gamework 10, updater 9, power 9, playon 7, quit 7, hint 7, common 5, keyboard 5, whatsnew 5, play 4, online 3, privacy 2, tray 2, pin 2.
Online-owned prefixes (move into the mod's catalogs): friends, lobby, nextendo, servers, races, report, playon, online, privacy, pin, most of setup (name/online/server/register/consent/pin steps), settings.profile/online/chat(voice)/notify/report/privacy, parts of core.* (seat, session, server). Launcher-only prefixes (drop): overlay, updater, update (self-update part), tray, gamework (runtime download), quitgame (overlay quit), playon.
Existing gs.* translations come from mkw-recomp's `.po` files, so the fork may already have them; the 15 JSON catalogs are the migration source for everything else (convert JSON -> .po or keep JSON; the format is trivially parseable in C++).

---

## 6. Volume estimate (non-blank lines are within ~5 % of these; counts are line counts of `*.xaml` / `*.cs`, excluding `obj/` and `bin/`)

| Area | XAML | C# | Port note |
|---|---|---|---|
| Themes (`Themes/`: colours, typography, icons, controls templates, palette, fonts) | 1226 | 180 | design tokens + 12 control styles; most of the look. `Controls.xaml` alone is 1030 |
| Controls (`Controls/`: ConsoleButton, SettingsRow, Slider, Tile, DockButton, Avatar, HintBar, SlideHost, BottomSheet, ModalHost, OSK, SmoothScrollViewer, FocusRing, EntryList, Spinner, NetworkIcon...) | 401 | 2319 | the widget library; SmoothScrollViewer 587, Display 477 |
| Views (home, checklist, whatsnew, friends, picker, onlinelocked, viewmap) | 4020 total for Views, of which top-level 1.4k | 1429 | |
| Views/Settings | 1882 | 888 | online-heavy: OnlinePane 293, Voice 152, Race/Lobby/Report/Blocked/Hidden pages |
| Views/Mods | 541 | 56 | |
| Views/Setup | 483 | 75 | |
| ViewModels (`ViewModels/` + `Parts/`) | 0 | 11618 + 1382 = 13.0k | ShellViewModel 712 (+12 partials), Picker 750, Mods 711, Setup 667+382, Home 577, Friends 568, Settings ~1.7k, ModBrowser 333, Lobby 269 |
| Input (pad, SDL pads, focus nav, scroll motion, tap, text entry, layout) | 0 | 1900 | replaced mostly by ImGui nav + the game's SDL input; keep ScrollMotion, FocusNav ideas, TapTracker |
| Overlay (game window, guide watcher, in-game toasts, art, controller) | 0 | 1727 | LAUNCHER-ONLY |
| Design (demo launcher fake) | 0 | 2140 | dev fixture |
| Desktop (tray) + Platform (Wine, system status) | 0 | 931 | LAUNCHER-ONLY except battery/clock |
| App root (MainWindow*, App*, Strings, Converters, Harness) | 127 | 1957 | MainWindow.Overlay 321, Harness 421+107 |
| i18n catalogs | - | 15 x 1698 lines JSON = 25.5k lines (1698 keys, ~100 KB each) | data |
| **Mkwmp.App total** | **5774** | **24201** | |
| Mkwmp.Core (logic, 31178 total): Net 3654, Targets 9559 (MkwRecomp 7533), Overlay 2193, Updates 573, Mods 508, Files 1000, Diagnostics 1354 | - | 31178 | most is launcher plumbing; game-settings table (RecompSettings 916 + GameSettings 202 + RecompIni 245), checklist (413), mods (RecompMods 822, ModImport 647, GameBanana 508), file browser (FileBrowser 729, FileHost 212), changelog (160) are what the native UI still needs |
| Mkwmp.Update + Mkwmp.Updater (self-updater) | - | 2.0k | LAUNCHER-ONLY |
| Tests (`Mkwmp.Core.Tests`) | - | ~19k | the logic tests double as the spec for CORE rows (GameSettingsTests 941, PlayChecklistTests 413, FilePickerTests 453, ModsTests 828, ShellMathTests 562, CatalogTests 176) |

Rough porting sizing (my estimate, not measured): the CORE UI surface is about 30 % of Mkwmp.App (~1.7k XAML + ~7k C# of view models/pages) plus the widget library (~2.4k) and design tokens (~0.4k); in C++/ImGui that is on the order of 8 to 11k lines for widgets + pages with a data-driven settings table, plus ~1.5k for the hint/focus/scroll/OSK input layer. The ONLINE pages (friends panel, lobby, races, report, blocked, voice/camera, server picker, setup online steps) are about 35 % of the view-model code (~4.5k C#) and ~2.2k XAML; they re-use the same widgets inside the mod. LAUNCHER-ONLY is about 15 % (overlay, updater, tray, Wine, runtime install) and is deleted, not ported.

---

## 7. Hand-off notes for the port

1. Port the **widget library first** (focus card + ring, SettingsRow 4 kinds, slider, tile, dock button, avatar, hint bar, slide host, modal host, toast host, OSK, picker), then pages as data: the Settings frame `[rail | content]` takes a list of `{key, title, icon, rows}`; the mod options page and the game settings pages are the same component, fed by a schema (3.1).
2. The mod contributes: an `Online` overlay tab, home dock entries (Friends), status segments, TopBar avatars, toasts, and an options page. Give the core UI a registry (`register_dock_entry`, `register_status_segment`, `register_settings_page`, `register_toast_source`) mirroring `HomeViewModel.Tiles`, the dock `StackPanel` and `SettingsViewModel.Categories`, rather than hard-coding.
3. Drop the "locked online" machinery as such: `Shell.OnlineEnabled`, `OnlineLocked`, `Dependents` for locks (about 12 call sites listed in DESIGN.md section 12). The mod shows its own onboarding when not signed in.
4. Keep the Palette contrast math, the overlay animation recipe (4.6), `ScrollMotion`, `TapTracker`, `FocusNav` rules and the `PadLayout` decision: they are pure functions with tests in `Mkwmp.Core.Tests` (`ShellMathTests.cs`, `OverlayTests.cs`).
5. Strings: keep flat key catalogs; keep the fallback chain and the "no English in code" rule.
