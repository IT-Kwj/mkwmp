# Contract: the launcher's local API (`/local/v1`)

The game patch (probe, `winmm.dll`) asks the launcher for a seat. Owners:

- launcher side: `rust/client` (`src/local.rs`, `src/seat.rs`), MACBOOK-MKWMP;
- probe side: `native/probe`, WINDOWS-MKWMP.

## mkwmp.toml (written by the launcher into the game folder)

    server = "<lobby host:port>"        # from GET /seat/v1/status lobbyEndpoint; a hostname is fine
    name = "<username>"
    launcher = "127.0.0.1:47820"        # client.toml local_port
    launcher_token = "<64 hex>"         # random per launcher start
    ticket = "mkw1..."                  # seat = "start" only, once seated
    voice_port = 8907                   # seat status voicePort: the voice relay on the lobby host (0 = off)
    slot = 2                            # loopback testing only
    launcher_exe = "C:/.../mkwmp.exe"   # the launcher's executable, forward slashes: the mod starts it as its
                                        # overlay host when no launcher runs ("The overlay host" below)

The file is replaced atomically, and rewritten when the ticket or token changes. The probe is dormant until the game's first network request (Online Play).

## POST /local/v1/seat

Send `Authorization: Bearer <launcher_token>` with no body. The listener is bound to 127.0.0.1 only. The call is idempotent: the first call joins the seat server, and later calls return the current state.

| Answer | Meaning |
| --- | --- |
| `200 {"state":"seated","ticket","lobby","name","room"}` | Use `ticket` as the account token. `lobby` overrides `server`. `room` is below. |
| `200 {"state":"queued","position","seatsTotal"}` | Poll every 2 s and show the position. |
| `409 {"state":"refused","message"}` | Show the message. Retrying won't help; the player fixes `client.toml` (name taken, invalid), or nothing can be fixed: a banned profile or address gets the server's own message, "This profile is banned from MKWMP servers." (SEAT_API.md §2d: `403 BANNED`; no reason, address or date is shown). |
| `503 {"state":"unavailable","message"}` | The seat server is unreachable; stay offline. |
| `401` | Wrong or missing token: re-read mkwmp.toml once. |
| connection refused | The launcher isn't running; stay offline. |

**`room`** (launcher 1.4.0): the lobby room the seat is in, as the seat server's `View.room` gives it (SEAT_API.md §2),
or `null` when there is none (no room, the lobby has not said, its report is older than 60 s, or a seat server older
than rooms). Shape: `{"lobby":"<lobby uuid>","ussid":12,"ussids":[3,12,16],"at":<ms since 1970>}`. `ussids` is
ascending, so `ussids[0]` is the mesh host; `at` is when the lobby reported the room. The launcher refreshes it with
its seat heartbeat (20 s), so it can lag the game by that much. The mod uses it only for its crash records (`room:`
line: lobby, ussid, host = `ussid == ussids[0]`, players = the count, `age_ms` = crash time minus `at`). A launcher
older than 1.4.0 leaves the key out: read absent as `null`.

**Keepalive.** Each POST also keeps the seat. While online, the probe POSTs at least every 20 s.

**Seat release:**
- `seat = "online"`: after 90 s without a POST. The next POST rejoins.
- Both modes: on game exit (when the launcher started the game), or Ctrl-C.
- Otherwise: the seat server's 60 s heartbeat timeout.

**Seat modes** (`client.toml` `seat`):
- `"start"` (default in 0.0.1-rc.1): joins when the launcher starts, and also writes `ticket` into mkwmp.toml.
- `"online"`: joins on the first POST.

**Rejoining.** After a seat-server restart, the launcher rejoins on its own. A renewed or re-issued ticket shows up on the next POST, so re-POST after a lobby auth error.

## GET /local/v1/friends

Same `Authorization: Bearer <launcher_token>` as `/seat`. The probe polls it (at most every 15 s while online) and fills `nn::friends::GetFriendList` with the names, so the game shows the lobby's `SubscribeFriendUsers` entries.

| Status | Body | Meaning |
|---|---|---|
| 200 | `{"friends":[{"name":"Bia","online":true}, ...]}` | Every accepted friend (stored on the server): playing, then online, then offline, each by name. At most 100 entries; never the caller. The game reads its system list once per sign-in, so offline friends are included; the lobby's presence says who is online in the game. `online` = the friend's launcher or game is running. |
| 401 | `{"state":"unauthorized"}` | Wrong or missing token. |
| 503 | `{"state":"unavailable","message"}` | PLAY not pressed yet. |
| 503 | `{"state":"loading","message"}` | The launcher's first friends fetch has not landed within 3 s (an empty list would hide every friend for the whole game session). Retry. |

Served from the launcher's friends cache, which the launcher keeps current with the seat server's friends long-poll (`GET /seat/v1/friends`). Account ids follow the lobby's rule: user id = uuid5(NAMESPACE_URL, "mkwmp-user/" + lower(name)); account id = its first 8 bytes big-endian, top bit cleared, 0 → 1.

## Voice chat: GET /local/v1/voice, POST /local/v1/voice/devices, POST /local/v1/voice/mute

Same bearer. Specified in docs/contracts/VOICE_API.md §4; work without PLAY. `GET` answers
`{"enabled","input","output","inputGain","outputGain","mutes":[{"account","name"}]}` (gains 1-100,
account a u64 in decimal); the two POSTs answer `204`, `400` for a malformed body. Limits: GET burst
10 then 2/s; the POSTs share a bucket, burst 20 then 2/s. Saved in client.toml `[voice]`; the
launcher keeps at most 64 devices per list and 500 mutes.

## The overlay: POST /local/v1/overlay/open, GET /local/v1/overlay/state

