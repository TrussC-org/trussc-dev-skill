# Verifying TrussC Apps

A native TrussC app can serve MCP itself: screenshots, video, input injection, the
node tree, logs, the profiler, ImGui widgets and your own state tools, over HTTP on
loopback. Use it instead of guessing. "It compiles" is not verification.

## Verdicts

| Verdict | Meaning |
|---------|---------|
| **COMPLETE** | Every acceptance criterion verified (test, inspected screenshot, driven interaction, state read) |
| **COMPLETE WITH NOTES** | Works, with caveats the user should know (an untested edge case, a warning) |
| **BLOCKED** | Could not verify, or verification failed. Say why and what you tried |

- Not run is neither pass nor fail: list unverified criteria explicitly.
- More than half of the criteria unverified → BLOCKED.
- Never COMPLETE on a successful build alone.

## Evidence

| Change | Evidence | Level |
|--------|----------|-------|
| Logic, data, algorithm | Test run, or driven interaction plus state read (`get_state`, node tree) | blocking |
| Visual (drawing, layout, color) | Screenshot, actually inspected | blocking |
| UI interaction | Driven walkthrough (ImGui or input tools) plus screenshot or state | blocking |
| Motion | Recording, or screenshots at several moments | blocking |
| Performance | `tc_get_health` fps and a `tc_get_profile` read, before and after | blocking |
| Lifecycle (start, quit, resize) | Launch, run a few seconds, screenshot, clean quit | blocking |
| Config or asset path | Smoke run: launches, asset visible | advisory |
| Comments, docs | Build passes | — |

**Proportional effort**: a 30-line sketch needs a build and one inspected
screenshot. A multi-screen app needs each criterion driven. Don't spend twenty steps
on a color change, and don't sign off on a UI flow with one screenshot.

**Inspecting images**: a saved screenshot is evidence only after you looked at it with
your image-viewing ability. **Without image input**, use numbers instead:
`tc_get_node_tree` (positions, sizes, colors, visibility), a custom `get_state` tool,
`tcx_imgui_get_widgets` values, `tc_get_logs`. Say in the report that the visual
look itself was not inspected; for purely visual criteria that is COMPLETE WITH
NOTES at best.

## Step order

1. Build: `trusscli build --mcp` (after `trusscli update` if files were added).
2. Launch with a fixed port and wait for the listener.
3. `initialize`, then `tools/list` / `tc_get_health` to see the access level.
4. Screenshot and inspect.
5. Read the node tree or app state.
6. Drive input (ImGui by label first, raw mouse/keys second), then screenshot or
   state again.
7. Logs on anything odd; profiler for performance.
8. Quit the app (`tc_quit`, else kill the PID).
9. Report.

## Launch and connect

```bash
TRUSSC_MCP_PORT=8080 trusscli run --mcp            # builds, launches, Control access
```

Or launch the binary from `trusscli build --mcp` directly (keep the PID for cleanup):

```bash
# macOS: bin/myApp.app/Contents/MacOS/myApp   Linux: bin/myApp   Windows: bin/myApp.exe
TRUSSC_MCP_PORT=8080 ./bin/myApp > /tmp/app.log 2>&1 &
APP_PID=$!
for i in $(seq 50); do grep -q "HTTP server listening on" /tmp/app.log && break; sleep 0.2; done
```

If your agent has an MCP client, point it at `http://127.0.0.1:8080/mcp` and call the
tools directly. Otherwise define this helper once and use it for every call below:

```bash
PORT=8080
mcp() {  # usage: mcp <tool> [json-arguments]
  local args="${2:-}"; [ -z "$args" ] && args='{}'
  curl -s -X POST "http://127.0.0.1:$PORT/mcp" -H 'Content-Type: application/json' \
    -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"tools/call\",\"params\":{\"name\":\"$1\",\"arguments\":$args}}"
}
curl -s -X POST "http://127.0.0.1:$PORT/mcp" -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":0,"method":"initialize","params":{}}'     # once
mcp tc_get_health
```

Facts:

- The path is `/mcp`; posting to `/` returns 404. JSON-RPC 2.0 over POST. MCP never
  uses stdout.
- Without `TRUSSC_MCP_PORT` the OS picks a port; it is logged at Notice level as
  `HTTP server listening on http://...` (stdout or `TRUSSC_LOG_FILE`; not stderr).
- A window and graphics session are required. No OS screen-capture permission is
  needed: the app captures its own framebuffer. Never use `screencapture`, OBS,
  QuickTime or an ffmpeg screen grab (GPU windows capture black or wrong).
