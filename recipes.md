# Recipes — short canonical snippets

Each recipe is in the tcApp form that `trusscli new` creates: the `// tcApp.h`
block holds members to add to `class tcApp`, the `// tcApp.cpp` block holds method
bodies. The generated `tcApp.h` already declares `setup`, `update`, `draw`, the key /
mouse handlers, `windowResized`, `filesDropped` and `exit`; anything else a recipe
uses (such as `audioOut`) is declared in its `tcApp.h` block. Both files already
have `#include <TrussC.h>`, `using namespace std;` and `using namespace tc;`.

Every snippet compiles against TrussC `main`. For anything beyond these, look the
name up (see SKILL.md § Look things up) instead of guessing from openFrameworks.

## Shapes, color, stroke

```cpp
// tcApp.cpp
void tcApp::draw() {
    clear(0.1f);                              // background, 0-1 gray
    setColor(1.0f, 0.4f, 0.2f);               // RGB in 0-1, not 0-255
    drawRect(40, 40, 200, 120);               // filled by default (x, y = top left)
    setColor(colors::cornflowerBlue);
    drawCircle(400, 100, 60);                 // x, y = center
    noFill();                                 // outline mode: always 1 px
    drawRect(40, 200, 200, 120);
    setStrokeWeight(6);                       // thick lines: stroke functions only
    drawStroke(300, 200, 500, 320);
}
```

`setStrokeWeight()` affects `drawStroke()`, `beginStroke()` / `vertex()` /
`endStroke()` and `Path::drawStroke()`; `noFill()` outlines and `drawLine()` stay 1 px.
A thick circle outline is a `Path`:

```cpp
// tcApp.cpp
void tcApp::draw() {
    Path ring;
    ring.arc(Vec2(300, 300), 80, 0, TAU);
    ring.close();
    setStrokeWeight(8);
    ring.drawStroke();
}
```

## Time-based animation with rotation

```cpp
// tcApp.cpp
void tcApp::draw() {
    clear(0.1f);
    float t = getElapsedTimef();              // seconds since start
    translate(getWindowWidth() / 2, getWindowHeight() / 2);
    rotate(t * TAU * 0.25f);                  // radians: a quarter turn per second
    drawRect(-50, -50, 100, 100);
}
```

Degrees only through the `Deg` names: `rotateDeg(45)`. For per-frame motion in
`update()`, scale by `getDeltaTime()`.

## Mouse and key input

```cpp
// tcApp.h
Vec2 clickPos;
bool showHelp = false;
```

```cpp
// tcApp.cpp
void tcApp::mousePressed(const MouseEventArgs& e) {
    if (e.button == MouseButton::Left) clickPos = e.pos;   // enum, not 0/1/2
}
void tcApp::keyPressed(int key) {
    if (key == 'H') showHelp = !showHelp;     // letters are UPPERCASE key codes
    if (key == KEY_ESCAPE) exitApp();
}
```

Inside a Node, override `onMousePress(const MouseEventArgs& e)` instead (local
coordinates, return `true` to consume); see "RectNode child" below.

## Load and draw an image

```cpp
// tcApp.h
Image photo;
```

```cpp
// tcApp.cpp
void tcApp::setup() {
    if (!photo.load("images/photo.jpg")) logError() << "photo missing";  // bin/data/images/
}
void tcApp::draw() {
    clear(0.0f);
    photo.draw(0, 0, photo.getWidth() / 2, photo.getHeight() / 2);
}
```

`photo.loadAsync(path)` decodes on a worker; listen to `photo.onLoad` for the result.

## Edit pixels

From v0.9.2 a loaded `Image` is Dynamic: `setColor()` then one `update()` uploads the
edits. Before v0.9.2 `load()` made an immutable texture and `update()` uploaded nothing.
The version-independent way: edit `Pixels`, then upload once:

```cpp
// tcApp.h
Pixels pix;
Texture tex;
```

```cpp
// tcApp.cpp
void tcApp::setup() {
    pix.load("images/photo.jpg");
    for (int y = 0; y < pix.getHeight(); y++)
        for (int x = 0; x < pix.getWidth(); x++) {
            Color c = pix.getColor(x, y);
            pix.setColor(x, y, Color(1 - c.r, 1 - c.g, 1 - c.b, c.a));   // invert
        }
    tex.allocate(pix);
}
void tcApp::draw() {
    tex.draw(0, 0);
}
```