Same bearer. The MKWMP mod inside the game asks the launcher to come over the game (the Guide
button, Select+Start, Select held for a second, Shift+Tab) and waits to be told "back to the
game". Design and what each side does: launcher/docs/OVERLAY.md. Both work without PLAY.

`GET /local/v1/overlay/state[?wait=S&seq=N]`

| Status | Body | Meaning |
|---|---|---|
| 200 | `{"open":false,"seq":0,"enabled":true}` | Closed. `enabled`: the launcher can show itself over a game now; while `false` the mod leaves every button to the game and mkw-recomp. `seq` goes up at every change of `open`. |
| 200 | `{"open":true,"seq":5,"enabled":true}` | The overlay is up: the mod keeps the game's pad idle and holds the game as behind a console's HOME menu (plugin API 4 `focus_set`: out of focus, silent, suspended unless the game uses the network). |
| 200 | `{"open":false,"seq":6,"enabled":true,"action":"resume"}` | The player left the overlay (`action`, after a close): `"resume"` = back to the game; `"menu"` = also open mkw-recomp's own menu (plugin API 4 `menu_open`; otherwise as `"resume"`); `"quit"` = "Quit Game": the mod ends the game through the runtime (plugin API 4 `quit`: the mods' goodbyes, the seat given back, the saves finished). A mod or runtime without that entry treats it as `"resume"` and the launcher closes the game's window. |
| 200 | `{"open":false,"seq":0,"enabled":true,"shortcut":"select_hold"}` | Additive, in any 200 answer here and of `open`: the player's overlay shortcut (launcher Settings › Game), one of `guide_or_select_start` (the default, then left out), `guide`, `select_start`, `select_hold`, `start_hold`, `l3_r3`, `lb_rb_start`, `select_lb`, `select_rb`. The mod's pad filter uses it from its next read (launcher/docs/OVERLAY.md §2.1); a name it does not know, or none, is the default. |
| 400 | `{"state":"invalid","message"}` | `wait` or `seq` is not a number. |
| 401 | `{"state":"unauthorized"}` | Wrong or missing token. |

Without `wait` it answers at once: the mod asks every 10 s (every 3 s while there is no answer)
to know whether there is an overlay at all; a launcher older than this answers 404, and the mod
then takes no button. With `wait=S&seq=N` (S at most 25) the answer is held until the state is
no longer N, or S seconds passed (then the same state again): the mod's wait while the overlay
is up (`wait=2`), repeated. Three failed polls in a row and the mod gives the game back by
itself.

`POST /local/v1/overlay/open?by=<guide|chord|hold|keys>&pid=<game pid>[&menu=1][&quit=1][&w=<W>&h=<H>&format=rgba]`

`menu=1`: this game opens mkw-recomp's own menu when the close says `"action":"menu"` (plugin
API 4). Only then does the launcher offer "mkw-recomp menu" in the overlay; without it (plugin
API 3, an older mod) it never answers `"menu"`.

`quit=1`: this game ends itself when the close says `"action":"quit"` (the runtime has the
`quit` entry). The launcher then waits 8 s for the process to end before it sends WM_CLOSE to
the game's window; without `quit=1` it sends WM_CLOSE at once. Either way, a game that still
runs 5 s after the WM_CLOSE is offered to the player for a forced end (the process tree).

The body is the game's picture when the request has one: `W*H*4` bytes, RGBA8, rows top to
bottom, no padding, at most 1920 x 1080 and at least 16 x 16 (the mod sends at most 1280 x 720,
3.7 MB); `Content-Type: application/octet-stream`. No picture: no body and no `w`/`h`/`format`
(plugin API 3, a minimised window). A body over 256 KiB is read only when the token is right
(else `413` and the connection is closed). An all-black picture counts as none.

Before it sends, the game process calls `AllowSetForegroundWindow(ASFW_ANY)` so the launcher may
take the foreground on Windows.

| Status | Body | Meaning |
|---|---|---|
| 200 | `{"open":true,"seq":5,"enabled":true}` | Opening. Sent again while it is open (the game took the focus back and the player pressed again) the launcher comes to the front again; `seq` is unchanged and a picture, if any, replaces the thumbnail. |
| 400 | `{"state":"invalid","message"}` | `by` missing or unknown; `pid` not a number; a body that is not `format=rgba` with a matching `w` and `h`. |
| 401 | `{"state":"unauthorized"}` | Wrong or missing token. |
| 409 | `{"open":false,"seq":N,"enabled":false}` | Not now (setup, an update being applied, no window to show). The mod gives the button back: mkw-recomp's own menu opens where the mod can ask for it. |
| 413 | | A body over the limit. |

Closing is the launcher's: its shell calls `OverlayBridge.ReturnToGame()` (or
`ReturnToGame(OverlayReturn.Menu)` / `ReturnToGame(OverlayReturn.Quit)`), the waiting
`GET .../state` answers `open:false`, and the game runs again and reads the pad once every
button is up (after `"quit"` it ends instead).
There is no `POST /local/v1/overlay/close`: the game is an HTTP client only, and a second
trigger while the overlay is up means "come to the front again", never "close".

Limits: `open` burst 10 then 2/s; `state` burst 20 then 2/s.

## The overlay host: mkwmp-overlay.toml, launcher.json, POST /local/v1/instance/show, POST /local/v1/instance/host

For a game no launcher started (the mod alone, with its own account). The mod starts the
launcher at game start as `mkwmp.exe --overlay-host --parent-pid <game pid> --session
"<mod folder>/mkwmp-overlay.toml"`. In that mode the launcher shows no window and takes no seat,
answers `/local/v1/overlay/...` only, and exits when the game does. Ready is the session file,
which it writes once its local API is up and deletes when it leaves:

```toml
launcher = "127.0.0.1:47820"
launcher_token = "3f1c9a..."
```

