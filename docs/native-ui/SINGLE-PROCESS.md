# One app: the start screen and the game in the same window (study)

Date: 2026-11-29. Repo studied: `mkw-recomp`, branch `native-ui` (paths below are relative to `runtime/`).
Scope: study only. Nothing was built or run; statements marked *(inference)* come from reading the code or from
general Windows/SDL/Vulkan behaviour and must be measured before we rely on them.

The user's remark: "I thought the launcher and the game would be the same binary. Everything a single binary."
Today it is one binary (`mkw.exe`) run twice. On Windows that is two processes and two windows, one closing and the
other opening. On Linux it is one PID (a real `execve`) but still two windows.

## 1. Why upstream re-executes

### 1.1 What happens today

| Step | Where |
|---|---|
| `main` asks `want_launcher`: no `MKW_LAUNCHED`, no `MKW_NO_LAUNCHER=1`, and (`--launcher` / `--gb-install`, or the player's build with no linked game code, or `MKW_START_SCREEN=always`) | `core/boot/main.c:707-725`, `:790` |
| `run_launcher`: `cfg_init`, `logs/launcher.log`, crash hook, romfs/profile/exefs paths, `shell_hooks`, the mods' start-screen plugins (`ui_ext_launcher_start`), then `shell_run()` | `core/boot/main.c:740-779` |
| The start screen: `SDL_Init(VIDEO)` on the **main thread**, an `SDL_Window` without the Vulkan flag, an `SDL_Renderer`, Dear ImGui's SDL-renderer back end | `ui/shell/shell_host.cpp:91-141`, `:308-317` |
| On Play: fonts, textures, ImGui, renderer, window all destroyed, `SDL_Quit()` | `ui/shell/shell_host.cpp:405-416` |
| `ui_ext_host_end()` (the mods' threads stop), `MKW_LAUNCHED=1`, `plat_reexec()` | `core/boot/main.c:780-783` |
| Windows `plat_reexec`: `CreateProcessW` of our own command line, wait, exit with the child's code. The parent stays alive, windowless, for the whole game | `platform/win32_mem.c:294-311` |
| Linux `plat_reexec`: `execv("/proc/self/exe")`, same PID, nothing of the old image survives | `platform/linux_mem.c:618-633` |
| Second run: `want_launcher` is 0, so `mem_init()` is the **first** thing `main` does, then the crash hook, `log_open` (`mkw.log`), `rt_boot()` | `core/boot/main.c:796-799`, `:872-881` |
| `rt_boot`: profile lock, prewarm thread, `plugins_load`, `ldr_load`, patches, `gfx_window_early` (the game's window, black), the guest main thread | `core/boot/boot.c:382-411` |
| The game's window: a dedicated **"window" thread** does `SDL_Init(VIDEO)`, creates the window with `SDL_WINDOW_VULKAN` and runs the event loop for the life of the process | `gfx/nvn/host/gfx_window_sdl.c:1-9`, `:245-292`, `:328-356` |

### 1.2 The reason: the guest's address space

Guest addresses are host addresses (`core/base/host.h:3-8`). `mem_init` must own, at exact addresses:

- the module window from `0x70_0000_0000` (`host.h:5`), the kernel region at `0x70_1000_0000` (256 MiB) and the
  host-function window at `0x70_2000_0000` (1 MiB): `host.h:73-77`, reserved at `core/memory/memory.c:548-550`;
- a 14 GiB stack+heap block and a 64 GiB alias region, searched from 4 GiB upwards below the module window:
  `memory.c:25-32`, `:553-559`.

`plat_mem_reserve` is a `VirtualAlloc(addr, MEM_RESERVE)` that fails if anything already lives there
(`platform/win32_mem.c:25-32`). Upstream states the reason twice:

- `memory.c:528-529`: "The process is re-run when a region is taken: Windows places DLLs, heaps and thread stacks at
  random addresses, and a fresh process gets a fresh layout." This is the **second** `plat_reexec` (`memory.c:537`),
  retried up to `REEXEC_LIMIT` = 20 times through `MKW_REEXEC` (`memory.c:39`, `:530-538`).
- `main.c:703-706`: Play runs the process again "so the game claims its address space in a fresh process (and on
  Windows the window's libraries are gone)".

So the re-exec after the start screen is the same idea as the retry inside `mem_init`: claim the space **before
anything else can land there** (`main.c:796`). A start screen that has already loaded SDL's renderer (Direct3D on
Windows), the GPU driver's DLLs, a Vulkan loader for the GPU list (`shell_host.cpp:149-`), COM dialogs, the mods'
plugin DLLs and their threads has had many chances to put a DLL, a heap segment or a thread stack inside one of those
ranges. Upstream chose not to find out and starts clean.

How likely a collision really is: unknown, not measured. *(inference)* The three fixed windows sit just under
2^39 (448 GiB); with 64-bit ASLR, images load near the top of the address space and heaps much higher or much lower
than that, so a hit is probably rare, but the retry loop exists because it does happen. The Linux build is linked
`-no-pie` (`tools/build/build.py:135`), where the layout is stable; there the re-exec is cheap rather than necessary.

### 1.3 What else a fresh process gives for free

None of these is a hard blocker, but each is an assumption that a single process would have to stop making:

| Assumption | Where | In one process |
|---|---|---|
| The game code library is **not mapped** during the start screen, so the setup can rebuild `mkwgame.dll` (Windows cannot overwrite a loaded DLL). `mem_init` calls `rt_game()`, which loads it | `core/boot/gamelib.c:23-33`, `:60-74`; `memory.c:543-545` | Still fine if the library is loaded only at Play; but the reservation can then no longer take the module range from the library |
| `mkw.ini` is read once per process; `mem_init` reads the pool size and the lazy commit after `cfg_init` | `core/base/cfg.c:1147-1151`; `memory.c:568-571`, `:590-593` | The settings are already live in memory (the start screen edits them), so this is easier, provided no module cached a value while the start screen ran |
| Mods merged into the romfs and the save copied before the game (`BeforeGame`), code mods rebuilt by the setup | `ui/shell/shell_launch.cpp:108-115` | Unchanged: all of it happens before Play |
| `--mod` and `MKW_MODS` are folded into the environment in the game's `main` | `main.c:850-866` | Unchanged if the game path of `main` runs after the start screen returns |
| Plugins: the start screen loads a mod's DLL for `mkw_ui_init` with host = LAUNCHER and ends that host for good (`X.ended = 1`); the game loads the same DLL again with host = GAME. `mkw_ui.h:8` documents "the start screen is its own process" | `plugin/ui_ext.c:71-72`, `:389-393`, `:507-519`; `plugin/plugin.c:472-501` | The host state needs a reset between the two phases, and a mod's DLL is either unloaded in between or keeps its statics from the start screen. This changes the contract for mods, ours included |
| Logs: `launcher.log` for the start screen, `mkw.log` only opens in the game's process; `log_open` runs once, "on the main thread before the boot starts other threads" | `main.c:742-746`, `:130-132`, `:871-872` | The log must be switched at Play |
| Crash handling: `plat_crash_hook` adds a vectored handler on every call | `platform/win32_mem.c:273-278`; `main.c:747`, `:799` | Call it once |
| SDL: the start screen initialises video on the main thread and quits SDL; the game initialises it again on its window thread, with its own hints | `shell_host.cpp:100`, `:416`; `gfx_window_sdl.c:252-265` | One SDL lifetime, one thread that owns video, hints set before the first init |
| Foreground: a new process needs `AllowSetForegroundWindow` to come to the front (the "opened minimised" bug) | `shell_host.cpp:400-403` | The problem disappears |
| Restart / update: `shell_restart`, `update_relaunch` re-run the process on purpose | `shell_host.cpp:417-421` | Unchanged, these stay re-execs |

In passing: `main`'s argument loop has no case for `--gb-install`, which `want_launcher` accepts
(`main.c:713` against `:819-848`); since Windows re-runs the same command line, Play after a 1-Click start looks like
it ends in `usage()`. Worth one test, separate from this study.

## 2. Options

### (a) Same process: the game boots after the start screen, no re-exec

What has to change:

1. **Reserve first.** A new `mem_reserve_early()` at the top of `main`, before `want_launcher`: the three fixed
   windows and the two searched blocks, exactly as `memory.c:548-559` does, but without the game library. The module
   window is bounded by constants: it starts at `0x70_0000_0000` and must end below `RT_KERNEL_BASE`
   (`memory.c:546` is fatal otherwise), so reserving that whole 256 MiB gap is a safe superset (check the generator's
   layout before relying on the lower bound). `mem_init` then adopts the reservation instead of making it. If the early
   reservation fails, `reexec_or_fail` runs as today, before any window exists, so nobody sees it. This is the same
   moment in the process's life as today's game run, so the success rate should match today's.
   Cost: address space only (`MEM_RESERVE`, no commit).
2. **Fall through instead of `plat_reexec`.** `run_launcher` returns "play" and `main` continues into the game path
   (`main.c:797` onwards): crash hook once, log switched from `launcher.log` to `mkw.log`, `cfg` already loaded.
3. **Plugins.** `ui_ext` gets a "launcher host ended, game host starts" reset; decide whether the mods' DLLs are
   unloaded at Play (clean statics, as today) or kept. Update `mkw_ui.h` and our mod.
4. **One window.** Two sub-steps, the second being what the user actually asked for:
   - *a1, same process, window recreated:* `shell_run` tears down as today (`SDL_Quit` included) and the game opens
     its own window a moment later. Already better than today: no second process, no foreground problem, faster.
   - *a2, same window:* the start screen's window is created with `SDL_WINDOW_VULKAN` (the game's needs it,
     `gfx_window_sdl.c:339-341`, `:368`); at Play only the renderer and ImGui are destroyed, and
     `gfx_window_sdl.c` adopts the window (`g_win`, size, fullscreen, HDR state) instead of creating one. The thread
     model has to be reconciled: the start screen owns video on the main thread, the game on a "window" thread, and a
     Win32 window's messages belong to the thread that created it. Simplest shape *(inference)*: the main thread
     stays the window thread (it runs `window_main`'s event loop after Play) and `rt_boot` moves to a thread of its own
     with the main thread's 16 MiB stack (`build.py:144`); today the main thread only joins the guest main thread
     anyway (`core/kernel/kernel.c:398-402`).
   - The presentation switch on one window: SDL's renderer is Direct3D by default on Windows; a Vulkan swapchain on
     an HWND that just had a DXGI swapchain is where drivers differ *(inference, must be tested on NVIDIA, AMD and
     Intel)*. Asking SDL for its Vulkan render driver in this mode avoids mixing APIs; the start screen must still
     open with another driver when Vulkan is broken, since telling the player about a bad GPU is one of its jobs
     (`shell_host.cpp:289-294`).
5. **Audit of "fresh process" state**: modules the start screen already touched (`input.c` hot-plug and wheel code is
   called from the shell loop, `shell_host.cpp:344-348`; the GPU list; settings caches).

- Effort: a1 about 4-6 days, a2 another 4-6, plus test time on Windows and the Deck.
- Risk: medium. The address-space part is low risk if the reservation is truly first. The window hand-over and the
  hidden statics are where surprises will be. It touches upstream's hottest files (`main.c`, `memory.c`,
  `gfx_window_sdl.c`), so every upstream bump will conflict there; the two-process path must stay as a fallback
  behind a switch.
- The player sees: a1, the start screen closes and the game window opens about where it was, in front, no flash of
  desktop longer than a moment. a2, one window from start to race: the start screen's last frame, then black, then the
  game's boot. One taskbar entry, one process in Task Manager. Linux gains the same.

### (b) Two processes, one window

- *b1, hand the HWND to the child.* `SDL_CreateWindowWithProperties` can wrap an existing HWND, and a Vulkan surface
  can be created on a window of another process *(inference)*, but the window's messages still arrive in the parent's
  thread: the child's SDL cannot subclass a foreign process's window, so input, resize, focus, fullscreen and HDR
  would all need forwarding. A child window parented across processes has the same class of problems. Linux has no
  equivalent at all: `execve` keeps the PID but destroys the X11/Wayland connection and the window with it.
  Effort high, risk high, Windows only. Not recommended.
- *b2, keep our window until the game's is up.* Windows only (the parent survives there, `win32_mem.c:302-310`):
  instead of destroying the window before `plat_reexec`, draw a "Starting..." frame, start the child with our
  window's position, size and fullscreen state in the environment, wait for the child to signal that its first frame
  is presented (a named event after `gfx_window_early`, `gfx_present.c:1163-1167`), then destroy ours.
  Effort 1-2 days, risk low, no change to the address-space logic.
  The player sees: the game's window appears exactly over the start screen's and the old one vanishes. In fullscreen
  it is close to invisible; windowed, the taskbar briefly shows two entries and the title bar may flicker. Still two
  processes in Task Manager. Linux unchanged.

### (c) The game process draws the start screen itself

Start straight into the game's process, bring up the game's Vulkan device and swapchain, and draw the start screen
with the kit on the game's present pass, where the in-game overlay already draws the same kit
(`ui/overlay/README.md`; `ui/menu/menu.cpp:719-820`; `gfx_present.c:1072-1090`). Play boots the guest in place.

What has to change, beyond everything in (a) items 1-3 and 5 (the address space, plugins, logs are the same problem):

- A frame loop without a guest: `present_image` is driven by the game's presents and only lays out the overlay when
  there is a game picture (`gfx_present.c:989-990`: `src && ...`).
- The start screen's services are written against `SDL_Renderer` (textures, the screenshot hook, upstream's file
  browser, the ImGui SDL back ends: `shell_host.cpp:316-317`, `:366-396`); each needs a Vulkan twin. The plugins'
  overlay textures already have one (`plugin/ui_ext.c:391-392`).