For pixels that change every frame, use `Image::allocate(w, h)` (dynamic texture),
then `setColor()` and one `update()` per frame.

## Save an image

```cpp
// tcApp.h
Pixels pix;
Fbo fbo;
```

```cpp
// tcApp.cpp
void tcApp::keyPressed(int key) {
    if (key == 'S') saveScreenshot("shot.png");          // whole window, written after the frame
    if (key == 'P') pix.save("edited.png");              // CPU pixels (any thread)
    if (key == 'F') fbo.save("offscreen.png");           // an Fbo's contents
}
```

Relative paths go to the data folder (`bin/data/`). Saves return a `SaveResult`
(`if (!pix.save(...)) ...`).

## Fbo offscreen drawing (and resize)

```cpp
// tcApp.h
Fbo fbo;
```

```cpp
// tcApp.cpp
void tcApp::setup() {
    fbo.allocate(getWindowWidth(), getWindowHeight());
}
void tcApp::draw() {
    fbo.begin(0.0f, 0.0f, 0.0f, 1.0f);        // clears to the given color
    drawCircle(getMouseX(), getMouseY(), 40);
    fbo.end();
    fbo.draw(0, 0);
}
void tcApp::windowResized(int width, int height) {
    fbo.allocate(width, height);              // reallocate (contents are lost)
}
```

`fbo.begin()` without a color keeps the previous contents (trails). Read back with
`fbo.readPixels(pixels)` after `end()`, never inside.

## Font text

```cpp
// tcApp.h
Font font;
```

```cpp
// tcApp.cpp
void tcApp::setup() {
    font.load(TC_FONT_SANS, 24);              // platform font; TC_FONT_SANS_JA for Japanese
}
void tcApp::draw() {
    setColor(1.0f);
    font.drawString("Hello", 40, 60);
    font.drawString("Centered", getWindowWidth() / 2, 120, Direction::Center, Direction::Center);
}
```

`drawBitmapString(text, x, y)` needs no font but ignores rotation and scale: use it
for debug text only.

## Event listener kept as a member

```cpp
// tcApp.h
Event<int> scored;                            // emitter side: a public Event member
EventListener scoredListener;                 // listener side: keep it, or it disconnects
int total = 0;
```

```cpp
// tcApp.cpp
void tcApp::setup() {
    scoredListener = scored.listen([this](int& points) { total += points; });
}
void tcApp::keyPressed(int key) {
    int points = 10;
    scored.notify(points);                    // notify takes an lvalue (T&)
}
```

`listen()` is `[[nodiscard]]`: a dropped result disconnects at once and the lambda
never runs. `Event<void>` listeners take no argument.

## RectNode child with click handling

```cpp
// tcApp.h (above class tcApp)
class Card : public RectNode {
public:
    Card() { enableEvents(); setSize(120, 80); }    // events are opt-in
    void draw() override {
        setColor(hit ? colors::orange : colors::gray);
        drawRectFill();                       // local coords: (0,0) is the card's corner
    }
protected:
    bool onMousePress(const MouseEventArgs& e) override {
        hit = !hit;                           // e.pos is local
        return true;                          // consume
    }
    bool hit = false;
};
```

```cpp
// tcApp.cpp
void tcApp::setup() {
    auto card = make_shared<Card>();          // always make_shared
    card->setPos(100, 100);
    addChild(card);                           // in setup(), never in a constructor
}
```

## RectNodeButton

```cpp
// tcApp.h
EventListener startListener;
```

```cpp
// tcApp.cpp
void tcApp::setup() {
    auto button = make_shared<RectNodeButton>();     // events already enabled
    button->setRect(20, 20, 120, 40);
    button->label = "Start";
    startListener = button->mouseReleased.listen([this](MouseEventArgs& e) { logNotice() << "start"; });
    addChild(button);
}
```

It has no click event of its own: listen to the inherited `mousePressed` /
`mouseReleased`. Every mouse button presses it; check `e.button == MouseButton::Left`
when only the left button should act.

