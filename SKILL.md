---
name: trussc-dev
description: TrussC app development — Node/Mod architecture, API patterns, graphics, trusscli build workflow, runtime verification via MCP, common pitfalls. Use when writing, building, or verifying TrussC C++ apps.
---

# TrussC Development Guide

Comprehensive environment for building apps with TrussC. This skill covers the full
loop: **design → implement → build → run → verify**. See topic files for detail.

## Quick Reference Files

- [architecture.md](architecture.md) — **How to structure an app**: Node hierarchy as code separation, Mods for cross-cutting behavior. Read before building anything beyond a single-file sketch.
- [node-system.md](node-system.md) — Node, RectNode, ScrollContainer, events, timers, mods (API reference)
- [graphics.md](graphics.md) — Drawing, colors, style, Image/Pixels/Texture/Fbo, video recording
- [app-lifecycle.md](app-lifecycle.md) — App setup, window, input, logging, threading, math, path/filesystem helpers
- [utils.md](utils.md) — Data utilities **bundled in core**: JSON (`tc::Json`), XML (`tc::Xml`), text/file IO, `getDataPath`. Reach for these before hand-parsing anything.
- [verify.md](verify.md) — **Runtime verification**: MCP screenshots, input injection, ImGui driving, video recording, profiler, evidence rules
- [addon-authoring.md](addon-authoring.md) — Creating & publishing addons (only when authoring one)

## The Development Loop

1. **Design** — structure the app as Node subclasses + Mods ([architecture.md](architecture.md)), not as one giant `tcApp::draw()`.
2. **Implement** — follow the patterns below. New/renamed/deleted source files → `trusscli update`.
3. **Build** — `trusscli build`. Fix errors before claiming anything.
4. **Verify** — `trusscli run --mcp` (dev build, Control access; native only), screenshot, drive inputs, check state ([verify.md](verify.md)). A build without `--mcp` clears the dev switch.
5. **Report** — verdict is **COMPLETE / COMPLETE WITH NOTES / BLOCKED** with an evidence table. A successful build alone is never COMPLETE.

## Docs search (MCP, beta, optional)

TrussC runs a docs search server over MCP at `https://api.trussc.org/mcp`
(Streamable HTTP). It is a beta service with no uptime promise, so treat it as a
shortcut, not a requirement. To use it, add that URL as an MCP server in your agent.

If a `trussc_search` tool is connected, it is a quick way to look things up: which
API to use, how something behaves, examples, addons. Otherwise — and as the
authority either way — read `docs/guides/FOR_AI_ASSISTANT.md` and the headers
under `core/include/` (see the next section).

- Ask freely, in English or Japanese. A plain question works, and so does describing what the user wants to make; you don't need the exact API name.
- Every result, and every line under "Other possibly related", carries an id tag like `[#symbol:Sound::play]`. Pass the id without the `#` (`symbol:Sound::play`) to `trussc_get` to read a cut-short example in full or to open a related card.
- It covers the TrussC `main` API, guides, examples, release notes, known open bugs and the
  registered addons, and can lag behind the newest commits.
- If it is busy, rate-limited (HTTP 429) or down, don't keep retrying: look things
  up in the repo instead.
- Queries are logged to improve search, kept for about six months and then deleted. Query text is sent to Jev (typesafe.ai) to select documentation; IP addresses are not sent.
- Never put personal information, passwords or other secrets, or private code in a query.

## Feature existence check

To answer "does TrussC have feature/function X" — **don't guess from memory.** Load
the index first; it turns vague recall into a confident yes/no:

1. **Read `docs/guides/FOR_AI_ASSISTANT.md`** (in the TrussC repo). It carries a C++
   API index — structure derived from the clang AST (so names and signatures can't
   drift from the real API) — plus an auto-generated bundled-addon list. If the
   symbol is in the index, it exists. The index lists **documented symbols only**:
   if it isn't there, grep the headers under `core/include/` before saying no (it
   may be undocumented, or live in an addon — check next).