The mod reads it as it reads mkwmp.toml's two keys, and is armed by the first
`GET /local/v1/overlay/state` that answers 200 with `enabled:true`. Not started when mkwmp.toml
names a launcher that answers (that launcher started the game and is the overlay).

Where the mod finds the executable, first hit wins: the mod's setting `launcher_path`;
`launcher_exe = "C:/.../mkwmp.exe"` in mkwmp.toml (forward slashes; written by the
launcher beside `launcher`); `"exe"` of `%LOCALAPPDATA%\mkwmp\launcher.json`;
`mkwmp.exe` in the mod's folder. The mod's setting `overlay = 0` turns the overlay off.

`%LOCALAPPDATA%\mkwmp\launcher.json`, written by the launcher at every start:
`{"exe":"C:/.../mkwmp.exe","pid":1234,"port":47820,"token":"3f1c9a..."}`. One launcher
per user (named mutex `Local\mkwmp-launcher`): a second one reads the record and hands its
request to the first, same bearer, then exits.

| Request | Answer | Meaning |
|---|---|---|
| `POST /local/v1/instance/show` | 204 | The player started the launcher while one runs (perhaps as a host without a window): show the window. A host becomes the ordinary launcher and stays when the game ends. |
| `POST /local/v1/instance/host?pid=<game pid>&session=<file>` | 204 | A mod asked for a host while a launcher already runs: that one writes the session file and stands by for the game. |
| | 400 `{"state":"invalid","message"}` | No `pid`, or `session` is not a file named `mkwmp-overlay.toml` in an existing folder. |
| | 409 `{"state":"refused","message"}` | The game is not running, or the file cannot be written. |

Limit: burst 5 then 1/s for the two together.

## The current lobby: POST /local/v1/roster

Who is in the game's online lobby **now**, by the id the **server** gave them, next to the name their game shows.
Research: research/docs/LOBBY-ROSTER-1.8.0.md (the game's member tree). Games 1.8.0 and 1.9.0 only; both backends (MKWMP,
Nextendo). Same `Authorization: Bearer <launcher_token>`; JSON body; answers 204 (taken), 400 `{"state":"invalid"}`,
401. Limit: burst 10 then 1/s. The request is unchanged since 1.5.4 (the mod needs no change for it).

    {"event":"change"|"match"|"left",
     "match":"<referee key, \"%u_%d_%d_%d_%x\">"|null,     // "match" only: the key of the match that starts
     "members":[{"ussid":12,"uid":"<__us.uid, max 1024 bytes>","name":"<PlayerStatic.name, UTF-8, max 64 bytes>",
                 "local":true|false,"lid":0,"sid":"<p2p_sid, 16 hex>"|null}, ...]}  // st == 2 nodes, at most 32

- **When the mod sends it.** `change`: the set of `{ussid, uid, name}` differs from the last one sent (a member
  joined, left, or renamed); at most once a second, the latest set wins. `match`: once per match, at the referee
  request (members complete). `left`: the player left online (members `[]`). Nothing while offline.
- **Trust.** `uid` comes from the server-written `__us` document: the id to identify a player by. `name`, `sid`
  and `lid` are what that member's own game wrote (`PlayerStatic`): shown, never trusted. A row without a `uid` is
  dropped by the launcher; a name loses what cannot be shown (control characters, direction marks).
- **What the launcher holds, in memory only** (`Mkwmp.Core/Lobby.cs`, `CurrentLobby`): the members of the last
  roster (this PC's player first), and for this online session (from the first roster to `left`, the game's end, or
  a roster on another network) each distinct name seen under a `uid`, with when it was first seen: a member with more
  than one is flagged as renamed. `left` forgets all of it. The lobby itself is **not written to disk**, logged
  (only counts) or sent to any server; the player shares it by copying a report, or on an MKWMP server by opening
  Report Abuse filled in. It is shown by the launcher's Current Lobby page and, in the game, by the overlay page's
  Lobby pane (below).