- **Linux without a desktop**: `trusscli run --mcp --session labwc` (or `x11`), or
  run the binary under Xvfb (`xvfb-run -a ./bin/myApp`).
- Web builds have no listener. On a flaky macOS GUI launch see § Fallback.

## Access levels

Levels are **Public < ReadOnly < Control**.

| Build / start | Listener | Access |
|---|---|---|
| `trusscli build --mcp` / `run --mcp` (dev build) | starts on launch | Control |
| ordinary build + `mcp::setToolLevel(...)` in `setup()` | starts on launch | what the code grants |
| ordinary build + only `TRUSSC_MCP=1` or `TRUSSC_MCP_PORT` | loopback `tc_get_health` only | Public |
| ordinary build, nothing set | none | — |

- A build without `--mcp` turns the dev switch off again. Ship ordinary builds.
- `TRUSSC_MCP=0` prevents any listener, dev builds included.
- Screenshots, recording, node tree reads and logs need ReadOnly. Input, node writes,
  ImGui actions, the profiler and `tc_quit` need Control.
- In an ordinary build, `mcp::setToolLevel(mcp::ToolLevel::Control)` in `setup()` opens
  the listener and grants Control. Prefer the dev build for temporary checks; if you
  add a code grant, say so in the report.
- Registering tools never opens the listener. `mcp::startHttpServer(port, host, token)`
  chooses address and token before `setToolLevel()`; a non-loopback bind needs a token.
  `TRUSSC_MCP_HOST` / `TRUSSC_MCP_TOKEN` work in dev builds only.
- Deprecated (removal in v1.0.0): `registerInspectionTools()`,
  `registerControlTools()`, `registerDebuggerTools()`. They grant a level but do not
  open the listener. Use `setToolLevel()`.

**Windows**: most tools take an optional `window` (a positive id from
`tc_list_windows`). With two or more windows open it is required.
**Coordinates**: mouse `x`, `y` are window points, top-left origin. Divide
screenshot pixel coordinates by the window's `dpiScale` on HiDPI displays.

## Tools

Arguments are discoverable with `tools/list`; only the essentials are noted.

**Capture (ReadOnly)**
- `tc_get_screenshot`: the image inline (optional `format`, `width` for a smaller
  copy, `window`).
- `tc_save_screenshot {"path": ...}`: writes a file; the reply arrives after the
  file is written. Forces a frame, so it works on an idle event-driven app. An
  occluded window fails at once.
- `tc_start_recording` / `tc_stop_recording`: video with the platform encoder
  (`path`, `duration` seconds to stop by itself, `fps`, `codec`).
- `tc_save_audio_capture {"path": ...}`: last `seconds` of audio output as WAV. History
  is capped at about 2 seconds; use `AudioRecorder` in the app for longer.
- `tc_get_audio_state`, `tc_get_audio_spectrum`: audio diagnostics and spectrum.
- `tc_list_windows`, `tc_list_images`, `tc_list_fbos`, `tc_get_status`,
  `tc_get_status_image`, `tc_get_alerts`: inventory and app-published status.

**Scene graph**
- `tc_get_node_tree` (ReadOnly): `{type, name, id, members, derived, mods, children}`
  per node. `depth` (default 2, `-1` all, `0` the node only), `id` to drill in,
  `includeClasses` for class counts of the whole subtree. `childCount` marks cut-off
  children.
- `tc_set_node_members` (Control): write `members` of node `id` (or of an attached Mod
  via `mod`). The reply lists `applied`, `skipped`, `readOnly`, `unknown`: check
  `unknown`, a misspelled member lands there, not in an error.
- `tc_get_selected_node` / `tc_select_node`: the selection shared with tcxNodeInspector.

Encoding: Vec3 `[x,y,z]`, Color `[r,g,b,a]` (0–1), enums as label strings, `rotation`
in radians (`rotationDeg` is the derived degree view). Framework types appear with
their namespace (`trussc::RectNode`). Name your nodes (`setName`) so the tree is
readable.

**Input (Control)**
- `tc_mouse_click {x, y}` (optional `button`: 0 left, 1 right, 2 middle; modifiers).
- `tc_mouse_press` / `tc_mouse_move` / `tc_mouse_release`, `tc_mouse_scroll {dx, dy}`.
- `tc_key_press` / `tc_key_release {key}`: key codes, letters uppercase (`'A'` = 65),
  Space 32, Esc 256, Enter 257, arrows 262–265.
- `tc_type_text {text}`: UTF-8 character input for text fields.
- `tc_set_window`: move, resize, fullscreen.

**Drag recipe**: `tc_mouse_press(x0, y0)` → `tc_mouse_move(x, y, button: 0)` in
several steps → `tc_mouse_release(x1, y1)`. `tc_mouse_click` cannot drag: its press and
release arrive in the same instant.