2. **For addons specifically**, consult the registry — the canonical, always-current
   source. Either query it directly or use trusscli:

   ```bash
   curl -s https://raw.githubusercontent.com/TrussC-org/trussc-addons/gh-pages/registry.json | jq -r '.addons[] | "\(.name)\t\(.description)"'
   trusscli addon search <query>
   ```

Loading the index before answering avoids both false negatives ("TrussC can't do X"
when it can) and lexical-grep misses. Start there; the headers settle what is left.

## Build Workflow

### New Source File → re-update

When you create a new `.cpp` or `.h` file under `src/`, you MUST run:

```bash
trusscli update
```

TrussC uses `file(GLOB_RECURSE CONFIGURE_DEPENDS ...)`. Ninja picks up new files automatically, but Xcode does not. Always run `trusscli update` after adding/deleting/renaming source files.

### Build & Run

```bash
trusscli build                          # Build only
trusscli run                            # Build and launch
trusscli build --warnings               # + enable -Wall -Wextra on your own code
```

Always use `trusscli` instead of calling `cmake` directly. If `trusscli` can't do something you need, report it to the user.

**`--warnings` (opt-in compiler warnings):** turns on `-Wall -Wextra` (MSVC `/W4`) for the **app's own sources only** — TrussC, sokol/stb, and addon headers are system includes, so they're not flagged. No `-Werror` (warnings never break the build). Sticky in the CMake cache: stays on until a reconfigure without it (e.g. `trusscli update`). Use it to catch unused vars, sign mismatches, etc. in your sketch code.

### trusscli

If `CMakeLists.txt` or `CMakePresets.json` need regeneration (e.g., adding/removing addons):

```bash
trusscli update -p /path/to/project
```

Other common commands:
```bash
trusscli                                # No arguments: launch TrussC Hub (GUI)
trusscli open <dir>                     # Open a project in TrussC Hub
trusscli new /path/to/project           # Create new project
trusscli cp <src> <dst>                 # Copy an existing project
trusscli build                          # Build (native; default RelWithDebInfo)
trusscli build --release                # Release config (also --debug, --relwithdebinfo)
trusscli build --clean                  # Clean rebuild (also -j N, --verbose)
trusscli build --web                    # Other targets: --web / --android / --ios
trusscli build --warnings               # -Wall -Wextra on YOUR code (opt-in; see above)
trusscli run                            # Build and launch
trusscli run --mcp                      # Dev build with the MCP server (see verify.md)
trusscli pack --release                 # Package the app for another machine (was `dist`)
trusscli clean                          # Delete build dirs (--all for every target)
trusscli use <spec>                     # Select a shared TrussC version for the project
trusscli use-local <path>               # Select a local TrussC checkout
trusscli upgrade                        # Pull latest TrussC + rebuild trusscli
trusscli cache list                     # Cached TrussC / addon versions (remove, autoremove, clear)
trusscli doctor                         # Check dev environment
trusscli info                           # Show project / framework info
trusscli version                        # trusscli + current TrussC version
```

`trusscli <command> --help` lists every flag.

## Addons (using them in your app)

A project lists its addons in `addons.make`. Bundled and cloned addons live in the
TrussC checkout's `addons/`; other external addons are fetched into a cache by
`trusscli addon add`. Before writing functionality from
scratch (networking, physics, CV, model loading…), **check whether an addon already
covers it.**

> Core already has the basics — don't reinvent: `UdpSocket` / `TcpClient` / `TcpServer`
> (sockets), `Serial` (+ `Serial::listDevices()`), and `listNetworkInterfaces()` /
> `getLocalIp()` for enumerating NICs & the host LAN IP (see `tc/network/tcNetworkInterface.h`).