## Timers

```cpp
// tcApp.h
uint64_t blinkTimer = 0;
bool blinkOn = false;
```

```cpp
// tcApp.cpp
void tcApp::setup() {
    callAfter(2.0, [this]() { logNotice() << "two seconds passed"; });
    blinkTimer = callEvery(0.5, [this]() { blinkOn = !blinkOn; });
}
void tcApp::keyPressed(int key) {
    if (key == KEY_SPACE) cancelTimer(blinkTimer);
}
```

Every Node has these. They run from the update loop (main thread) and pause while
the node is inactive. Precise off-thread timers: `callEveryAsync` (see runtime.md).

## Data path

```cpp
// tcApp.cpp
void tcApp::setup() {
    fs::path p = getDataPath("levels/level1.json");  // bin/data/levels/level1.json
    if (!fileExists(p)) logWarning() << "missing " << p;
    string notes = loadTextFile("notes.txt");        // loaders resolve relative paths the same way
}
```

Never build paths from the current working directory: apps are launched from
anywhere, and macOS bundles keep data in `Contents/Resources/data/`.

## JSON load and save

```cpp
// tcApp.h
int highScore = 0;
```

```cpp
// tcApp.cpp
void tcApp::setup() {
    Json j;
    if (loadJson("save.json", j)) highScore = j.value("highScore", 0);  // missing file: keep 0
}
void tcApp::exit() {
    Json j;
    j["highScore"] = highScore;
    if (!saveJson(j, "save.json")) logError() << "save failed";
}
```

`Json` is nlohmann::json. `.value()` throws if the key exists with the wrong type:
wrap untrusted JSON in `try` / `catch`. More in utils.md.

## Audio output (sine) with thread-safe parameters

```cpp
// tcApp.h
void audioOut(AudioOutBuffer& buf) override;  // runs on the audio thread
atomic<float> frequency{440.0f};              // written by the UI, read by audio
double phase = 0.0;                           // audio thread only
```

```cpp
// tcApp.cpp
void tcApp::setup() {
    AudioEngine::getInstance().init();        // audioOut() alone does not start the engine (v0.9.2+ warns)
}
void tcApp::mouseMoved(const MouseMoveEventArgs& e) {
    frequency = 200.0f + e.pos.x;             // main thread
}
void tcApp::audioOut(AudioOutBuffer& buf) {
    double step = TAU * frequency.load() / buf.sampleRate;
    for (int i = 0; i < buf.frameCount; i++) {
        float v = 0.2f * (float)sin(phase);
        for (int c = 0; c < buf.channels; c++) buf.data[i * buf.channels + c] += v;  // ADD, don't overwrite
        phase = fmod(phase + step, TAU);
    }
}
```

No allocation, locks, logging or `AudioEngine` calls inside `audioOut()`. Pass
values with `atomic`, or a lock-free ring for blocks of samples.

## Additive blending

```cpp
// tcApp.cpp
void tcApp::draw() {
    clear(0.0f);
    setBlendMode(BlendMode::Add);             // overlaps get brighter
    setColor(1.0f, 0.3f, 0.1f, 0.6f);
    drawCircle(300, 300, 120);
    drawCircle(380, 300, 120);
    setBlendMode(BlendMode::Alpha);           // back to the default
}
```

In 3D, a blend mode change can drop depth testing: see graphics.md.

## Event-driven redraw (GUI and tool apps)

```cpp
// tcApp.h
int count = 0;
```

```cpp
// tcApp.cpp
void tcApp::setup() {
    setIndependentFps(60, EVENT_DRIVEN);      // update at 60, draw only on redraw()
}
void tcApp::mousePressed(const MouseEventArgs& e) {
    count++;
    redraw();                                 // without this the screen keeps the old frame
}
void tcApp::draw() {
    clear(0.15f);
    drawBitmapString("clicks: " + toString(count), 20, 20);
}
```

The default is continuous (VSYNC) drawing like openFrameworks. In event-driven mode,
call `redraw()` after anything that changes the picture: input, data, async loads,
timers. Don't use it while tcxImGui is on screen (see runtime.md).
