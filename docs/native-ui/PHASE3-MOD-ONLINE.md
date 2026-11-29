# Phase 3: MKWMP's online features move from the WPF launcher into the mod (analysis and plan, 2026-11-29)

Study only: nothing was built, run or changed. Sources read: `docs/native-ui/*`, the fork's `runtime/plugin/mkw_ui.h`,
`ui_ext.c`, `runtime/ui/shell/*`, `runtime/ui/pages/home.cpp` (branch `native-ui`, working tree), the launcher
(`launcher/src/Mkwmp.Core`, `Mkwmp.App`), the mod (`native/probe/src`, `build_plugin.py`), `docs/contracts/*`,
`docs/ARCHITECTURE.md`, `rust/seat`, `rust/beholder`. Line references are to the trees as they are today
(mkwmp 63508a7, fork b6ceffd plus its uncommitted shell and pages).

Decisions this rests on (DESIGN.md section 8, final): the runtime has nothing about online play (LAN stays); everything
about MKWMP's servers lives in the mod: an overlay tab `Online` (there only while the mod is on), home-screen items
(Friends dock icon, card, side entry, badges) and Mods > MKWMP > Options as a `[sidebar | content]` page; the WPF
launcher ends as a thin Windows installer/updater.

## 0. The five facts that shape the plan

1. **Half of the launcher-free logic already exists in C.** `seatapi.c` is a complete blocking client of the seat API
   (register, restore, status, join/poll/leave, presence, friends and its long poll, friend request/accept/remove,
   profile delete, reports get/file/withdraw; `seatapi.h:39-124`). `seatd.c` answers the launcher's local routes
   `/local/v1/seat`, `/friends`, `/voice`, `/voice/mute`, `/voice/devices` inside the game ("direct" mode,
   `backend_plugin.c:162-215`, `config.c:162-168`). What is missing is everything that *decides* and *shows*: nothing
   calls register, the friend actions, the reports or the profile delete; there is no privacy call, no server list, no
   Nextendo sign-in, and direct mode switches the roster hook and the cheat flags off (`rosterhook.c:104-107`,
   `achook.c:160-164`).
2. **There are no client keys.** The account is a name (3-16 of `[A-Za-z0-9_-]`) and a 6-digit PIN the server makes;
   every Ed25519 key is the server's (ticket signing, beholder announces) or the release's (`SHA256SUMS.sig`). The
   client's secrets are the PIN (plain text today, in `client.toml` and in `mod-settings/mkwmp.ini`), the seat ticket
   (plain in `mkwmp.toml`), the session key and presence token (memory), and the Nextendo refresh token (the only one
   protected: DPAPI, `NextendoVault.cs:16-78`). The mod has no SHA-256, no CSPRNG and no signature code (only SHA-1
   in `uuid5.c`).
3. **The mod runs in two processes, one after the other.** The start screen is its own process: the runtime loads an
   enabled mod's library there only when its file exports `mkw_ui_init` (`ui_ext.c:432-475`), `mkw_plugin_init` is not
   called and no `MkwPluginApi` exists. At Play the start screen calls `on_close` and, on Windows, stays in memory
   waiting for the game (`mkw_ui.h:270-274`). So the mod needs an online core that works without the plugin API, holds
   a presence in the start screen, lets go of it at `on_close`, and hands everything to the game process through
   files, never through memory.
4. **The extension exists; two hosts of it do not.** `mkw_ui.h` version 1, the registry, `ui_ext.c` and the start
   screen's renderer of a mod's page (`shell_modpage.cpp`) and home items (`home.cpp:82-130, 165-188, 300-325`) are
   written. Not written (fork `ui/shell/README.md`, "Not here yet"): the in-game overlay host (so a registered tab is
   stored and never drawn), toasts in the game, a toast's own action, a mod's first-run welcome. The mod's vendored
   `mkw_plugin.h` has no `extension` entry and nothing in `native/` includes `mkw_ui.h`.
5. **Version 1 of the extension has not shipped.** It is on a branch, in no fork release. Every gap in section 3 can
   still be closed inside version 1 without a compatibility burden. After the first fork release with it, the tables
   only grow at their end.

## 1. Inventory: every online feature today

Numbers in the first column are the rows of LAUNCHER-INVENTORY.md section 2 (the 24 ONLINE rows). L = C# launcher,
M = mod, S = server. `client.toml` is beside the launcher's exe (`LauncherOptions.cs:160-162`);
`mkwmp.ini` is `<player>/mod-settings/mkwmp.ini`; `mkwmp.toml` is in the game folder or the mod folder.