**Bundled with the framework** (in the TrussC repo's `addons/`):
tcxBox2d (2D physics), tcxBox2d3 (experimental Box2D v3; exclusive with tcxBox2d),
tcxCurl (HTTPS), tcxDepthCamera + tcxDepthRecord (depth cams),
tcxGltf / tcxObj (3D models), tcxHap (GPU video codec), tcxImGui (Dear ImGui),
tcxInputReplay (input recording and replay), tcxLua (scripting), tcxLut (color grading),
tcxMidi (MIDI I/O),
tcxNodeInspector (runtime hierarchy + inspector + gizmo — Unity-style debug panel),
tcxOsc (OSC), tcxQuadWarp (projection mapping), tcxTls (TLS/SSL), tcxWebSocket.

**Community / registry** (cloned on demand): tcxArtnet (DMX/Art-Net), tcxAruco
(marker tracking), tcxAzureKinect, tcxGPT (OpenAI API), tcxGlitch (databending),
tcxIME (non-Latin text input), tcxMQTT, tcxOpenCV, tcxPhysics (Jolt 3D physics),
tcxPly (point clouds/meshes), tcxSyphon (macOS texture sharing) — and growing; the
list above goes stale, so query the registry for current truth.

### Querying the latest registry

The registry is a single JSON on the `trussc-addons` repo's gh-pages branch,
auto-rebuilt by a crawler (GitHub topic `trussc-addon`). `trusscli addon list
--remote` / `search` wrap it; fetch it directly when you want full metadata:

```bash
REG=https://raw.githubusercontent.com/TrussC-org/trussc-addons/gh-pages/registry.json

curl -s $REG | jq -r '.last_updated'                       # freshness stamp
curl -s $REG | jq -r '.addons[] | "\(.name)\t\(.description)"'
curl -s $REG | jq -r '.addons[] | select(.bundled|not) | .name'   # community only
curl -s $REG | jq '.addons[] | select(.category=="network")'
curl -s $REG | jq '.addons[] | select((.keywords|join(" "))+.description | test("midi";"i"))'
```

Per-addon fields: `name`, `owner`, `url`, `bundled`, `description`, `author`,
`license`, `version`, `latest_tag`, `trussc_version`, `category`, `keywords`,
`platforms`, `screenshot`, `demo_url`, `dependencies`, `stars`. Human-browsable version: https://trussc.org/addons/

```bash
trusscli addon list                     # Local addons + project status
trusscli addon list --remote            # Include registry (community)
trusscli addon search <query>           # Case-insensitive search of registry
trusscli addon add <addon>              # Add to project's addons.make; external: [owner/]name[@ref]
trusscli addon add-local <name> <path>  # Use an addon from a local path
trusscli addon remove <addon>           # Remove from addons.make
trusscli addon clone <name>             # Clone from registry into the TrussC checkout's addons/
trusscli addon clone <owner>/<name>     # Exact GitHub repo (disambiguates collisions)
trusscli addon clone <git-url>          # Direct HTTPS or git@host:user/repo SSH
trusscli addon pull --all               # git pull all cloned addons
```

Ambiguous bare names (e.g. a bundled `tcxLua` colliding with a community `someone/tcxLua`) require `owner/name` form. Tab completion lists both forms.

**Writing your own addon?** → [addon-authoring.md](addon-authoring.md)

## Essential Patterns

### Namespace & Includes

```cpp
#include <TrussC.h>          // Angle brackets, not quotes
using namespace std;
using namespace tc;
// Omit std:: and tc:: prefixes everywhere
```

### Units & Constants

- **Angles:** TAU (= 2π, full rotation). NOT PI.
- **Colors:** 0.0–1.0 float range (not 0–255)
- **Logging:** use `logNotice()`, `logWarning()`, `logError()` for log sinks/events. Desktop console: Verbose/Notice → stdout, Warning and above → stderr. MCP uses HTTP, not stdout.

### Event-Driven Rendering (redraw) — the GUI-app recipe

```cpp
setIndependentFps(60, EVENT_DRIVEN);  // update at a fixed 60, draw only on redraw()
```

This is the recommended mode for GUI/tool apps: a fixed update rate keeps timers,
tweens, and input polling deterministic regardless of monitor refresh (a 120 Hz
display won't double your update rate the way VSYNC does), while draw runs only
when something changed — an idle GUI costs near-zero GPU.

Call `redraw()` whenever display changes: key/mouse input, data updates, async load completion, window resize.

### Thread Safety

| Class | Main Thread | Background Thread |
|-------|:-----------:|:-----------------:|
| Pixels | OK | OK (CPU only) |
| Texture | OK | NO (GPU) |
| Image | OK | NO (GPU sync) |
| Fbo | OK | NO (GPU) |
| Font | OK | NO (GPU atlas) |

**Pattern:** `Image::loadAsync(path)` / `Font::loadAsync(...)` / `SoundBuffer::loadAsync(path)` decode off the main thread for you. Doing it by hand: load `Pixels` in a background thread → transfer to main thread → create Texture/Image.

### Node Hierarchy Basics

```cpp
auto child = make_shared<RectNode>();
child->setSize(100, 50);
child->setPos(10, 20);
parent->addChild(child);           // Automatic transform inheritance
child->enableEvents();             // Required for a RectNode to receive mouse events
child->setActive(false);           // Hides + disables update/draw/events
```

Draw order: `beginDraw()` → `draw()` → mods' `draw()` → `drawChildren()` → `endDraw()`

Children draw in their parent's local coordinate space. No automatic clipping (use `setClipping(true)` on RectNode for scissor).

For *when and why* to split code into Nodes and Mods, see [architecture.md](architecture.md).

### Mouse Events

Override `onMousePress(const MouseEventArgs& e)` etc. Return `true` to consume (stop propagation).

`e.pos` is in the node's **local coordinates** (`e.globalPos` is the screen position);
`e.button` is a `MouseButton` (`Left` / `Right` / `Middle`). `enableEvents()` is required.

```cpp
bool onMousePress(const MouseEventArgs& e) override {
    if (e.button == MouseButton::Left) { /* left click at e.pos */ return true; }
    return RectNode::onMousePress(e);  // also fires the mousePressed event
}
```

Drags take `onMouseDrag(const MouseDragEventArgs& e)`. The old `(Vec2 local, int button)`
overrides are deprecated and go away in v1.0. Listening from outside works too:
`RectNode` has `mousePressed` / `mouseReleased` / `mouseDragged` / `mouseScrolled`
Event members. For a plain clickable box, `RectNodeButton` (core) already has
normal/hover/press colors, a `label` and `isPressed()`.

### Timers

```cpp
uint64_t id = callAfter(0.5, [this]() { /* fires once after 0.5s */ });
uint64_t id2 = callEvery(1.0, [this]() { /* fires every 1s */ });
cancelTimer(id);
```

Public Node methods (callable from outside the node too). Store the ID to cancel later.

## UI Widget Design Patterns

See [node-system.md](node-system.md) § "UI Widget Design Patterns" for details on:
- Every UI element as a RectNode child (labels, separators, buttons)
- Event<T>/EventListener RAII for widget communication (no raw `function<>` callbacks)
- ScrollContainer + ScrollBar + LayoutMod panel pattern
- Constructor/setup() separation (create in constructor, addChild in setup)
- Font rendering for all text

## Common Pitfalls

1. **Letter keys are UPPERCASE** → `'A'` not `'a'`. sokol uses key codes, not ASCII. `if (key == 'a')` will never match.
2. **sleep() inside mutex lock** → deadlock. Always sleep OUTSIDE lock scope.
3. **Image in background thread** → crash. Use Pixels for background, Image for main thread only.
4. **Forgot enableEvents()** → a RectNode never gets hit, so it receives no mouse events (key events reach every active node regardless).
5. **Forgot redraw()** → screen doesn't update in event-driven mode.
6. **setLineWidth()** → doesn't exist. `drawLine` is always 1px. For thick lines: `setStrokeWeight(w)` then `drawStroke(x1, y1, x2, y2)`, or `beginStroke()` / `vertex()` / `endStroke()` for a polyline; `Path::drawStroke()` and `StrokeMesh` for more control.
7. **Copy Pixels/Image/Texture** → deleted copy constructor. Use `std::move()` or `Pixels::clone()`.
8. **Node without make_shared** → `addChild()` fails (asserts). Always create nodes with `make_shared<>()`.
9. **getGlobalPos()** → returns `Vec3` (origin of the node in global space). Shorthand for `localToGlobal(Vec3(0,0,0))`.
10. **Removing nodes** → use `destroy()`: it marks the node dead, the parent sweeps it at its next update, and it is safe from any thread; `removeChild()` erases immediately (main thread only). Check `isDead()` to skip destroyed nodes.
11. **addChild() in constructor** → asserts ("move to setup()"). `weak_from_this()` fails because the `shared_ptr` isn't complete yet. Always `addChild()` in `setup()` override. Note `addChild()` on a live tree runs the child's `setup()` right away — configure the child before adding it.
12. **Raw `function<>` callbacks** → no auto-cleanup, dangling risk. Use `Event<T>` + `EventListener` (RAII auto-disconnect on destruction).
13. **Drawing UI elements in parent draw()** → won't scroll, no hit testing. Make every UI element a RectNode child.
14. **LayoutMod relayout is only half automatic** → its setters (`setSpacing`, `setPadding`, `setMainAxis`…) relayout by themselves, but adding/removing children or resizing the node does not. Call `updateLayout()` after those.
15. **IBL/`Environment` on iOS Safari (wasm)** → auto-skipped. The IBL bake renders into cube-face render targets, which iOS/iPadOS Safari (both WebGPU & WebGL2) can't do without breaking the canvas swapchain (one frame then black/frozen; loop keeps running). So `loadProcedural()`/`loadFromHDR()` no-op on iOS → PBR falls back to flat hemisphere ambient + direct lights. Plain 2D FBOs, normal maps, shadows are fine; native, desktop web and Android web bake IBL normally. Don't rely on IBL reflections for cross-platform looks if you target iOS web.
16. **Depth test and blend modes** → blend pipelines default to depth test/write OFF; `enableDepthTest()` / `disableDepthTest()` switch it for the current and later blend modes (`isDepthTestEnabled()` to query), and the flag persists across frames and Fbo passes. `EasyCam::begin()` enables it and `end()` restores the previous state, so inside a camera scope `setBlendMode()` keeps depth. `Add` / `Screen` / `Multiply` / `Subtract` test depth without writing it; `Alpha` and `Disabled` write it (translucent `Alpha` too — draw opaque first, translucent back to front; nothing is sorted for you). The remaining trap: with the screen's default 3D pipeline (no camera, no `enableDepthTest()`), an explicit `setBlendMode()` swaps in a depth-less blend pipeline and geometry then draws in submission order (a box's back face over its front) — call `enableDepthTest()` after it. Call `disableDepthTest()` before a HUD or text overlay so it draws on top. See graphics.md § Blend Modes.
17. **`random()` collides with POSIX** → use `tc::random(min, max)` explicitly (there is no `randomf`). Unqualified `random()` can resolve to the C library function and compile to the wrong thing silently.
18. **EasyCam starts at elevation 0 (true side view)** → flat scenes (orbits, ground planes) look like a line on first launch. Set an initial angle explicitly: `cam.setElevation(...)` / `cam.setAzimuth(...)`.
19. **EasyCam and clickable nodes share the mouse** → `enableMouseInput()` starts an orbit on a left-press only *after* the App and the node tree had their chance: a press a node consumes (handler returns `true`) never reaches the camera, and a press nobody consumes orbits. So make clickable nodes consume their press. To keep plain drags away from the camera entirely, use `cam.setOrbitMouseButton(MouseButton::Right)` or `cam.setDragModifier(EasyCam::Modifier::Shift)`. Debug trick: `tc_get_selected_node` after an MCP `tc_mouse_click` — null selection on a known RectNode is a clue to check hit testing (`enableEvents()`, size, draw order).
20. **Hand-rolling JSON/XML parsing** → core already bundles `tc::Json` (nlohmann/json) and `tc::Xml` (pugixml), both included via `<TrussC.h>`. Use `loadJson/parseJson` and `loadXml/parseXml` — never scan strings for `"key":`. See [utils.md](utils.md).