- The device exists before the player touches Settings: GPU choice, HDR, and every "after restart" setting would
  need a device or swapchain rebuild, or a restart, from the start screen.
- When Vulkan does not work, there is no start screen to explain it, unless the `SDL_Renderer` path is kept as a
  fallback, which means maintaining both.

- Effort: 3 weeks or more. Risk: high (first-run and broken-GPU paths, the setup running beside a live Vulkan
  device, two render paths to keep).
- The player sees: the best possible result. One window, no black gap, and the start screen could hand over to the
  game with the overlay's own animation; later, "back to the start screen" from the game becomes thinkable.

## 3. Recommendation

Do **(a)** in two milestones, keep **(c)** as the later evolution of the same work, skip **b1**. Use **b2** only as the
polish of the fallback path if a2 turns out to be unreliable on some driver; it is not worth doing first, because a1
alone already removes the second process.

(a) is recommended because the one real reason for the re-exec, the address space, has a clean answer (reserve before
anything else, which is what upstream's own comment asks for), and everything else is ordinary plumbing. (c) needs all
of (a)'s groundwork anyway, so nothing is thrown away.

### Plan

M1, one process (the window still closes and reopens):

1. `core/memory/memory.c`, `memory.h`: `mem_reserve_early()` with constant bounds; `mem_init` adopts it. Keep
   `reexec_or_fail` for a failed early reservation. Log the addresses so reports show which path ran.
2. `core/boot/main.c`: call it first in `main`; `run_launcher` returns "play" and `main` falls through; a
   `log_switch` from `launcher.log` to `mkw.log`; `plat_crash_hook` once. A switch (`MKW_ONE_PROCESS=0`, and
   automatically with `MKW_UI=classic`) keeps today's `plat_reexec` path alive.
3. `plugin/ui_ext.c`, `plugin/mkw_ui.h`: host reset between launcher and game; unload the start screen's plugin DLLs
   at Play so a mod sees clean statics as it does today. Check our mod against it.
4. Audit the modules the start screen shares with the game (`input/input.c`, settings, GPU list) for values cached at
   first use.
5. Test: `--selftest` and the memory probes after a start-screen session; 50 cold starts on Windows counting how often
   the early reservation needed the retry; first run with no game files (the setup still replaces `mkwgame.dll`);
   code-mod rebuild then Play; Deck.

M2, one window:

6. `ui/shell/shell_host.cpp`: window created with `SDL_WINDOW_VULKAN`; on Play destroy only the renderer and ImGui,
   present one last "Starting..." frame before that, and hand the window over (`shell_window()` already exists,
   `:271`). Prefer SDL's Vulkan render driver in this mode, with today's driver as the fallback.
7. `gfx/nvn/host/gfx_window_sdl.c`: `gfx_window_adopt(SDL_Window *)`: takes the window, registers its user events,
   applies size and fullscreen from the settings, and makes the main thread the window thread; `open_window` skips
   creation when a window was adopted.
8. `core/boot/main.c`, `core/boot/boot.c`: after Play, `rt_boot` runs on a "boot" thread with a 16 MiB stack and the
   main thread runs the window loop.
9. Test the presentation switch on NVIDIA, AMD, Intel and the Deck (gamescope), windowed and fullscreen, SDR and HDR.
   If a driver refuses the surface, fall back to M1's recreate for that run and log it.

Later, (c): the start screen on the game's present pass, when "back to the start screen without closing the game" is
wanted (the overlay's README already lists it as missing).

### What to tell the user now

It is already a single binary, but it starts itself a second time when you press Play, because the game needs a large
block of memory at exact addresses and upstream gets that by starting clean; that is why one window closes and another
opens. We can make it one process and then one window by reserving that memory at the very start, which is roughly two
weeks of work in two steps, and until then the window swap is cosmetic and harmless.