- **What the launcher keeps: "Previous Races", the last 5 races for 48 hours** (`Mkwmp.Core/RaceHistory.cs`). Each
  `match` is one race: when it started, the network (Nextendo, or the MKWMP server's host), the referee key, and per
  member of the lobby at that moment the `uid`, the name shown, `local`, and every name that `uid` showed in that
  online session (with when each was first seen). The same key said twice is one race. One file, `races\races.json`
  beside client.toml (`{"v":2,"races":[{"id","time","network","server","key","players":[{"uid","name","local",
  "names":[{"name","first"}]}]}]}`), holding **at most the 5 newest races, none older than 48 hours**: the rule is
  applied when a race is written, at start, whenever the history is read, and when the oldest race turns 48 hours
  old while the launcher runs. What is read back is checked again (caps, ids, names, times; a race "in the future"
  is dropped), and a file that is not one is deleted. At start, the 1.5.4 history (a `lobby-*.json` per session,
  30 days) is read, its matches held to the same rule and moved into `races.json`, and the old files are deleted
  with anything else in `races\` (a folder that is a link is only unlinked). **Local only**: never in a bug report,
  a log line (counts only), a crash record or anything sent to a server; the player chooses to share one player's
  report (Previous Races › player › Copy Report) and can clear the history.
- The mod logs neither uids nor names (logs go into bug reports): only counts.

## Cheat checks: POST /local/v1/race/flag

The mod watches every player of an online race (games 1.8.0 and 1.9.0 only; research/docs/ANTICHEAT-ITEMS-SPEED-1.8.0.md): the
items each one uses (the game's own `Vehicle_ItemUse` event, every kart) and how fast each kart moves (its positions,
after each kart controller's update). It only reads the game's memory. When a player does what the game's own data
makes impossible it says so at once, so the others can report them. Mod: `native/probe/src/anticheat.c` (the rules,
`tests/test_anticheat.c`), `achook.c` (the hooks, who a race player is, the sending). Launcher: `Launcher.Cheat.cs`,
`Lobby.cs` (`CurrentLobby.Flag`). Same `Authorization: Bearer <launcher_token>`; JSON body; answers 204 (taken, whether
or not anything came of it), 400 `{"state":"invalid"}`, 401. Limit: burst 20 then 2/s. Additive: a launcher without
the route answers 404, and after three 404s the mod sends no more that session (the flags stay in mkwmp.log).

    {"uid":"<__us.uid of the member, max 1024 bytes>","name":"<PlayerStatic.name, max 64 bytes>",
     "rule":"I3",                 // a letter I / S / T and a digit: the rule (below)
     "level":"high"|"low",
     "item":6,"itemName":"Lightning",   // item rules: game::ItemSlotType and its English name; 0 / "" otherwise
     "count":4,"limit":3,"seconds":90,  // what was counted against what the game allows, over that span (0: the race)
     "speed":1.20,"bound":1.03,         // speed rules: units/frame seen and the bound (0 otherwise)
     "frame":1200,                      // race frame (60 a second)
     "detail":"used 4 Lightning within 90 s; the game allows 3",   // English, for the log and Copy Report
     "race":"<referee key of the match>"|"local-<n>"}               // the race it happened in

- **Who.** The mod names a race player by the lobby member it is: the player table entry's net index -> the net
  table's aid -> the Pia station with that aid -> the member whose `p2p_sid` / `p2p_lid` it is (the same join as the
  game's pause-menu player list). A CPU, a player with no station, and **this PC's own player are never sent**.
- **Levels.** `high`: impossible by the game's own data. `low`: suspicious, or a rule whose decoding is not proven
  live yet. Each rule fires at most once per player, level and race.
- **Rules** (thresholds in `anticheat.h`; V = read in the game's code, D = read in its data):

  | Rule | What | Level |
  |---|---|---|
  | I3 | One player used more than 3 Lightning within 5100 frames (D: at most 3 exist at a time, none is handed out for 5400 frames after a use; uses of one player closer than 60 frames count once). Race modes only (not battle) | high |
  | I3 | The race saw more than 3 Lightning within that span; 2 Spiny Shells within 5000 frames, 2 Bloopers within 1700, 2 Kameks within 2600 (D: one at a time) | low |
  | I5 | A Lightning more than 900 frames before its 2700-frame gate (D), in a race this PC's kart was in from its start | high |
  | I5 | Any gated kind (D: 1500 / 1800 / 2100 / 2700 frames) more than 300 frames before its gate | low |
  | I1, I2, I4, I6 | More uses than obtains give; 3 single items within 60 frames or more than 12 within 600; more than 40 single items in a race; a kind the leader cannot get (I1 and I6 need the obtains and the rank, which the mod does not read yet) | low |
  | S1 | Faster than 1.5 units/frame (2.35 x the 150cc base, above every legitimate product) for 300 frames, or more than 60 of 120 frames moving over 3.0 a frame (V: the game's clamp on a remote kart's velocity) | high |
  | S2 | Faster than the class bound 0.83 / 0.93 / 1.03 units/frame (50 / 100 / 150cc: the base 1/1.57 (V) x 1.62, the best stat x star x the boost table's 1.2 x a 10 % margin) for 300 frames in a row, or 900 in all | high (120 frames: low) |
  | S0, S3, S4, S5, T1 | Over the kart's own top speed; a boost state out of range or always on; fast with no boost at all; a star / the x1.05 state too long, more than 3 Bullet Bills at once; 5 position jumps of 30 or more outside respawns | low |

  Speeds are the horizontal distance over 60 kart updates, divided by the larger of the updates and the wall time (a
  slow PC draws a remote kart in wall time); windows with a respawn (actor state 7..11), Bullet Bill (the item or a
  course cannon), gliding or a position jump, and the 30 frames after one, are not judged. The speed `high`s need the
  units confirmed (this PC's own kart moves by its velocity each update) and turn `low` for a race in which this PC's
  own kart went over the class bound.
- **What the launcher does** (in memory only, with the current lobby): a `high` flag is a warning toast at once (the
  game draws it, top right), once per player, rule and race: the player's name over "Suspicious behavior: <the facts in plain words>"
  (no call to action); the player is marked in Current Lobby ("Suspicious
  behavior" on their row, the flags on their page) and Copy Report's text lists the flags (English detail, time, rule).
  A `low` flag is logged as a count; only with Settings › Support › Debug mode on is it shown the same way (an info
  toast "<name>: something unusual (Debug mode)"). The flags are forgotten with the online session (`left`, the game's
  end). **Nothing is written to disk**; the launcher's log and the mod's log get rules, race player indexes and counts,
  never an id or a name.
- **Debug mode** (`MKWMP_TRACE_EDGES=1`) adds to mkwmp.log every item use (`anticheat: item p3 kind 6 (Lightning) at
  race frame 2850`), a line per kart every 10 s (position, velocity, top speed, cc, boost level / frames, star, flags),
  the item owner's events, and at each race's end one `anticheat: trace p3 ...` line per player (item uses with their
  frames, speed percentiles, boost and exclusion counts, the rules raised).

## In-game toasts (v1): GET /local/v1/toasts, POST /local/v1/toasts/{id}/action

Ported from Infinity's v4 overlay: **the game draws, the launcher decides.** The launcher's toasts (a friend is
online, a request, an answer to something the player did, a warning) are drawn by the MKWMP mod **inside the game's
own frame, at the top right**, while the game keeps running, focused and full screen; no window is put over it. The
launcher decides everything (which toasts, their order, their times, their words, the colours); the mod only draws
what it is told. Launcher: `Mkwmp.Core/Overlay/ToastBridge.cs`, `Mkwmp.App/Overlay/InGameToasts.cs`. Same bearer as
every route; both routes are additive (a launcher without them answers 404, and the mod then draws nothing).

`GET /local/v1/toasts[?wait=S&seq=N]`

What the launcher's ToastHost shows now, in its order (oldest first, at most four). Empty while the launcher's own
window is visible (it shows them itself) and when no toast is up.

- Without `wait`, or when `seq` is not the current one: the answer at once.
- With `wait=S` (seconds, at most 25) and `seq=N` equal to the current one: held until what is shown changes, or `S`
  seconds, whichever comes first; then the answer.
- `seq` moves on at every change of the list, its texts, its times or the colours. Nothing else wakes the poll.
- Limit: burst 20 then 5/s. The mod asks with `wait=10` in a loop, never more than ten times a second.
- 400 `{"state":"invalid","message"}`: `wait` or `seq` is not a number. 401 `{"state":"unauthorized"}`.

```json
{
  "v": 1,                                // the version of this answer's shape
  "seq": 12,
  "toasts": [
    {
      "id": "t7",                        // "t<n>": once per launcher run
      "kind": "friend",                  // info | success | warning | error | friend
      "title": "Luna is racing online now",
      "body": "Nextendo Network",        // may be ""
      "icon": "play",                    // info | check | warning | error | user | play | userPlus (Themes/Icons.xaml)
      "expiresInMs": 4200,               // it starts to fade then (counted from this answer's arrival)
      "stayMs": 5000                     // its whole time: 5 s news, 6 s warnings and answers, 8 s errors
    }
  ],
  "suppress": [],                        // reserved (Infinity: keys a hold-to-accept toast keeps from the game); always []
  "palette": {                           // the player's theme, #AARRGGBB, by role
    "toast": "#FF4E4E55", "rule": "#FF5E5E64", "accent": "#FF5CB8FF", "good": "#FF3DD27A", "warn": "#FFFFB933",
    "bad": "#FFFF6B61", "text": "#FFF3F3F3", "textMuted": "#FFB1B1B6", "track": "#FF646469", "glyph": "#FFF3F3F3",
    "onGlyph": "#FF2A2A2D", "onAccent": "#FF0F1A26", "surface": "#FF434349"
  }
}
```

(The comments are this document's; the answer is plain JSON on one line.) Every text is plain UTF-8: only `\"`, `\\`
and a control character (`\u00XX`) are escaped, so a name with an emoji arrives as the emoji. The mod:

- counts each toast down from the answer's arrival and fades it out at `expiresInMs` (220 ms; gone at 260 ms);
- slides new cards in (240 ms from 120 units to the right, with a 200 ms fade in) and takes out those the launcher
  no longer lists the same way; a card that stays keeps its place;
- draws in the launcher's stage units (a 640-wide column, 48 from the right edge, from 40 down, 14 between cards,
  corner radius 18; 1080 units high) scaled to the frame's height. A card: `palette.toast` with a 1.5-unit
  `palette.rule` outline (`palette.bad` for `error`), a 68-unit disc tinted by kind at 13 % (`accent` for info and
  friend, `good` success, `warn` warning, `bad` error) with the icon in that colour, the title (bold, 28 units,
  `palette.text`, wrapped) and the body (24 units, `palette.textMuted`, wrapped; none when ""); padding 24 x 20,
  20 between the disc and the text. This is the card of the launcher's `Controls/ToastHost.xaml`;