| # | Feature | Logic today | State and where it is stored | Network calls | UI today |
|---|---|---|---|---|---|
| 27 | Name (gamertag) | L `Launcher.Profile.cs`, rules `ClientConfig.cs:105-108`; M `seatapi_name_ok` | `client.toml` `name`; `mkwmp.ini` `pin_name` | `GET /seat/v1/profiles/{name}` (free?) | Settings > Profile, welcome step Name |
| 28 | Register, "I have a PIN", restore, delete, PIN shown | L `RegisterAsync :36`, `UsePinAsync :75`, `SignInAsync :249-301`, `DeleteProfileAsync :117`; M has `seatapi_register`, `_restore`, `_profile_delete` (only restore is called, `seatd.c:161-171`) | PIN plain: `client.toml` `pin` and `[servers."addr"] name/pin/consent`; copy in `mkwmp.ini` `pin`, `pin_name`, `server` | `POST /seat/v1/profiles {name[,pin]}`, `DELETE /seat/v1/profiles/{name} {pin}`, `POST /seat/v1/presence {name,pin}` (the PIN check) | `ProfileForm.cs`, `PinField` (six dots, eye), `PinReveal` page, welcome steps Register and PIN |
| 40 | Seat, queue, session | L `SeatSession.cs` (states Refused, Seated, Queued, Busy, WaitingForGame, Joining; heartbeat `nextPollMs` 1-30 s; idle release 90 s), `Launcher.Session.cs:123-231`; M `seat.c` (client of `/local/v1/seat`, queue wait every 2 s, keepalive 15 s), `seatd.c` (direct: join, poll, leave on `on_exit`) | session id and key in memory; ticket `mkw1.<payload>.<sig>` in memory and in `mkwmp.toml` `ticket` | `GET /seat/v1/status`, `POST /seat/v1/sessions`, `GET`/`DELETE /seat/v1/sessions/{id}` (bearer session key) | Home Play tile states, status line, checklist row |
| 41, 30 | Server picker, typed address, disconnect | L `Beholder.cs`, `Launcher.Servers.cs`, `Launcher.Online.cs:16`, `Parts/ServerPicker.cs` (re-measure every 15 s) | `client.toml` `server`, `beholder`, `closest_servers`, `[[server_list.hidden]]` (max 500); `beholder-cache.json` | `GET {beholder}/beholder/v1/servers` (64 KiB, 5 s); latency = median of 3 timed `GET {server}/ping` after one warm-up, 6 at once, 3 s; first 50 not hidden; window of 5 | `OnlinePane`, `ServerList` (latency bars, ms, region, version, players, queue), welcome step Server |
| 33 | Hidden servers; "announcer" | L `HideServerAsync`/`ShowServerAsync`; the announcer is the beholder's address (`SettingsViewModel.Announcer.cs:53-80`) | as above | none | `HiddenServersPage`, a text row |
| 31, 53 | Privacy policy, consent | L `Launcher.Privacy.cs`; M reads only the local flag `consent18` | `client.toml` `adult_consent`, `[servers.x].consent`; `mkwmp.ini` `consent18`; the server keeps the accepted version | `GET {server}/privacy` (markdown, version = ETag, up to 256 KiB), `PUT /seat/v1/privacy {accepted,version}` (presence bearer); presence answers `privacyAccepted/Version/Enforced` | privacy page = the welcome's consent page (`PrivacyPolicyPanel`, `MarkdownView`) |
| 42, 4, 11 | Friends (MKWMP servers): list, add, accept, decline, cancel, remove; dock button; top-bar avatars | L `Launcher.Profile.cs:331-502`, `FriendsPanelModel.cs`, `FriendWatch.cs`; M `seatd.c:173-215` follows the long poll but only logs, `friends.c` feeds the game's own friend list | presence token in memory; nothing on disk | `POST`/`DELETE /seat/v1/presence`; `GET /seat/v1/friends[?since]` (held 25 s); `POST /seat/v1/friends {name}`; `POST .../{name}/accept`; `DELETE .../{name}` | Friends panel (700 wide, Y/RB anywhere), dock button with request dot, `TopBar` avatars (initials on a disc) |
| 48, 35 | Friend toasts and their three switches | L `FriendWatch.cs` (first list is the baseline; one toast per name and kind per 5 min) | `client.toml` `[background] notify_online/playing/requests` | none of its own | `ToastHost`; in game through `GET /local/v1/toasts` |
| 43 | Current lobby, lobby player | M `rosterhook.c` reads the game's roster and posts it; L `Lobby.cs` keeps it (32 members, memory only), `LobbyReport` (clipboard text) | memory | none (never sent anywhere) | `LobbyPage`, `LobbyPlayerPage`; in game the overlay's Lobby pane |
| 44 | Previous races (5 races, 48 h) | L `RaceHistory.cs:83-166`, `Launcher.Races.cs:30,81` | `races/races.json` beside `client.toml` (`{v:2,races:[{id,time,network,server,key,players[{uid,name,local,names[]}]}]}`), pruned on write, at start, on read, by a timer; kept out of bug reports | none | `PreviousRacesPage`, `RacePage`, `RacePlayerPage` |
| 45, 32 | Report abuse | L `Profile.cs:535-597`; M `seatapi_report_*` exist, unused | none locally (one open report, on the server) | `GET`/`POST`/`DELETE /seat/v1/reports` (six reasons, details to 500 characters, optional `kind` voice or camera when the status lists it) | `ReportPage`; in game the Report modal |
| 46 | Blocked players | L `BlockedPlayersViewModel.cs`: Nextendo blocks only; MKWMP servers have no block route | on Nextendo's server | `GET /api/friends/blocked`, `POST /api/friends/{block,unblock}` | `BlockedPlayersPage` |
| 34 | Voice and camera settings, mutes | L `SettingsViewModel.Voice.cs`, `Launcher.ModSettings.cs:26-51` (copies into `mkwmp.ini`); M `voice.c` (loads `mkwmp-voice.dll`, polls `/local/v1/voice` every 2 s), `camera.c`, `seatd.c:45-76` (mutes) | `client.toml` `[voice]` (enabled, input, output, gains, camera, camera_name, camera_mirror, device lists, `[[voice.mutes]]`); `mkwmp.ini` `voice*`, `camera*`, `mutes.1..3` | none (the relay traffic is the mod's, with the ticket) | `VoicePane`; device lists come from the game (`POST /local/v1/voice/devices`) or winmm (`WinMm.cs:120-149`) |
| 34, 47 | Mic test, hear myself, output test, camera test | L only: `DeviceLab.cs:252-476` (winmm capture, peak level, playback, a chime), `CameraTestViewModel.cs` (loads `mkwmp-camera.dll` itself) | none | none | toggles in `VoicePane`, `CameraTestPage` |
| 29, 53 | Nextendo account: link, unlink, friend code | L `Launcher.Nextendo.cs:111,224`, `NextendoApi.cs`, `NextendoAccount.cs`, `NextendoLoopback.cs`, `NextendoVault.cs` | refresh token (rotating, 30 days) in `nextendo.dat` (DPAPI); access token (1 h) and game token `nx2` (24 h) in memory; `client.toml` `[nextendo] play_on, pid, username, friend_code` | OAuth PKCE S256 with a loopback redirect: `/api/oauth/authorize` in the browser, `POST /api/oauth/token`, `GET /api/oauth/userinfo`, `POST /api/oauth/revoke`; `POST /api/nex-token`; `GET /api/developers/network-config`; `GET /api/online-status` | `NextendoPane`, `NextendoSignInModal`, welcome step Online |
| 42, 46 | Nextendo friends, presence, avatars, players met, lobbies count | L `NextendoFriends.cs` (30 s; 10 s after an action), `NextendoAvatars.cs`, `NextendoLive.cs` (45 s, home only); M `nxfriends.c` reads the game's own friend ids | avatar cache `cache/nextendo-avatars/*.img` (2 MB each, 50 MB) | `GET /api/friends`, `POST /api/friends[/accept,decline,remove,block,unblock,favorite]`, `GET /api/recent-players`, `POST /api/presence` (60 s), `GET /api/avatar?pid=`, `GET /api/status/live` | the same Friends panel in its Nextendo variant |
| 6, 57, 50 | Home status (server, account), sign-in banner, invitation card, checklist row Online, "configure online first" card | L `HomeViewModel.cs`, `PlayChecklist.cs`, `Shell.OnlineEnabled` | derived | none | home status line, cards |
| - | Online-hacks lock | three layers: L strips `TURBO, TURBO_SPEED, FREEZE_KEYS, SEED, INPUT_SCRIPT` from `mkw.ini` and the environment and forces `logic_hz=60` (`RecompSettings.cs:297-332`, `MkwRecompTarget.cs:112,530-557`); M `hacks.c:47-60` refuses or leaves online; runtime `hacks_lock` (plugin API 6), called every second while online (`npln.c:125-131`) | none | none | locked rows in the launcher, a toast in game |
| - | Cheat flags, rename toasts | M `anticheat.c`, `achook.c` post `POST /local/v1/race/flag`; L `Launcher.Cheat.cs` makes the toast | memory | none | toasts |
| - | Update of the mod | L: the mod zip ships inside each launcher release, checked against the release's signed `SHA256SUMS` (`Launcher.Game.cs:342-405`); a required launcher update that is skipped means offline only (`Launcher.Updates.cs:33-62`) | - | GitHub releases of `anarqz/mkwmp` | update modal |

What the launcher's local API carries, and what becomes of each route:

| Route | Today | Without a launcher |
|---|---|---|
| `POST /local/v1/seat`, `GET /friends`, `GET /voice`, `POST /voice/devices`, `POST /voice/mute` | answered by the launcher, or by `seatd.c` in direct mode | stay inside the mod: `seatd.c` keeps answering `seat.c`, `friends.c` and `voice.c` unchanged, fed by the new online core |
| `GET /local/v1/nextendo/session` | launcher only; direct mode forces the MKWMP backend (`config.c:148-155`) | answered by the mod's own Nextendo module (work package M8) |
| `GET /local/v1/room` | launcher only (404 in direct mode) | from the seat view's `room` object, which `seatd.c` already receives |
| `POST /roster`, `POST /race/flag` | launcher only; the hooks switch themselves off in direct mode | in-process calls into the mod's lobby and race store (M6) |
| `GET /toasts`, `GET /overlay/view`, `POST /overlay/action`, `GET /overlay/state`, `POST /overlay/open`, `/instance/*` | the launcher's UI state mirrored to the mod | gone: the runtime draws the mod's descriptors |

## 2. Targets: where each feature goes

New mod modules sit in `native/probe/src/online/` (C, no UI) and `native/probe/src/ui/` (C, descriptors only). The
Options page is one `SIDEBAR_CONTENT` page with the id `options`; the `Online` tab points at a second
`SIDEBAR_CONTENT` page, `online`; the Friends home items open the page `friends`.

| Feature | Logic in the mod | UI through `mkw_ui.h` | Can version 1 say it? |
|---|---|---|---|
| Name, register, PIN, delete | new `online/account.c` over `seatapi.c` (register, use a PIN, restore, delete, PIN per server) | Options > Profile: `row_text` (name), `row_text` with `MKW_INPUT_DIGITS` and `MKW_INPUT_PASSWORD` (PIN, cap 7), `row_action` "Show PIN", `button` DANGER "Delete profile" | Mostly. Gaps G3 (name character set), G6 (a question before deleting) |
| Seat, queue | `seat.c` and `seatd.c` as they are; `online/state.c` publishes the state | `Online` tab > Status: `card` (server, seated or queued with its place, room); a toast with a fixed id replaced in place while queued; home card subtitle and tone | Yes, once the overlay host draws tabs and toasts in game (F1) |
| Server picker, typed address, hidden servers, beholder address | new `online/servers.c` (beholder list, cache file, ping median, ranking, hidden list) | Options > Servers: `list_begin`/`list_item` (title = name, detail = "23 ms, region, 12/50, queue 0", actions Use / Hide), `row_text` (address), `row_action` Refresh, `busy` while measuring; a page `hidden-servers` | Yes. Latency bars become text (G12, cosmetic) |
| Privacy and consent | `seatapi.c` gains `privacy_get` and `privacy_put`; `account.c` keeps the accepted version per server | page `privacy`: `section` and `text` chunks, `button` PRIMARY "I accept", `button` "Not now"; first run: a welcome registration | Partly. Gaps G5 (a long document: 1023 bytes a string, 64 KiB a build; the launcher allows 256 KiB), G1 (no welcome hook) |
| Friends (MKWMP), requests | new `online/friendsvc.c`: presence and long poll in both hosts, actions through `seatapi_friend_*`; `friends.c` reads its list | page `friends`: `row_text` + `button` Add, sections Requests / Friends / Sent as lists with actions; home items DOCK and SIDEBAR with `badge` = requests; `Online` tab entry Friends | Yes for lists and badges. Gaps G2 (avatar and presence state of a list item), G8 (a 700-wide panel over any page with Y/RB) |
| Friend toasts and switches | `online/friendwatch.c` (port of `FriendWatch.cs`, pure) | `MkwUiApi.toast`; Options > Notifications: three `row_toggle`, `row_action` "Test" | Yes; pressing a toast is not drawn yet (F2) |
| Current lobby, lobby player | new `online/lobby.c` (port of `Lobby.cs`), fed by `rosterhook.c` in-process | `Online` tab > Current Lobby: list of players; page `player` (names seen, `button` Report, `row_action` Copy) | Yes |
| Previous races | new `online/races.c` (port of `RaceHistory.cs`: 5 races, 48 h, prune on write, at start, on read) | page `races` (list), page `race`, the shared page `player` | Yes. Gap G4 (where the file goes) |
| Report abuse | `seatapi_report_*` (exist) behind `online/report.c` | page `report`: `row_choice` reason (6), `row_text` details, `button` PRIMARY Send, `card` for the open report with Withdraw | Partly. Gap G7 (details: a text row holds 255 bytes, the server takes 500 characters) |
| Blocked players | Nextendo only: `online/nx_friends.c` | page `blocked`: list with action Unblock | Yes |
| Voice and camera settings | `mkwmp.ini` keys as today (`voice`, `voice_input`, `voice_output`, `voice_in_gain`, `voice_out_gain`, `camera`, `camera_view`, `camera_mirror`, `camera_device`); `seatd.c` already reads them | Options > Voice & Camera: `row_toggle`, `row_choice` (devices, at most 64), `row_range` ("%.0f %%"), dependents simply not appended while their switch is off | Yes |
| Device lists | the voice library's `devices_json` and the camera library's `devices_json`, loaded in whichever host shows the page | `row_choice` | Yes, but the libraries must load in the start screen too (risk R6) |
| Mic test, hear myself, output test | new exports of `mkwmp-voice.dll` (test start, level, stop, chime): the launcher's winmm code is not ported | `row_toggle` Test, a level meter | Gap G9 (no progress or meter descriptor; a canvas does it) |
| Camera test | `camlib.c` frames into a texture (`texture_update`) | page `camera-test`: `canvas` (or `image` with a texture updated each frame), `row_toggle` Mirror | Yes (this is what the canvas is for) |
| Muted players | `seatd_mutes`, `seatd_unmute` (exist, no caller) | list with action Unmute | Yes |
| Nextendo account | new `online/nextendo_auth.c` (PKCE, loopback listener, token refresh, vault), `online/nx_friends.c`; `nextendo.c` asks it instead of the launcher | Options > Nextendo: `card` (account, friend code), `button` Sign in / Sign out, `busy` "Waiting for the browser" + `button` Cancel, `row_action` Copy code | Yes. Gap G10 (open a link, copy text: the mod can do both itself) |
| Nextendo friends, avatars | as above; avatars decoded in the mod (stb_image is already in `third_party/imgui`) into textures | the `friends` page in its Nextendo variant (code field, favourites, players met) | Gap G2 (avatars) |
| Home status, sign-in banner, "configure online" | `online/state.c` | home CARD: subtitle "Sign in to play online" with tone WARN, or "Seats 12/50"; SIDEBAR chip "Friends" with the count | Partly. Gap G11 (no segment of the status line; the card carries it) |
| Online-hacks lock | `hacks.c` and `hacks_lock` as they are | `Online` tab > Status: `card` ERROR "Turn off ... in Settings > Hacks" ; a toast when going online is refused | Yes. Gap G13 (cannot open a core page such as `settings`) |
| Cheat flags, renames | `anticheat.c`, `achook.c` call the mod's toast source directly | `MkwUiApi.toast` | Yes, with F1 |
| Update of the mod | section 4.11 | home CARD "Update available", Options > About | Yes |

## 3. Gaps in `mkw_ui.h` and in its renderer

Gaps of the header (ABI). None blocks a first version; each has a workaround. All can still go into version 1
(fact 5).

| Id | Gap | Why it matters | Workaround today | Proposed |
|---|---|---|---|---|
| G1 | No first-run hook: a mod cannot put a step into the welcome flow | consent and sign-in must be offered before the first Play, not found by chance | home CARD in tone WARN "Set up online play" opening the page `welcome`, plus one toast | `MKW_UI_WELCOME` registration (id, title, page, a `done` flag the mod sets); the shell shows the pages of not-done ones after its own steps |
| G2 | A list item has one icon, one detail string and a badge: no avatar (disc with initials, or a round picture), no state tone, no second line | friends, lobby and race players are the heart of the online pages | named icon `user`; state as words in the detail ("Playing") | `MKW_UI_ICON_AVATAR` (name gives the disc colour and initials; `texture` optional, drawn round) and a `tone` for the item's dot. Needs a `list_item2` entry appended to the builder, since `list_item`'s signature is fixed |
| G3 | `row_text` flags are PASSWORD and DIGITS only | a name is 3-16 of `[A-Za-z0-9_-]`; the on-screen keyboard should offer only those | check after entry, show a `text` line in tone ERROR | `MKW_INPUT_NAME = 4` (the kit already has a gamertag character set in the launcher's keyboard) |
| G4 | No per-player folder for a mod's own files; `setting_set` values are one line of at most 1024 bytes | `races.json`, the beholder cache, the hidden list, the Nextendo vault and the avatar cache need a place that survives a mod update (the mod's folder is replaced) | a folder beside `mod-settings` computed by the mod from the player folder it can see only in the game | `const char *data_dir` appended to `MkwUiApi` (and to `MkwPluginApi`): `<player folder>/mod-data/<mod>/`, made by the runtime |
| G5 | A builder string is 1023 bytes, a build 64 KiB of text and 512 descriptors | the privacy policy (the launcher reads up to 256 KiB of markdown) | split by paragraph into `section` and `text`; over the budget, page it ("Next") | a `document` descriptor: text the runtime keeps by id and scrolls, set once (`MkwUiApi.document_set(ctx, id, utf8, len)`) |
| G6 | No question ("Delete this profile?") | delete profile, disconnect, sign out, withdraw a report | a second page with the DANGER button, or a two-press button whose label changes | `int (*ask)(b, id, title, text, const char *const *answers, n)` in the builder, answered in the next build (the kit has the modal) |
| G7 | A text row holds 255 bytes, one line | report details (500 characters) | accept 255 bytes for version 1 | `row_text` cap to 1024 and a multi-line flag |
| G8 | No layer over the current page and no page button (Y / RB opens Friends anywhere, as in the launcher) | the Friends panel is reachable from every page today | Friends is a page: dock icon, top chip, `Online` tab entry | `MKW_UI_LAYOUT_PANEL` (right drawer) and an optional `shortcut` on a home item |
| G9 | No progress bar or level meter | mic level, download of an avatar set, queue | `canvas` with two rectangles; or text | `progress(b, id, fraction, text)` |
| G10 | No "open this link" and no clipboard | the Nextendo sign-in opens the browser; copy friend code, copy report text | the mod calls the system itself (`ShellExecuteW` / `xdg-open`, Win32 clipboard / SDL is not reachable) | `open_url` and `clipboard_set` in `MkwUiApi`: the runtime already has both, and knows the Steam Deck cases |
| G11 | No segment of the home status line | "Server: X, 12 of 50 seats" | the home CARD's subtitle | leave out |
| G12 | No latency bars, no columns in a list item | server list | text | leave out |
| G13 | `open` opens only the mod's own pages | "Open Settings > Hacks" from the lock's card | tell the player where it is | let `open` take a core page id with a prefix (`core:settings/hacks`) |
| G14 | 16 pages per plugin | the mod needs about 16 (options, online, friends, welcome, privacy, servers-hidden, lobby, player, races, race, report, blocked, camera-test, pin, nextendo-wait, about) and Back only pops real pages | reuse one `player` page for lobby and race players | raise `UI_OWNER_PAGES` to 32 (a constant of the runtime, not ABI) |

Gaps of the renderer (the header can say it, the fork does not draw it yet):

| Id | Gap | Where |
|---|---|---|
| R-a | The in-game overlay host: tabs are registered and never drawn; a mod's page is built with `info.host = MKW_UI_HOST_LAUNCHER` hard-coded | `shell_modpage.cpp:121`, fork `ui/shell/README.md` |
| R-b | Toasts in the game, also while the overlay is closed (in-race toasts at the top right are wanted), clear of the runtime's FPS display | `shell_view.cpp:120-137` is the start screen only |
| R-c | A toast's `page` / `activate` is stored but a toast cannot be pressed | same |
| R-d | `MKW_UI_ICON_TEXTURE` is ignored by list items, home chips, dock icons and cards (`NamedIcon` returns nothing for it) | `shell_modpage.cpp:74-76`, `home.cpp:125,318` |
| R-e | The dock shows a dot for any badge, never the count; dock tint is always orange (which happens to be the launcher's Friends tint) | `home.cpp:316-324` |
| R-f | The top bar takes side entries only while there is room, as text chips: the launcher's row of friends' avatars is not there | `home.cpp:124-131` |

Things that looked like gaps and are not: password fields (`MKW_INPUT_PASSWORD`, drawn as dots, text only in the
keyboard, `shell_modpage.cpp:276-290`); live lists and timers (a shown page is built every frame, `invalidate` wakes a
waiting one); camera previews (`canvas`, `texture_update`); dependents (the mod does not append the rows); badges on
sidebar entries, tabs and home items; QR codes (none is used today; one would be an `image` of a texture the mod fills).

## 4. What the mod must do with no launcher

### 4.1 Process model
- One online core, `online/core.c`, with no dependency on `MkwPluginApi`: a state struct behind a mutex, one worker
  thread for requests, one for the friends long poll. Build callbacks only copy a snapshot and never wait
  (`mkw_ui.h:22-24`). A change calls `invalidate`.
- Two ways in: `mkw_ui_init` (start screen and game) starts the core in "UI host" form (account, servers, friends,
  settings pages); `mkw_plugin_init` (game only) starts the hooks as today and gets the same table through
  `extension("ui", 1)`.
- At `on_close` in the start screen: stop both threads, `DELETE /seat/v1/presence`, write the state files. The game
  process signs in again (a presence costs one request; at most 4 per profile, so a leaked one is not fatal: it
  lapses after 90 s).
- State crosses processes only through files: `mkwmp.ini` (through `setting_get`/`setting_set`, the same file in both
  hosts, `mkw_ui.h:237-240`) and the mod's data folder (G4).

### 4.2 Sign-in, seat, ticket
- Account = `server`, `pin_name`, `pin`, `consent18` in `mkwmp.ini`, the keys `seatd.c` reads today, now written by the
  mod's own pages. They are per player profile of the runtime, which is new and right: each profile its own name.
  A second set of keys keeps the PIN per server (`acct.<hash of the address>.name/pin/consent`), as `client.toml`'s
  `[servers]` does.
- The seat is taken when the game asks (Online Play): the launcher's seat mode "online". The mode "start" (queue
  before the game starts) has no meaning once the runtime is the app; see decision D4.
- The ticket never touches the disk any more (today it is written into `mkwmp.toml`). `mkwmp.toml` stops existing in
  native mode; the lobby CA (`mkwmp-lobby-ca.pem`) moves from the mod's folder to the data folder.

### 4.3 Secrets on disk
- PIN: plain text in `mkwmp.ini`, as today (it is already there, and in `client.toml`). It is a server-issued
  6-digit code guarded by rate limits (10 wrong tries per IP per 15 minutes), not a password the player chose. Moving
  it into the system's protected store is possible (below) but it would then not follow a copied profile folder.
- Nextendo refresh token: must stay protected. New `plat_secret_{get,set,clear}`: Windows DPAPI
  (`CryptProtectData`, already linking `crypt32`) with the launcher's entropy string so the existing `nextendo.dat`
  can be read as it is; Linux: a file with mode 0600 in the data folder (no keyring dependency), stated plainly in the
  privacy text. The token rotates: write the new one before using the access token, with an atomic replace, and only
  one process refreshes at a time (the start screen stops at `on_close`).
- Ed25519: none needed for the account. Only an update check that verifies a release itself would need a verify
  routine (section 4.11).
- New small primitives the Nextendo sign-in needs: SHA-256 and random bytes (Windows `BCrypt*`; Linux `getrandom`
  and a small public-domain SHA-256), base64url.

### 4.4 Privacy consent, first run
- A mod welcome page: privacy text from the chosen server (`GET /privacy`), "I am 18 or older and accept", then
  `PUT /seat/v1/privacy` once a presence exists, and `consent18=1`. Until then the mod registers the home CARD in tone
  WARN and no `Online` tab content beyond "Set up online play" (the launcher's "locked" machinery is not ported:
  LAUNCHER-INVENTORY section 7 point 3).
- The server's answer wins over the local flag (`privacyAccepted` at sign-in; 403 `PRIVACY_REQUIRED` resets it), as
  `Launcher.Privacy.cs:42-64` does.
- The consent text must name the files the mod keeps (previous races: 5, 48 h, never sent).

### 4.5 Server picker
Port of `Beholder.cs` and `Launcher.Servers.cs` into `online/servers.c`: list from the beholder (https only, http on
the LAN), cache file, 3-sample median over `GET /ping` with a warm-up, 6 at once, first 50 not hidden plus servers the
player has a profile on, window of 5, re-measure every 15 s while the page shows, hidden list (max 500), typed address
checked with `GET /seat/v1/status` (not MKWMP, unreachable, too old). The mod's `plat_http` is blocking: six parallel
measurements need six short-lived threads or WinHTTP's and libcurl's own parallel modes; threads are simpler.

### 4.6 Friends and presence
`online/friendsvc.c` in both hosts: presence, long poll with `since`, wake on an action, `Retry-After` honoured (up to
900 s), sign in again on `PRESENCE_NOT_FOUND`. `friends.c` (the game's own friend list) reads the same list instead of
polling `/local/v1/friends` every 15 s. `friendwatch.c` makes the toasts.

### 4.7 Lobby, previous races, reports
- `rosterhook.c` and `achook.c` stop posting to a launcher and call `online/lobby.c` and the toast source in-process;
  their "off in direct mode" switches go.
- `online/races.c` keeps the user's rule (memory `feedback-previous-races-5-48h`): 5 races, 48 h, pruned on write, at
  start and on view, never sent, counts only in the log, left out of any support bundle. The existing
  `races/races.json` is imported once (section 4.12).
- Reports: `seatapi_report_*`; the `kind` field only when the server's status lists it (`seatapi_report_kinds`).

### 4.8 Blocked players
Nextendo only, on Nextendo's server. On MKWMP servers there is no block; the page says so or is not registered.

### 4.9 Voice and camera settings, device lists
- Settings are already `mkwmp.ini` keys read by `seatd.c:349-356` and `camera.c:31-39`: the pages just write them.
- Device lists: `devices_json` of the two libraries. In the start screen that means loading `mkwmp-voice.dll` and
  `mkwmp-camera.dll` into the launcher process for the page's lifetime (risk R6); in the game they are loaded anyway.
- Tests: the launcher's are winmm code in C#. Add to the voice library (it owns the audio devices): test start with
  input, output and "hear myself", peak level, stop, a chime. A new ABI number beside the existing room API.
- Rule kept (memory `feedback-no-ingame-ui`): nothing injected into the game's own UI; all of this is the runtime's
  overlay and pages.

### 4.10 Online-hacks lock
The launcher's layer (strip `mkw.ini` and the environment before an online start) disappears with the launcher. The
other two stay and are enough to keep the rule (memory `feedback-online-hacks-locked`): `hacks_lock(1)` makes turbo,
freeze and the input script inert live, and for `SEED` and `LOGIC_HZ`, which apply at start only, the mod refuses to
go online. New: say so before the player tries. In the start screen the mod cannot read `mkw.ini` through the
extension; it can read the file itself (it knows `mod_dir`, so the game folder) and show the card "Same randomness is
on: online play is off until it is turned off" on the home card and in Options. A "fix it" button needs a way to
change a core setting from the start screen, which the extension does not have: leave it as words (G13).

### 4.11 Updates of the mod
Today nothing updates the mod but the launcher (the zip inside each launcher release, signed sums). The fork's Mods
page knows no update of a mod (fork `ui/pages/README.md`). Three ways, decision D2:
(a) the thin installer updates fork and mod on Windows, and the mod only *detects* (latest release tag of
`anarqz/mkwmp`, cached for hours; a home card "Update available" whose button starts the installer and ends the start
screen); (b) the mod updates itself (download, verify the Ed25519 signature of `SHA256SUMS`, stage beside, swap at the
next start: needs a verify routine and care with a loaded library on Windows); (c) a generic "update" source in the
fork's Mods page for any mod (`mod.json` gains an update address; the runtime has the downloader and the staging from
its own updater). The launcher's rule that a skipped required update means offline only becomes: the mod refuses to go
online when it knows it is older than the release the server asks for; the seat status has no such field today, so
this needs either a field or the GitHub check.

### 4.12 Coming from the launcher (existing players)
What a 1.6.x install has and where it must end up: `client.toml` (per-server names and PINs, hidden servers, beholder
address, notification switches, voice settings and mutes, Nextendo pid and name), `nextendo.dat`, `races/races.json`.
The launcher already mirrors server, name, PIN, consent, voice and camera into `mkwmp.ini` of the first player. The
rest is a one-time import. The thin installer is the natural place (C#, it has the readers and the tests): it writes
the remaining keys and copies the two files into the mod's data folder, once, when it installs the native-UI release.
The DPAPI blob stays readable by the mod because protection is per Windows user and the entropy string is kept.

### 4.13 Nextendo mode
The whole sign-in moves: PKCE, the loopback listener on `127.0.0.1` (any port is accepted by the provider), the system
browser, token exchange and rotation, `nex-token`, `network-config` (the CA goes to the data folder), `online-status`,
friends and presence polling, avatars. `nextendo.c` and `npln.c:515` ask the module in-process instead of
`GET /local/v1/nextendo/session`. Two points to settle: the backend is fixed for a game process (`config.h:57-58`),
so "play on Nextendo or MKWMP" is chosen in the start screen and shown disabled in game; and a browser sign-in from
Steam's Game Mode is untested (risk R5). The launcher is Nextendo-first since 1.5.0 (memory `mkwmp-nextendo`), so
this package cannot be left for "later" without a regression for most players: until it lands, the legacy path with
the launcher must stay the released one.

## 5. The mod's own in-game overlay: what goes, what stays

| Piece | Lines | With the runtime drawing our UI |
|---|---|---|
| `ingame/page.cpp` (list, Game pane, Lobby, player, Report modal, settings panes, Friends sidebar, keyboards, hint bar) | 3000 | redundant: the Game and settings panes are the runtime's overlay (phase 2); Lobby, player, Report, Friends become descriptors |
| `ingame/core.cpp` (ImGui context, font bake thread, pollers of `/toasts` and `/overlay/view`, action thread, triangles) | 838 | redundant |
| `ingame/model.h` (the launcher's view JSON), `settings.h` (API 6 replay) | 854 | redundant |
| `ingame/kit.*`, `fonts.c`, `cards.h`, `toasts_exact.cpp`, `toasts_basic.cpp`, `imconfig_mkwmp.h`, `third_party/imgui` | ~900 + ImGui | redundant (the kit lives in the fork now). A canvas needs no ImGui: a camera picture is one textured quad |
| `overlay.c`: the window overlay (`/overlay/open`, the RGBA frame), the overlay-host spawn of `mkwmp.exe --overlay-host`, `mkwmp-overlay.toml`, the pad shortcut watcher | ~900 | redundant: the runtime's own shortcut opens its overlay |
| `menu_redirect` (the mod holds the in-game menu, API 6) | - | must NOT be set in native mode: the runtime's overlay is the menu |
| `swkbdhook.c` -> `ingame_text_entry` (Room ID number pad, A-Z sheet) | 200 | the number pad is the runtime's (`plugin/README.md`); check that its text entry also takes letters before deleting the fallback |
| Toast *sources* (`ingame_toast` callers: hacks refusal, anticheat, renames; plus the launcher's friend toasts) | - | stay, as `MkwUiApi.toast` calls: `ingame_toast` becomes a three-line shim |
| `hacks.c`, `seat.c`, `seatd.c`, `friends.c`, `voice.c`, `camera.c`, `npln.c`, hooks | - | stay |
| `tests/test_ingame.cpp` (1442 lines) | - | goes with the code; its fixtures of lobby, friends and report data seed the new descriptor tests |

Order matters: nothing above is deleted while a released launcher still pins a runtime without the extension. The old
overlay stays behind the feature flag (section 6) until the fork release with the native UI is the only supported
runtime; then one work package (M10) removes about 6,000 lines and the vendored ImGui.

## 6. Implementation plan

### 6.1 The feature flag: three modes, chosen once at start

| Mode | When | Behaviour |
|---|---|---|
| launcher | `mkwmp.toml` names a launcher and it answers (`launcher_alive`) | exactly today's: the launcher holds the seat and decides the overlay. The mod registers no UI. Rule kept from `config.h:47-48` |
| native | no launcher, and `mkw_ui_get(api)` is not NULL (game) or `mkw_ui_init` was called (start screen) | the online core, descriptors, no `menu_redirect`, no ImGui, no overlay host spawn |
| direct | no launcher, no extension (fork 0.1.20-mkwmp, upstream) | today's direct mode: `seatd.c` with the account in `mkwmp.ini`, the old overlay only if a launcher exe is found |

`mkw_ui_get` is safe on an old runtime: it checks the table's size before reading `extension` (`mkw_ui.h:284-287`).
The mod's version gate (`backend_plugin.c:285-296`, exactly `0.1.20` or `0.1.20-mkwmp[.N]`) gains the native-UI
fork's version when that is cut.

### 6.2 Fork work packages (branch `native-ui` of anarqz/mkw-recomp)

| Id | Scope | Files | Depends on | Tests |
|---|---|---|---|---|
| F1 | Overlay host for mods: draw registered tabs in the in-game overlay, a mod's pages with `host = GAME`, registry toasts in game with the overlay closed | new `ui/shell/overlay_host.cpp`, `shell_modpage.cpp` (host from the caller), `plugin_overlay.cpp` seam | phase 2 (core overlay) | `tests/ui/shell` with the fake mod: golden of a tab, a toast over a game frame |
| F2 | Renderer gaps R-c, R-d, R-e: toast press, texture icons (round for avatars), dock count | `shell_view.cpp`, `shell_modpage.cpp`, `home.cpp`, kit toast | - | goldens |
| F3 | Version 1 additions before the first release: G4 `data_dir`, G3 `MKW_INPUT_NAME`, G6 `ask`, G2 `list_item2` with avatar and tone, G9 `progress`, G10 `open_url` / `clipboard_set`, G14 pages 32; `test_ui_registry.py` extended | `mkw_ui.h`, `ui_ext.c`, `registry.c/h`, `shell_modpage.cpp` | decision D1 | registry test, goldens |
| F4 | G1 welcome registration and G5 document | same, plus `ui/pages/setup*` | F3 | goldens of a mod's welcome step |

F3 and F4 are small each (the registry is one record type and a flat item array). F1 is the large one and is phase 2's
tail. The mod's work below does not wait for F1: every page can be built and tested in the start screen first.

### 6.3 Mod work packages (branch `native-ui` of mkwmp)

Sizes: S up to about 300 lines, M up to about 800, L more. Each package is one agent's job, ends with its tests green
in `build_plugin.py --test` and leaves the launcher and direct modes untouched.

| Id | Scope | Files | Depends on | Tests | Size |
|---|---|---|---|---|---|
| M0 | Scaffolding: vendor the fork's `mkw_plugin.h` and `mkw_ui.h`; mode choice; export `mkw_ui_init` (and its name in the version script of the Linux build); `online/core.c` (state, snapshot, worker, invalidate); `ui/ui.c` (registrations, removal at `on_close` / `on_fault`); a fake `MkwUiApi` and `MkwUiBuilder` for tests that records descriptors as text lines and injects events | `src/mkw_plugin.h`, `src/mkw_ui.h`, `backend_plugin.c`, `build_plugin.py`, new `src/online/core.[ch]`, `src/ui/ui.[ch]`, `tests/fake_ui.[ch]`, `tests/test_ui_core.c` | - | registers a page, builds it, an event comes back; old runtime (table without `extension`) picks direct mode | M |
| M1 | Account: register, use a PIN, restore, delete, per-server PINs, sign-out; `seatapi.c` gains `profile_get`, `privacy_get`, `privacy_put`, `ping`; Options > Profile | `online/account.[ch]`, `seatapi.[ch]`, `ui/page_profile.c`, `tests/fake_seat.py` (privacy, profile GET) | M0 | against `fake_seat.py`: each server error code to its text; descriptor snapshots | M |
| M2 | Servers: beholder client, cache, ping median, ranking, hidden list, typed address; Options > Servers and page `hidden-servers` | `online/servers.[ch]`, `ui/page_servers.c`, new `tests/fake_beholder.py` | M0 | port of the launcher's `ServerRanking` tests (order, window of 5, hidden, unreachable) | M |
| M3 | Welcome and privacy: page `welcome` (server, name, consent, PIN shown once), page `privacy`, the WARN home card while not set up | `ui/page_welcome.c`, `ui/page_privacy.c` | M1, M2; F4 for the real welcome hook | flow test over the fake builder: first run to "ready" | M |
| M4 | Friends on MKWMP servers: `friendsvc`, `friendwatch`, page `friends`, home DOCK + SIDEBAR + badge, Options > Notifications, toasts; `friends.c` reads the service | `online/friendsvc.[ch]`, `online/friendwatch.[ch]`, `ui/page_friends.c`, `friends.c`, `seatd.c` | M1 | port of the `FriendWatch` tests (baseline, 5 min, switches); long poll against `fake_seat.py` | M |
| M5 | `Online` tab shell and status: page `online` with entries Status, Friends, Current Lobby, Previous Races, Voice; seat and queue card and toast; hacks-lock card; no `menu_redirect` in native mode | `ui/page_online.c`, `hacks.c` (message hook), `backend_plugin.c`, `overlay.c` (skipped in native mode) | M0; F1 to see it in game | snapshots per seat state; `test_hacks` extended | S |
| M6 | Lobby, races, report: `lobby.c`, `races.c` (5 / 48 h), `report.c`; hooks call in-process; pages `player`, `races`, `race`, `report` | `online/lobby.[ch]`, `online/races.[ch]`, `online/report.[ch]`, `rosterhook.c`, `achook.c`, `ui/page_lobby.c`, `ui/page_races.c`, `ui/page_report.c` | M4 (presence token), G4 or its fallback | port of `RaceHistory` tests (prune on write, start, read; 48 h with an injected clock; v2 file read) and `Lobby` tests | L |
| M7 | Voice and camera: Options > Voice & Camera, device lists, muted players, camera test page (canvas); voice library test exports | `ui/page_voice.c`, `ui/page_camera_test.c`, `voice.c`, `camlib.c`, `native/voice/src/*` (new ABI), `native/voice/build.py` | M0 | `test_voice` with a fake library; canvas output checked as vertex counts | M |
| M8 | Nextendo: `plat_secret`, SHA-256 / random / base64url, PKCE with the loopback listener, token store and rotation, `nex-token`, `network-config`, `online-status`, friends, presence, blocked, players met, avatars (decode, cache with the launcher's limits), live count; `nextendo.c` asks in-process; Options > Nextendo, the Nextendo variant of `friends`, page `blocked` | `online/nextendo_auth.[ch]`, `online/nx_friends.[ch]`, `online/nx_avatars.[ch]`, `plat_secret_{win,posix}.c`, `plat.h`, `nextendo.c`, `config.c`, `ui/page_nextendo.c`, new `tests/fake_nextendo.py` | M0, M4 (page), F3 for avatars | PKCE vectors (RFC 7636), rotation with a crash between write and use, the fake provider end to end | L |
| M9 | Strings: the online prefixes of the launcher's 15 catalogs (friends, lobby, nextendo, servers, races, report, online, privacy, pin, the setup steps, parts of settings and core) into generated C tables; language from `MkwUiBuilder.language`, English when the runtime's language is not one of ours | `tools/i18n/mod_catalog.py`, generated `src/ui/strings_*.c`, `ui/strings.h` | grows with every page: start with M1, finish last | the launcher's `CatalogTests` rule in Python: same keys, same placeholders, nothing empty | M |
| M10 | Retire the old overlay: delete `src/ingame`, the window-overlay and host-spawn parts of `overlay.c`, `third_party/imgui`, `test_ingame.cpp`; `ingame_toast` becomes the registry toast | as listed in section 5 | F1 released and the old runtimes no longer supported | the whole suite | S (deletion) |
| M11 | Update detection and the hand-over to the installer | `online/update.[ch]`, `ui/page_about.c` | decision D2 | fake release list | S |

Installer (launcher repo, phase 4, outside this plan but its seam is here): I1 the thin installer (first install of
dump, fork runtime and mod; updates of both); I2 the one-time import of section 4.12; I3 it stops writing
`mkwmp.toml` with a `launcher` key, which is what switches the mod to native mode.

Suggested order: M0, then M1 + M2 + M9 in parallel, M3, M4, then M5 + M6 + M7 in parallel, M8 alongside from M0 on
(it is the longest and the one most players need), M11, and M10 last. F3 should land before M1 is finished so the
pages are written once.

### 6.4 Keeping the current release working
- Until M8 and F1 are done and a fork release carries the native UI, the released product stays launcher 1.6.x with
  the fork 0.1.20-mkwmp: mode "launcher", no code path of it is edited except the three seams (mode choice in
  `backend_plugin.c`, `friends.c` reading the service, the hooks' targets), each behind the mode.
- The mod built from this branch must still pass every existing test in launcher and direct mode; CI
  (`probe-linux.yml`) runs the old and the new suites.
- The winmm proxy build (`build.py`) links none of the new files, as it links none of `seatapi.c` today.

### 6.5 Risks

| Id | Risk | Mitigation |
|---|---|---|
| R1 | Two UI code paths in the mod for months (old overlay, new descriptors) | the old one is frozen: fixes only; M10 deletes it in one step |
| R2 | The start-screen process: the mod's core has always assumed the plugin API (logging through `rt_log`, `g_rt`) | `online/` and `ui/` take a small host struct (log, settings, data dir) and include no runtime header; a test builds them alone |
| R3 | Windows keeps the start screen's process, with the mod's library loaded, for the whole game | every thread joins in `on_close`; a test starts and closes the core 100 times and counts threads |
| R4 | A fault in a build callback removes every registration of the mod until the next start (`mkw_ui.h:26-30`), and online play would then have no UI while still running | builds only read a snapshot and format text; no parsing, no I/O, no allocation by size from the network inside a build; `on_fault` logs and, in game, leaves the seat cleanly |
| R5 | Browser sign-in for Nextendo from Steam's Game Mode or full screen | test early on the device; fall back to showing the address and a code to type on another device if the provider allows; else say "sign in from the desktop once" |
| R6 | Loading the voice and camera libraries into the start screen (audio stack, camera permission prompts, crash exposure) | load only while the Voice page shows; device lists cached in `mkwmp.ini` so the page works without loading; tests only on request |
| R7 | PIN and tokens readable by any mod: every plugin runs in the same process and `mod-settings` is a plain folder | no worse than today; state it in the plugin warning's spirit; do not put the Nextendo token in `mkwmp.ini` |
| R8 | Limits of the registry (512 descriptors, 64 KiB of text, 4 toasts at once, 8 home items) | lists are cut with "and N more"; friends are at most 100 + 50 + 50; one Friends chip, not one per friend |
| R9 | Blocking HTTP on few threads: a slow server stalls friends while a report is sent | one request queue with a per-request timeout (10 s as today), the long poll on its own thread, pings on short-lived threads |
| R10 | Rate limits now hit from two processes and from every player without a launcher's pacing (120 friends reads a minute per token, 30 presence sign-ins a minute per IP, 5 registrations an hour) | one sign-in per process start, the server's `nextPollMs` and `Retry-After` always honoured, no retry loops without back-off |
| R11 | Privacy text over the build budget, or a server with none | chunking with paging; "this server has no policy" as the launcher's `PrivacyNone` |
| R12 | Players with a launcher-era install lose data if the import is skipped | I2 before the first native release; the mod also accepts what the launcher already mirrors into `mkwmp.ini` |
| R13 | Linux has no installer: nothing updates the mod there | decision D2; "Windows first" (memory) allows a manual update on Linux for a while |
| R14 | Contract drift found while reading: registrations are 5 an hour in code and 3 in SEAT_API.md, the 60-a-minute poll limit and `DELETE /profiles/{name}` are missing from its tables, ARCHITECTURE.md still describes the old Rust launcher | fix the documents when LAUNCHER_API.md is rewritten for the mod-only world (it loses most of its routes) |

## 7. Open decisions, each with a recommendation

| Id | Question | Recommendation |
|---|---|---|
| D1 | Close the header's gaps inside version 1 now (F3, F4), or ship version 1 as it is and grow later? | Now. Nothing has shipped; `data_dir`, `ask`, avatars in lists, the name character set and the welcome hook are needed by the first page set, and adding them later means two code paths in the mod |
| D2 | Who updates the mod once the launcher is thin? | Windows: the thin installer updates fork and mod; the mod only detects and offers "Update" (starts the installer). Later, for Linux and for every mod: a generic update source in the fork's Mods page. No self-updating code inside the mod |
| D3 | Where does the PIN live? | Stay in `mkwmp.ini`, plain, per player profile (as today). Protect only the Nextendo refresh token (DPAPI on Windows, a 0600 file on Linux) |
| D4 | Seat mode "start" (queue before the game opens)? | Drop it. The seat is taken at Online Play; the queue shows as a toast replaced in place and in the `Online` tab |
| D5 | Friends as a page, or the launcher's panel over any page with Y / RB? | A page for the first version (dock icon, top chip, tab entry); ask the fork for a panel layout (G8) only if it is missed in use |
| D6 | Is a required update still forced (offline only until updated)? | Yes for going online, never for playing offline: the mod refuses Online Play when it knows it is too old; needs a minimum-version field in the seat status (a small server change) rather than a GitHub lookup from the game |
| D7 | Nextendo in the first native release, or MKWMP servers first? | In the first release. The launcher has been Nextendo-first since 1.5.0; a native release without it would take online play away from most players. Start M8 early |
| D8 | Mic and output tests: port, or drop? | Keep, as new exports of the voice library (it owns the devices on both systems); the camera test through the canvas. Drop the launcher's winmm code |
| D9 | Who imports the launcher-era data (hidden servers, per-server PINs, races, the Nextendo token)? | The thin installer, once, at the upgrade (it has the readers and tests). The mod reads only its own formats |
| D10 | The top bar's row of friends' avatars and the home status line's server text (rows 6 and 11)? | Do not rebuild them. One Friends chip with the online count and the home card's subtitle carry the same facts within the registry's limits |
| D11 | Change server or network (Nextendo / MKWMP) while a game runs? | No: chosen in the start screen, shown disabled in game with one line of why (the game cannot change networks while it runs) |
| D12 | When does the old in-game overlay code go (M10)? | With the first mkwmp release whose only supported runtime is the native-UI fork; not before |

## 8. Decisions (user, 2026-11-29)

Asked one by one: D2, D3, D4, D5, D6, D7. The others take the recommendation above.

- **D1:** close the header gaps in version 1 now (F3, F4).
- **D2 (changed from the recommendation):** the mod brings its own updater: an executable on Windows, a shell script
  on Linux, shipped inside the mod's folder. The mod detects a new version and offers "Update". The updater runs
  outside the game process, swaps the mod's files and the fork's files when a new pinned runtime is needed, then starts
  the game again. The thin WPF installer keeps first install and the one-time import of launcher-era data (D9), not
  updates. M11 grows into "update detection + the mod's updater".
- **D3:** the PIN stays plain in `mkwmp.ini` per player profile; only the Nextendo refresh token is protected.
- **D4:** seat mode "start" is dropped; the seat is taken at Online Play.
- **D5:** Friends is a page first (dock icon, chip with the online count, Online tab entry).
- **D6:** a required update is forced for going online only, never for offline play; the seat status gains a
  minimum-version field (server change).
- **D7:** Nextendo is in the first native release; M8 starts early.
- **D8–D12:** as recommended.
### 8.1 What M11 needs outside the mod (written with the mod's side, 2026-11-29)

The mod's side of D2 and D6 is in `native/probe/src/online/update.[ch]`, `src/ui/page_about.[ch]` and
`src/updater/` (the updater: `updater.c` for Windows, `mkwmp-updater.sh` for Linux). Three things are not the mod's:

- **Seat server (D6), `rust/`: `GET /seat/v1/status` gains `minModVersion`.** A string, a semantic version
  (`"2.0.0"`, `"2.1.0-rc.1"`), from a new setting `[seats] min_mod_version`; the field is left out when the setting
  is unset (the default: no minimum). The mod reads exactly that name (`update_seat_status`): a mod whose own version
  is older refuses Online Play on that server with a text that names both versions, and plays offline as before; a
  missing or unreadable field asks for nothing; a development build (a version that is no release's) is never
  refused. It is advice to an honest client, not enforcement: a server that must keep old mods out has to refuse
  them itself, which needs the mod's version in `POST /seat/v1/sessions` (a second, optional field `modVersion` and
  `426 UPDATE_REQUIRED`; not done on either side). SEAT_API.md's row for the status needs the field.
- **The sign-in in the game, `seatd.c`: one call before a seat is taken**, `update_online_gate(base, why, cap)`
  (it asks the server's status and answers 1 with the words for the player when the mod is too old), next to the
  hacks refusal; and `update_set_quit(api->quit)` in `backend_plugin.c` so "Update and restart" closes the game by
  itself (without it the page tells the player to close it; the updater waits either way).
- **The release (`tools/release/`): one more asset, `mkwmp-mod-<version>.zip`, listed in the signed `SHA256SUMS`.**
  It is `build_plugin.py --package`'s zip under that name (today the mod's zip exists only inside the launcher's
  zip). The updater takes nothing else from a release: the list, its signature, that zip. A release without it is
  shown as "out" but not offered for installing. When a mod version needs another mkw-recomp, `native/probe/
  runtime.pin` goes into the package (`key=value` lines: `version`, `repo`, `tag`, `game_id`, and per build
  `windows-x64.asset`, `.sha256`, `.exe_sha256`, the same for `windows-x64-noavx2` and `linux-x64`); it is covered by
  the zip's signed hash, and names the fork's release asset and hashes as `RecompRuntime.cs` does for the launcher.
