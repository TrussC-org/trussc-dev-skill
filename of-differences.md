# Different from openFrameworks

TrussC keeps many oF names, so code guessed from oF often compiles and then behaves
differently. This page lists those places. For a plain name map (`ofGetWidth` →
`getWindowWidth`, `ofMap` → `remap`, ...) see `docs/guides/TrussC_vs_openFrameworks.md`
in the TrussC checkout. If a name is in neither place, look it up (SKILL.md § Look
things up); don't guess.

## Project and structure

- **Include and namespace**: `#include <TrussC.h>`, everything in `tc` (addons in
  `tcx::<addon>`, e.g. `tcx::osc::Sender`). No `of` prefix: `drawRect`, `setColor`.
- **Entry point**: `TC_RUN_APP(tcApp, settings)` in `main.cpp`, not `ofRunApp`.
- **The App is a scene-graph root** (`App` is a `RectNode`). Build the app from Node
  children that draw themselves in local coordinates instead of drawing everything in
  `ofApp::draw()`. See architecture.md.
- **Tree work belongs in `setup()`**: `addChild()` in a constructor asserts. Nodes are
  created with `make_shared`.
- **Addons**: `tcx` prefix, added with `trusscli addon add tcxOsc`, not the
  projectGenerator. No ofxGui: use tcxImGui for debug panels, RectNode for product UI.

## Units and values

- **Colors are 0–1 floats**: `setColor(1.0f, 0.5f, 0.0f)`. From bytes:
  `Color::fromBytes(255, 128, 0)`; from hex: `Color::fromHex(0xFF8000)`. HSB hue is
  also 0–1, not 0–255.
- **`Color * s` scales alpha too**: darken with `Color(c.r * k, c.g * k, c.b * k, c.a)`.
- **`Color::lerp()` interpolates in OKLab** by default; `lerpRGB()` for oF results.
- **Angles are radians everywhere** (`rotate`, `setRot`, `drawArc`, camera FOV). Use
  `TAU` (full turn), `HALF_TAU`, `QUARTER_TAU`; `PI` is deprecated. Degrees only via
  `...Deg` names: `rotateDeg(45)`, `setupScreenPerspectiveDeg(60)`, `deg2rad()`.
- **`random()`** returns a float: `random(min, max)`, `random(max)`, or `tc::random()`
  for 0–1. An unqualified zero-argument `random()` collides with POSIX `random()`
  (an "ambiguous" compile error on Linux/macOS), so qualify that one.
- **`noise()` returns 0–1**; `signedNoise()` returns −1–1.
- **Time**: `getElapsedTime()` is a `double`; `getElapsedTimef()` is the float one.
  `getDeltaTime()` replaces `ofGetLastFrameTime()`.
- **The free functions `getWidth()` / `getHeight()` are deprecated**: use
  `getWindowWidth()` for the window, `getViewportWidth()` for the current target (an
  Fbo while it is bound). Inside a RectNode subclass (tcApp included), `getWidth()`
  is that node's own width and is fine.

## Input and events

- **Letter keys are uppercase key codes**: `if (key == 'A')`. `'a'` never matches.
  Special keys are `KEY_ESCAPE`, `KEY_LEFT`, `KEY_F1`, ... (not `OF_KEY_*`).
- **Mouse handlers take an args struct**: `mousePressed(const MouseEventArgs& e)` with
  `e.pos` (a `Vec2`) and `e.button` (`MouseButton::Left`, an enum class, not `0`).
- **In a node, mouse coordinates are local**; `e.globalPos` is the window position.
  A node must call `enableEvents()` to receive mouse events. Handlers return `true`
  to consume.
- **Events**: `Event<T>` + `EventListener`, not `ofAddListener`.
  `listen()` is `[[nodiscard]]`; store the returned listener as a member or it
  disconnects at once. `notify(x)` takes an lvalue, so `notify(5)` does not compile:
  ```cpp
  scoreListener = scored.listen([this](int& v) { total += v; });
  int points = 5;
  scored.notify(points);
  ```
- **Redraw can be event-driven**: the default is continuous drawing like oF, but GUI
  apps usually use `setIndependentFps(60, EVENT_DRIVEN)` and then must call `redraw()`
  after every visible change. See runtime.md.

## Drawing

- **No line width**: `ofSetLineWidth` has no equivalent. `drawLine()`, `noFill()`
  outlines and polylines are always 1 px. `setStrokeWeight(w)` affects only stroke
  calls:
  ```cpp
  setStrokeWeight(6);
  drawStroke(x1, y1, x2, y2);       // or beginStroke(); vertex(...); endStroke();
  ```
  For thick shape outlines, build a `Path` and call `drawStroke()` (recipes.md).
- **Fill and stroke are exclusive**: `fill()` / `noFill()` switch modes. To get both,
  draw the shape twice.
- **Clear explicitly**: call `clear(gray)` or `clear(r, g, b)` at the top of `draw()`
  (that is `ofBackground`).
- **Text is top-left aligned**: `Font::drawString()` and `drawBitmapString()` default
  to `Direction::Left, Direction::Top`, so `y` is the top of the text, not the
  baseline. Pass alignment as extra arguments.
- **`drawBitmapString` ignores rotation and scale** by default (screen-fixed). Pass
  `false` as the fourth argument to follow the matrix.
- **Styles reset per node**: each Node's `draw()` starts from the default style; set
  color and fill at the top of every `draw()`.
- **Blend and depth**: `BlendMode::Alpha` is the default. Without a camera, calling
  `setBlendMode()` in a 3D scene drops depth testing until `enableDepthTest()`. Inside
  `EasyCam::begin()` / `end()` depth stays on. See graphics.md.
- **`EasyCam` starts at elevation 0** (a pure side view): flat scenes look like a line.
  Set `cam.setElevation(...)` in `setup()`.
- **`drawBox()` has no zero-argument form**: `drawBox(size)` or `drawBox(w, h, d)`.

## Images, pixels, files

- **`Pixels`, `Image`, `Texture` cannot be copied**: `std::move()` or `.clone()`.
- **Edits need `update()`**: `setColor()` changes CPU pixels only; call `update()` once
  after the edits. From v0.9.2 a loaded image is Dynamic, so this works on `load()`ed
  images too. Before v0.9.2 `load()` made an immutable texture and `update()` uploaded
  nothing (recipes.md § Edit pixels).
- **GPU objects are main-thread only** (`Image`, `Texture`, `Fbo`, `Font`). Decode in
  the background with `Pixels` or `Image::loadAsync()`.
- **`Fbo::begin()` does not clear**; `begin(r, g, b, a)` clears to that color.
  Read back with `readPixels()` after `end()`.
- **Data path**: `getDataPath("x.png")` replaces `ofToDataPath`. Every loader resolves
  relative paths through it (`bin/data/`, or `Contents/Resources/data/` in a macOS
  bundle), never through the working directory.

## Threads and audio

- **`Thread` subclasses wait in their own destructor**: `~MyThread() { waitForThread(); }`.
  `stopThread()` (the oF `exit()` habit) does not wait.
- **Audio**: override `audioOut(AudioOutBuffer& buf)` and **add** to `buf.data`
  (other sounds are already mixed in). Call `AudioEngine::getInstance().init()` in
  `setup()`; the override alone does not start the engine. No `ofSoundStream`.