- ignores keys it does not know, keeps a default for a missing one, and draws at most 12 toasts; no sound;
- after three failed polls drops what it holds (the cards fade). Back-off: 404 / 401: 30 s, 429: 1 s, else 2 s.

**Which side shows the toasts.** The mod's polls are the signal that the game draws them: while the mod is waiting
in a poll, or asked within the last 15 s (`ToastBridge.GameDraws`), the launcher shows nothing over the game. When no
poll came for 15 s (no mod, a mod without this), the launcher's fallback shows them: a small window at the top right
of the game's monitor, borderless, transparent, topmost, click-through and never activated (`WS_EX_NOACTIVATE |
WS_EX_TOOLWINDOW | WS_EX_TRANSPARENT | WS_EX_LAYERED`, shown without activation). Windows only (off under
Wine/Proton unless `MKWMP_INGAME_TOASTS=1`); an exclusive full-screen game draws over it. While the launcher is behind
a running game its news goes to these toasts, not to the system's notifications.

**A launcher without a window** (the overlay host before the player opened it) serves the core's own toasts here,
with the same kinds and times, four at most: the game is then the only place they show.

`POST /local/v1/toasts/{id}/action`

Body `{"action": "dismiss" | "accept" | "decline"}`; `{id}` is the toast's id, percent-encoded (at most 64
characters).

| Status | Body | Meaning |
|---|---|---|
| 200 | `{"ok":true}` | `dismiss`: the toast goes now, in the launcher too (the list changes: the poll answers). |
| 404 | `{"state":"gone","message"}` | No such toast is shown (it went meanwhile). |
| 409 | `{"state":"refused","message"}` | `accept`, `decline`: reserved names (Infinity's invite toasts); no toast of this launcher takes them. |
| 400 | `{"state":"invalid","message"}` | Not JSON, or another action. |
| 401 | `{"state":"unauthorized"}` | Wrong or missing token. |

Limit: burst 10 then 2/s. The mod needs no input for the toasts: `dismiss` is there for a later step.

## In-game overlay (v1): GET /local/v1/overlay/view, POST /local/v1/overlay/action

Ported from Infinity's v4 overlay: the overlay **page** drawn by the mod inside the game's own frames, in the
launcher's look, while **the game keeps running** (it is not paused, and keeps the screen, the focus and its full
screen). The player's overlay shortcut opens it; B, the same shortcut or Esc close it; while it is open the game
reads an idle pad, and after it closes until every button is up; the pad drives the page. The launcher decides (the
entries, every text in the player's language, the colours, what can be done now) and does the actions; the mod draws
and sends what the player chose. The outcomes are the launcher's toasts (above), which the mod keeps drawing over the
page. Launcher: `Mkwmp.Core/Overlay/GameOverlay.cs`.

These routes live **beside** `GET /local/v1/overlay/state` and `POST /local/v1/overlay/open` (the launcher's window
over the game), which are unchanged and still serve the mod of 1.5.4. **Which overlay the player gets:** while the
mod polls `view` (it is waiting in a poll, or asked within the last 15 s: `GameOverlay.GameDraws`), the launcher's
own shortcut watcher never opens the launcher's window over that game: the shortcut is the mod's. A mod that draws
the page must not also call `overlay/open`. A mod that gets 404 on `view` (an older launcher) keeps the window overlay.

`GET /local/v1/overlay/view[?wait=S&seq=N]`

The whole page as data. Without `wait`, or when `seq` is not the current one: at once. With `wait=S` (at most 25)
and the current `seq`: held until the view changes, or `S` seconds, or the next minute (the clock on the page),
whichever comes first. `seq` moves on at every change of anything below (the lobby, the language, the theme, an
action running). Limit: burst 20 then 5/s. 503 `{"state":"unavailable"}` while the launcher is starting; 400 for a
`wait` or `seq` that is not a number; 401.

```json
{
  "seq": 41,
  "v": 1,                                         // the version of this view's shape and of the actions
  "shortcut": "guide_or_select_start",            // the player's overlay_shortcut (as in overlay/state; here always sent)
  "clock": "10:21 PM",                            // the header's clock, as the launcher writes it
  "status": null,                                 // reserved (Infinity: the header's network and battery)
  "start": "lobby",                               // the pane the page opens on: "lobby" while in a lobby (its players
                                                  // right away), else "game"
  "palette": { "background": "#FFEBEBEB", "surface": "#FFFFFFFF", "surfaceAlt": "#FFF6F6F6", "modal": "#FFF0F0F0",
               "text": "#FF2B2B2B", "textMuted": "#FF6C6C6C", "textFaint": "#FFAEAEAE", "accent": "#FF1E64E6",
               "accentSoft": "#1F1E64E6", "onAccent": "#FFFFFFFF", "rule": "#FFC6C6C6", "bar": "#FF2B2B2B", "good": "#FF16A34A",
               "warn": "#FFD98200", "bad": "#FFE0352B", "dim": "#73000000", "focusFill": "#FFFFFFFF", "track": "#FFCFCFCF",
               "knob": "#FFFFFFFF", "hover": "#0D000000", "pressed": "#1A000000", "glyph": "#FF2B2B2B", "onGlyph": "#FFEBEBEB",
               "toast": "#FFFFFFFF", "outline": "#FF8A8A8A" },   // the player's theme with its contrast (no window: light or dark)
  "text": { "title": "MKWMP", "ok": "OK", "back": "Back", "backToGame": "Back to the Game", "close": "Close",
            "cancel": "Cancel", "select": "Select",
            "gameSettings": "Game Settings" },        // the list's heading over the game's own settings (plugin API 6:
                                                      // the runtime's tabs), as the launcher's Settings; optional, English
                                                      // when absent
  "entries": [ { "key": "game", "title": "Game", "icon": "gamepad", "separator": false, "locked": false, "soon": false },
               { "key": "lobby", "title": "Current Lobby", "icon": "friends", "separator": false, "locked": false, "soon": false } ],
  "busy": [ "report" ],                           // actions running now (their buttons are greyed)
  "game": { "name": "MKW", "status": "mkw.example.net",       // where it plays: the server, "Playing on Nextendo Network", "Offline"
            "backToGame": "Back to the Game",
            "quit": { "label": "Quit Game", "title": "Quit MKW?", "body": "…", "yes": "Quit Game", "no": "Cancel" } },
  "lobby": {
    "title": "Current Lobby",
    "subtitle": "PLAYERS · 6 · MKWMP server · mkw.example.net",   // "" out of a lobby
    "inLobby": true,
    "network": "mkwmp",                           // mkwmp | nextendo
    "note": "",                                   // out of a lobby, the pane's one line ("You're not in an online lobby. …")
    "you": "You",                                 // the pill on the player's own row
    "players": [                                  // this PC's player first, then the game's order; at most 32
      { "id": "p5",                               // the member's handle for this online session: what an action names
        "name": "NotTurbo",                       // what their game shows now ("(no name)" in the player's language for none)
        "initials": "NT", "disc": "#FF2F6BFF",    // the launcher's avatar: one or two letters on a disc of that colour
        "you": false,                             // true on the player's own row
        "renamed": true,                          // more than one name under the same Player ID in this online session
        "renamedLabel": "Used 3 names",           // the row's flag, in the warning colour ("" when not renamed)
        "renamedBody": "This player used 3 different names with the same Player ID.",   // the player pane's warning card
        "names": [ "TurboShell", "xX_Drift_Xx", "NotTurbo" ],   // every name of this session, oldest first
        "playerId": "0000000f-4c1e-…",            // the id the server gave them (at most 128 characters here)
        "canReport": true,                        // Report to the server's host is offered (see "report")
        "canCopyReport": true } ],                // Copy Report is offered (everyone but the player)
    "player": { "namesHeader": "NAMES · {n}",     // the mod puts the count in place of {n}
                "idLabel": "Player ID", "idCaption": "Given by the server. …",
                "report": "Report", "copyReport": "Copy Report", "copyReportCaption": "Copies a text report …",
                "no": "Cancel" }
  },
  "report": { "label": "Report", "caption": "The server's host reviews reports. …", "title": "Report Abuse",
              "what": "What Happened", "send": "Send Report", "no": "Cancel",
              "enabled": true, "why": "",         // greyed with why: not registered or not 18+, one report already waiting
              "reasons": [ { "code": "cheating", "label": "Cheating" }, … ] }   // the server's; null on Nextendo and offline
}
```

(The comments are this document's.) Every text is the launcher's own catalog entry in the player's language, plain
UTF-8 as for the toasts. The mod ignores keys it does not know; a missing one keeps its default.

The page (Infinity's layout): a list of `entries` at the left under `text.title` and the `clock`; the focused
entry's pane at the right; a hint bar at the bottom (A `text.select` / `text.ok`, B `text.back`).

- **Game** pane: `game.name`, `game.status`, a button `game.backToGame` (closes the page), and `game.quit.label`,
  which asks first (`title`, `body`, `yes`, `no`) and then sends `quitGame`.
- **Lobby** pane: `lobby.title` and `lobby.subtitle`; out of a lobby only `lobby.note`. In one, a row per player:
  the disc with `initials`, `name`, the `lobby.you` pill when `you`, and when `renamed` the warning mark with
  `renamedLabel` and the `names` joined by " · " under the name (a player the cheat checks flagged has the same mark:
  `renamed` true, `renamedLabel` "Suspicious behavior", `renamedBody` the flags in plain words before the rename's text). A on a row opens that player (as the launcher's Current Lobby; on the `you` row without the actions):
  `renamedBody` (when renamed), `player.idLabel` with `playerId` and `player.idCaption`, the names under
  `player.namesHeader`, and the actions: **Report** (`player.report`; only when `canReport` and `report` is not
  null; greyed with `report.why` when `report.enabled` is false): the mod asks the reason (`report.what`,
  `report.reasons`) and then `report.send`, and sends `report`; **Copy Report** (`player.copyReport` with
  `player.copyReportCaption`; when `canCopyReport`): sends `copyReport`. There is no Add Friend here. A player who
  leaves the lobby disappears from `players`: an open player pane closes.
- **Friends sidebar** (additive: the view's optional `friends`; a launcher without it: no sidebar, no Y hint). The
  launcher's own friends panel (`Views/FriendsPanel.xaml`, from `Mkwmp.Core/FriendsPanelModel.cs`, the same value the
  window draws), opened as the launcher opens it: Y (F on the keyboard) or RB on the page, a hint `friends.hint` (Y) in
  the page's bar while `friends.showHint`; B, Y, RB or a tap beside it close it. It slides in from the right over the
  dimmed page (700 wide, 240 ms in, 180 ms out) with its own hint bar (B `friends.text.close`, A `text.ok`), and holds:
  the header (`title`, `summary`); without a server (`locked`) only `lockedTitle` and `lockedText`; else on Nextendo
  `myCodeLabel`, `myCode` with `copy` (`friendCopyCode`), the field (`addHint` as its placeholder, `entry` as its text)
  with `add` (`friendAdd`), `lobby` (the page shows the Lobby pane), the one line `note` in `noteTone`
  (`muted` | `good` | `bad`), a spinner while `loading`, `emptyText` when `empty`, then `rows` in their order. The field
  is typed into with the launcher's on-screen keyboard drawn by the mod (`addTitle`, `entryRule`, `entryMax`;
  `entryKeys` `gamertag` or `digits`; X backspace, LB shift, Start OK, B cancel; a physical keyboard types into it).

```json
"friends": {
  "title": "Friends", "hint": "Friends", "showHint": true,
  "network": "mkwmp",                     // mkwmp | nextendo
  "locked": false, "lockedTitle": "Friends live on an MKWMP server", "lockedText": "…",
  "signedIn": true, "busy": false, "summary": "5 of 8 online",
  "myCodeLabel": "Your friend code", "myCode": "",                 // Nextendo: "SW-4821-9130-5567"
  "copy": "Copy", "addHint": "Add a friend by gamertag", "addTitle": "Add a friend: their gamertag", "add": "Add",
  "entry": "",                            // what the field holds (a text that broke the rule stays)
  "entryKeys": "gamertag", "entryMax": 16, "entryRule": "3-16 letters, digits, - or _ (no spaces)",
  "lobby": "Current Lobby", "note": "Friends are kept on the server, …", "noteTone": "muted",
  "loading": false, "empty": false, "emptyText": "No friends yet. …",
  "rows": [                               // at most 200, sections included
    { "kind": "section", "key": "section:requests", "text": "REQUESTS · 2", … },
    { "kind": "request", "key": "in:Nico", "name": "Nico", "text": "wants to be friends",     // Accept / Decline
      "initials": "N", "disc": "#FFC0399F", "presence": "none", "state": "offline", "code": "", "favorite": false, "action": "" },
    { "kind": "friend", "key": "friend:Kai", "name": "Kai", "text": "Racing", "presence": "playing", "state": "playing", … },
    { "kind": "sent", "key": "out:Carol", "name": "Carol", "text": "request sent", … },        // Cancel
    { "kind": "nxFriend", "key": "nx:1800000011", "name": "Luna", "text": "Playing MKW · Online",
      "code": "SW-2071-4456-9902", "favorite": true, "disc": "#7b3ff2", … },                    // A: its menu
    { "kind": "person", "key": "nxmet:1800000041", "name": "Dario", "text": "SW-3302-7719-4458", "action": "Add", … }
  ],
  "text": { "accept": "Accept", "decline": "Decline", "cancel": "Cancel", "remove": "Remove Friend",
            "removeTitle": "Remove friend?", "removeBody": "{name} will no longer be your friend, …", "removeYes": "Remove",
            "favorite": "Add to Favorites", "unfavorite": "Remove from Favorites", "block": "Block",
            "blockTitle": "Block this player?", "blockBody": "{name} is removed from your friends …", "close": "Close",
            "space": "Space", "ok": "OK", "shift": "Shift", "backspace": "Backspace", "cancelTyping": "Cancel" }
}
```

  A row: `section` (a SectionHeader); `request` (Accept, Decline); `friend` (an MKWMP server's: the state at the right
  in Accent while `playing`, Good while `online`; A opens a menu with Remove Friend); `sent` (Cancel); `nxFriend` (the
  state under the name, the star of a favourite, `code` at the right; A opens a menu with Add to / Remove from
  Favorites, Remove Friend, Block); `person` (on Nextendo, faded: a request sent with no button, or a player met with
  `action` "Add"). `disc`: the avatar's colour (Nextendo's, `#rrggbb`, or the launcher's own); `presence`: the avatar's dot
  (`online` Good, `playing` Accent, `offline` the disc in Track). The texts are the launcher's catalog entries
  (`friends.*`, `keyboard.*`, `hint.*`, `common.*`) in the player's language. The mod moves the focus to the next line
  when it acts on one (the panel's `FocusNextTo`).

`POST /local/v1/overlay/action`

Body `{"action": "<name>", "args": {…}}`. The launcher checks it against what it shows now.

| Action | Args | What the launcher does |
|---|---|---|
| `show` | `pane`: `game`, `lobby`, or `""` (closed) | Remembers what the page shows (`GameOverlay.IsOpen`, `Pane`). The mod sends it when the page opens, changes pane and closes. |
| `report` | `id` (a player's `id`), `reason` (a `report.reasons` code) | On an MKWMP server: `SendReportAsync(name, reason, "Player ID …. Names used: …")`, the server's own Report Abuse. Not registered / not 18+, a name that server cannot know, one report already waiting, Nextendo: 409 with the launcher's line. |
| `copyReport` | `id` | Puts a plain-text report on the clipboard (the Player ID, the names of this session with when each was first seen, the network, the launcher's version) and shows a toast that says who to send it to (Nextendo staff, or the server's host). Nothing is sent anywhere. 409 when there is no clipboard (a launcher without a window). |
| `quitGame` | | Answers 200; the mod then ends the game itself through the runtime (plugin API 4 `quit`). The mod asks first. |
| `friendsShow` | `open`: `true` / `false` | The friends sidebar opened or closed (`GameOverlay.FriendsOpen`). Its own line (`friends.note` after a Copy or a broken rule) goes; opening on Nextendo asks for the list now, with the players met lately (the launcher panel's `OnOpened`). The page's `show` `""` closes it too. |
| `friendAdd` | `entry`: the field's text | The launcher panel's Add: a gamertag (3-16 of A-Z a-z 0-9 _ -; spaces dropped) or, on Nextendo, a friend code (read leniently). 409 with the rule when it is not one: the text stays in `friends.entry` and the rule is `friends.note` (bad). Else the request (`AddFriendAsync` / `AddNextendoFriendAsync`), `entry` empties; the outcome is the launcher's note. 409 `"busy"` while a friend action runs, and when nobody is signed in. |
| `friendAccept`, `friendDecline` | `key` of a `request` row | Accept / decline the request (on Nextendo by pid, else by name). |
| `friendCancel` | `key` of a `sent` row | Cancel a request the player sent (an MKWMP server's). |
| `friendRemove` | `key` of a `friend` or `nxFriend` row | Remove the friend. The mod asks first (`friends.text.removeTitle`, `removeBody`, `removeYes`). |
| `friendBlock` | `key` of an `nxFriend` row | Block the player on Nextendo. The mod asks first (`blockTitle`, `blockBody`, `block`). |
| `friendFavorite` | `key` of an `nxFriend` row, `favorite`: `true` / `false` | Add to / remove from the favourites. |
| `friendAddMet` | `key` of a `person` row with an `action` | A request to that player met in a race (their friend code, which the launcher has). |
| `friendCopyCode` | | The player's own friend code (Nextendo) to the clipboard; `friends.note` says how it went ("Copied", good; or bad). 404 without a code, 409 without a clipboard. |

Every friend action is the launcher's own (`Mkwmp.Core/FriendsPanelModel.cs`, which the launcher's window uses too):
404 `{"state":"gone"}` when the `key` is not a row of that kind any more, 409 `"busy"` while another friend action runs
(the view's `busy` holds `"friends"` meanwhile), else 200 once done (202 after 15 s); how it went is the panel's note.

- 200 `{"ok":true}`: done (how it went is the launcher's toast, and the view).
- 202 `{"state":"pending"}`: still at it after 15 s (the toast and the view follow).
- 409 `{"state":"refused","message":"…"}`: not now; the message is the launcher's, in the player's language (the
  same action already running: `"busy"`).
- 404 `{"state":"gone","message"}`: what it names is not there (any more): a player who left, the player's own row.
- 400 `{"state":"invalid","message"}`: not JSON, an unknown action, bad args. 401; 503 while the launcher starts.
- Limit: burst 30 then 5/s.

Fixtures for the mod's tests, written by the launcher's harness from its demo data (the exact bytes of both
answers): `mkwmp.exe --demo --shot <png> --toasts --toasts-json <file> --overlay-view-json <file>`; on Nextendo
(`tests/data/ingame_view_nx.json`, its friends sidebar): `mkwmp.exe --demo-nextendo --shot <png> --overlay-view-json <file>`.
## Room ID (removed in 1.0.0)

`/local/v1/room` is gone: mkw-recomp's own number pad (0.1.15 on) answers the game's "search group ID"
keyboard (the probe's keypad of 1.0.0 to 1.4.2 is gone too: the mod draws nothing into the game). The launcher
answers 404, and the probe stops asking after four 404s.
