---
name: trussc-dev
description: Build, run and verify TrussC C++ apps (an openFrameworks-like creative coding framework on sokol). Covers app structure with Node / Mod, the design → build → verify loop with trusscli and the app's built-in MCP server, where openFrameworks habits go wrong, short code recipes, and how to look up exact API names. Use whenever writing, building, debugging or verifying TrussC code.
---

# TrussC Development

TrussC looks like openFrameworks but differs in units, events and app structure.
Most mistakes come from guessing an oF name or behavior. This skill gives the loop,
the durable rules and short recipes; exact signatures come from the docs search or
the headers (§ Look things up).

## Version

This skill was written against **TrussC v0.9.1**. Check the project's version with
`git -C <TrussC root> describe --tags` (root from `trusscli info`). If the project's
TrussC is newer and this skill disagrees with the docs search or the headers, trust
those. The skill is updated after TrussC releases: if its folder is a git clone, run
`git pull` in it now and then, for example when you start work on a newer TrussC.

## The loop

1. **Design**: split the app into Node subclasses and Mods
   ([architecture.md](architecture.md)), not one big `tcApp::draw()`. A sketch may
   stay in tcApp.
2. **Look up** every name or signature you are not sure of (§ Look things up).
3. **Implement**: start from [recipes.md](recipes.md). Added, renamed or deleted a
   source file → `trusscli update`.
4. **Build**: `trusscli build` (`--mcp` when you will verify). Fix every error first.
5. **Run and verify**: `trusscli run --mcp`, then screenshot, drive input, read state
   ([verify.md](verify.md)). A build alone verifies nothing.
6. **Report**: COMPLETE / COMPLETE WITH NOTES / BLOCKED with an evidence table
   ([verify.md](verify.md) § Report).

## Read order

- [of-differences.md](of-differences.md): before writing any code, if you know oF.
- [recipes.md](recipes.md): canonical snippets for common tasks.
- [architecture.md](architecture.md): before anything beyond a one-file sketch.
- [verify.md](verify.md): before reporting.
- On demand: [ui-patterns.md](ui-patterns.md) (panels, widgets, layout),
  [graphics.md](graphics.md) (which class, stroke, depth and blend),
  [runtime.md](runtime.md) (frame rate modes, hot reload, threads, audio and MIDI
  callbacks), [utils.md](utils.md) (JSON, XML, files),
  [addon-authoring.md](addon-authoring.md) (only when writing an addon).

## Look things up (never invent a name)

1. **Docs search**, if connected: the `trussc_search` tool (your client may show it
   with a prefix, such as `mcp__…__trussc_search`). Ask in plain English or Japanese
   ("how do I draw a thick circle?"); pass a result's id without `#` to
   `trussc_get` for the full card. It covers `main`: API, guides, examples, release
   notes, known bugs, registered addons.
   - Server: `https://api.trussc.org/mcp` (Streamable HTTP, beta, no uptime promise).
     On errors or HTTP 429, don't retry in a loop: fall through to step 2.
   - Queries are logged to improve search, kept for about six months, then deleted.
     Query text is sent to Jev (typesafe.ai) to select documentation; IP addresses
     are not sent. Never put personal information, secrets or private code in a query.
2. **Headers**: find the checkout with `trusscli info` (the `TrussC:` line), then grep
   `core/include/` (`TrussC.h`, `tc/**`). Addons live in `addons/<name>/src/`. Headers
   are the authority for exact signatures. `docs/guides/FOR_AI_ASSISTANT.md` is a
   generated API index: grep it, it is too large to read whole.
3. **Examples**: `examples/<category>/<name>/src/` in the same checkout.
4. Addons: `trusscli addon search <word>` queries the registry.
5. Still not found → say it does not exist (or that you could not confirm it). Do
   not write a plausible oF-style name and hope.

## Project skeleton

`trusscli new myApp` creates:

```
myApp/
├── src/main.cpp      # window settings + TC_RUN_APP(tcApp, settings); usually untouched
├── src/tcApp.h       # class tcApp : public App, with the usual overrides declared
├── src/tcApp.cpp     # your code
├── bin/data/         # assets; load by relative path, resolved by getDataPath()
├── addons.make       # one addon per line (edit with trusscli addon add)
└── CMakeLists.txt, CMakePresets.json   # generated; never edit, never call cmake
```

The binary lands in `bin/` (`bin/myApp`, `bin/myApp.exe`, or
`bin/myApp.app/Contents/MacOS/myApp`). More classes go in new files under `src/`
(then `trusscli update`).

## Conventions

```cpp
#include <TrussC.h>          // angle brackets
using namespace std;
using namespace tc;          // write cout, vector, drawRect: no std:: / tc:: prefixes
```

Colors are 0–1 floats, angles are radians (`TAU` = full turn, not `PI`), degree
variants end in `Deg`. Log with `logNotice() << ...` / `logWarning()` / `logError()`.
American spelling (`color`). The full list of oF traps is in
[of-differences.md](of-differences.md).

## trusscli essentials

```bash
trusscli new <path>            # new project (-a tcxOsc to add an addon)
trusscli update                # after adding/removing source files or addons
trusscli build                 # native build; full log at <build dir>/build.log
trusscli build --mcp           # dev build with Control-level MCP (for verification)
trusscli run [--mcp]           # build and launch
trusscli addon add <name>      # add to addons.make; external: [owner/]name[@ref]
trusscli <command> --help      # every other flag
```

- The native build type is remembered: after `--release`, a plain `trusscli build`
  stays Release (which compiles the profiler out). Pass `--relwithdebinfo` to go back.
- A build without `--mcp` turns the MCP dev switch off again.
- Without a terminal on stdin, missing cached sources need `--yes` (or run
  `trusscli update` first).
- Use `trusscli`, never `cmake` directly. If it cannot do something, tell the user.

## Pitfalls (one line each)

1. A RectNode gets no mouse events until `enableEvents()`.
2. `addChild()` in a constructor asserts: do tree work in `setup()`; set a child's
   values before `addChild()` (its `setup()` may run inside the call).
3. Nodes must be created with `make_shared`.
4. `listen()` result dropped → the listener disconnects at once; keep the
   `EventListener` as a member.
5. Event-driven mode without `redraw()` → the screen never changes.
6. tcxImGui with `EVENT_DRIVEN` → input gets stuck; run at a fixed rate while ImGui is up.
7. Every UI element is a RectNode child, not text drawn in the parent's `draw()`.
8. `LayoutMod` does not relayout when children are added or the node resizes:
   call `updateLayout()`.
9. `Image`, `Texture`, `Fbo`, `Font` are main-thread only; use `Pixels` or
   `loadAsync()` off-thread.
10. A `Thread` subclass must call `waitForThread()` in its own destructor.
11. Never `sleep()` while holding a mutex; never cancel an async timer while holding
    the mutex its callback takes.
12. Remove nodes with `destroy()` (deferred, any thread), not by erasing pointers.
13. New source file not compiled → `trusscli update`.
14. Hand-parsing JSON/XML → use the bundled `tc::Json` / `tc::Xml` ([utils.md](utils.md)).
15. Core already has sockets (`UdpSocket`, `TcpClient`, `TcpServer`), `Serial`, an
    HTTP server header, and 18 bundled addons: search before writing your own.