**Other**
- `tc_get_logs` (ReadOnly): `level`, `contains`, `last`, `since`. Recent lines only;
  for a full record set `TRUSSC_LOG_FILE=/path/app.log`.
- `tc_get_profile` (Control): `{"action":"start"}`, exercise the slow part,
  `{"seconds":5,"topN":15}`, then `{"action":"stop"}`. Lists functions, nodes, classes.
  Not in Release / MinSizeRel builds (remember: the build type sticks), not on web;
  hot-reload builds skew the numbers.
- One-shot profile without MCP or app code (v0.9.2+):
  `TRUSSC_PROFILE_CAPTURE_DURATION=15 TRUSSC_PROFILE_CAPTURE_DELAY=5 TRUSSC_PROFILE_CAPTURE_PATH=./profiles ./myApp`.
  Writes one JSON with the same content as `tc_get_profile` (`complete` says whether
  the whole duration was captured). DELAY 0 includes `setup()`. A PATH ending in
  `.json` is the exact file; anything else is a folder (default `getUserDataPath()`).
  Release builds log a warning and ignore it.
- `tc_quit` (Control).

## ImGui apps: drive by label

With tcxImGui (`tcx::imgui::setup()` in `setup()`), prefer these over pixel clicks:
they find widgets by label, independent of layout, and set exact values.

- `tcx_imgui_get_widgets` (ReadOnly): widgets drawn in the last frame with label,
  panel, type, value. Sliders and drags are `input`. Collapsed sections hide their
  widgets: click the header first.
- `tcx_imgui_click {label}`, `tcx_imgui_checkbox {label, value}`,
  `tcx_imgui_input {label, text}` (Control). `text` is JSON for value widgets
  (`"0.85"`, `"[0.8,0.2,0.1]"`); no clamping to the slider range. Add `window` when a
  label repeats.
- `tcx_imgui_get_touched` / `tcx_imgui_reset_touched`: values a person edited by hand,
  for baking into source.

Every slider you add to a debug panel is a value an agent can set exactly. Run ImGui
apps at a fixed frame rate (runtime.md).

## Live tuning (no rebuilds)

```
run --mcp → screenshot → read node tree → tc_set_node_members (or tcx_imgui_input)
          → screenshot → repeat → bake final values into the C++ source → rebuild once
```

Changes made over MCP are lost on restart by design. After baking, rebuild with
`--mcp` and take one confirming screenshot.

To tune your own variables, reflect them. Base `Node` reflects `pos`, `rotation`,
`scale`, `visible`, `active` (plus derived `globalPos`, `rotationDeg`); `RectNode`
adds `size`, `clipping`.

```cpp
struct Enemy : Node {
    float hp = 100;
    bool isAlive() const { return hp > 0; }
    TC_REFLECT(Enemy, Node) {            // (Self, DirectBases...)
        TC_VALUE(hp)                     // plain member, editable
        TC_VALUE(alive, isAlive)         // getter only: read-only
    }
};
```

A third argument names a setter (`TC_VALUE(speed, getSpeed, setSpeed)`). Supported:
float, int, bool, string, Vec2, Vec3, Color, enums (`TC_ENUM_LABELS` for names).
Mods reflect the same way; LayoutMod and TweenMod already do.

## Custom state tools (strongest evidence for logic)

```cpp
mcp::tool("get_state", "Current game state")
    .level(mcp::ToolLevel::ReadOnly)
    .bind([this]() { return json{{"score", score}, {"phase", (int)phase}}; });
```

A small read-only `get_state` turns "the screenshot looks right" into "the state is
right". Without `.level()` a tool is Public: declare ReadOnly or Control. Only the
`tc_` prefix is reserved (addons use `tcx_<addon>_*`).

## Fallback

If the GUI launch idles (window but no frames, MCP silent; seen on macOS):

1. Kill the process and retry once.
2. Move the logic under test into plain functions and run them from a console
   `main` or a headless app (`Pixels`, math and data types need no window).
3. If visual checks stay impossible, report COMPLETE WITH NOTES or BLOCKED. Never
   quietly downgrade to "the build passed".

## Report

```
Verdict: COMPLETE | COMPLETE WITH NOTES | BLOCKED

| Criterion | Method | Result |
|-----------|--------|--------|
| Clicking Start begins the game | tcx_imgui_click "Start" + get_state | PASS |
| Score renders top-right | tc_save_screenshot, inspected | PASS |
| Handles the 0-item case | not run | UNVERIFIED |

Notes: caveats, screenshot paths, code grants added, anything to look at.
```
