# TrussC Node System Reference

## Node (Base Class)

All scene objects inherit from Node. Nodes form a tree (scene graph).

### Lifecycle

```cpp
virtual void setup();      // Called once, when the node joins a live tree
virtual void update();     // Every frame
virtual void draw();       // Render this node
virtual void cleanup();    // On destroy
```

`setup()` runs **inside `addChild()`** when the parent is already set up in a live tree
(the same goes for a Mod's `setup()` in `addMod()`). Otherwise it runs later, together
with the parent. So set a child's values *before* `addChild()` if its `setup()` reads them.

### Children

```cpp
addChild(Ptr child, bool keepGlobalPosition = false);
insertChild(size_t index, Ptr child, bool keepGlobalPosition = false);
removeChild(Ptr child);
removeAllChildren();
getParent();
getChildren();              // vector<Ptr>, a copy: safe to iterate while changing the tree
getChildCount();
indexOfChild(child.get());  // -1 if not a child
getChildIndex();            // this node's index in its parent, -1 without a parent
```

When `keepGlobalPosition=true`, child's screen position is preserved when reparenting.

**addChild to a new parent automatically removes from old parent.**

### Z-order (sibling stacking)

Children draw in their list order — first added is drawn first, last added is drawn on top. There is no separate z-index; reorder the list instead:

```cpp
node->moveToFront();        // → end of parent's child list, drawn on top
node->moveToBack();         // → beginning of list, drawn beneath siblings
```

- Both are no-ops if the node has no parent or is already at the target end.
- Cost is O(n) over siblings (`std::rotate`, no reallocation). Fine for typical UI counts; avoid calling every frame on huge sibling lists.
- Only reorders within one parent. To lift a node above an unrelated subtree, reparent with `addChild(node, /*keepGlobalPosition=*/true)`.
- Common pattern: bring a clicked card / dragged item to the top inside `onMousePress` before returning `true`.

### State

```cpp
setActive(bool);            // false: update/draw/events all skipped for the whole subtree
isActive();
setVisible(bool);           // false: this node AND its descendants are not drawn and
                            //        cannot be hit by the mouse; update() and timers keep running
isVisible();
destroy();                  // Mark for deferred removal (see below)
isDead();                   // true if destroy() was called
enableEvents();             // Required for mouse events
disableEvents();
isEventsEnabled();
isMouseOver();              // O(1), updated each frame
setName("scoreLabel");      // shows up in tc_get_node_tree and the inspector
```

`getActive()` / `getVisible()` are deprecated (removed in v1.0): use `isActive()` / `isVisible()`.

Callbacks:
```cpp
virtual void onActiveChanged(bool active);
virtual void onVisibleChanged(bool visible);
virtual void onChildAdded(Ptr child);
virtual void onChildRemoved(Ptr child);
```

### Destroying Nodes

`removeChild()` erases the child at once (then calls `onChildRemoved`). The framework
iterates over snapshots and `getChildren()` returns a copy, so removing during a loop
does not corrupt the list, but a removed node is still referenced by whatever holds its
`shared_ptr`. To delete a node for good, prefer `destroy()`:

```cpp
child->destroy();  // Marks as dead; the parent removes it at the start of its next update
```

- `destroy()` sets a dead flag — `isDead()` returns true immediately
- It only sets a flag, so it is safe to call from **any thread** (network / async / audio callbacks)
- The parent sweeps dead children at the start of its next `updateTree()`
- `isDead()` is useful for skipping already-destroyed objects in your own logic
- `cleanup()` is called on the node when it's actually removed

**Pattern:**
```cpp
// In update — safe to mark for removal
for (auto& child : getChildren()) {
    if (shouldRemove(child)) {
        child->destroy();  // Safe — removed at the parent's next update
    }
}

// Filter dead objects in your own containers
if (someNode && !someNode->isDead()) {
    // still valid
}
```

### Transform

```cpp
// Position
setPos(float x, float y, float z = 0);
setPos(Vec3 pos);
setX(float); setY(float); setZ(float);
getPos();  getX();  getY();  getZ();

// Rotation (radians)
setRot(float radians);      // 2D Z-axis rotation
getRot();
setEuler(float pitch, float yaw, float roll);  // 3D
getEuler();

// Scale
setScale(float uniform);
setScale(float sx, float sy, float sz = 1);
getScale();
```

### Coordinate Conversion

```cpp
// Vec3 overload (preferred)
Vec3 localToGlobal(const Vec3& local);
Vec3 globalToLocal(const Vec3& global);

// Out-param overload (legacy)
void globalToLocal(float gx, float gy, float& lx, float& ly);
void localToGlobal(float lx, float ly, float& gx, float& gy);

getMouseX();  getMouseY();       // Mouse in local space
getPMouseX(); getPMouseY();      // Previous frame
getLocalMatrix();                // Cached
getGlobalMatrix();               // Includes parents
```

### Mouse Events (override, return true to consume)

```cpp
virtual bool onMousePress(const MouseEventArgs& e);
virtual bool onMouseRelease(const MouseEventArgs& e);
virtual bool onMouseMove(const MouseMoveEventArgs& e);   // or onMouseMove(Vec2 local)
virtual bool onMouseDrag(const MouseDragEventArgs& e);
virtual bool onMouseScroll(const ScrollEventArgs& e);    // or onMouseScroll(Vec2 local, Vec2 scroll)
virtual void onMouseEnter();
virtual void onMouseLeave();
```

`e.pos` is in this node's local space, `e.globalPos` in screen space, and `e.button` is a
`MouseButton` (`MouseButton::Left` / `Right` / `Middle`), not an int:

```cpp
bool onMousePress(const MouseEventArgs& e) override {
    if (e.button != MouseButton::Left) return false;   // not ours: let it bubble
    dragStart = e.pos;
    return true;                                        // consume
}
```

The old `onMousePress/Release/Drag(Vec2 local, int button)` forms are **deprecated**
(removed in v1.0, and they log a warning once at runtime). Don't write new code with them.

Press, release, move and scroll **bubble**: returning `false` hands the event to the parent
chain. The node that consumes the press becomes the grab target for the drag and release.

### Hit Testing

```cpp
virtual bool hitTest(Vec2 local);                              // 2D
virtual bool hitTest(const Ray& localRay, float& outDistance); // 3D, ray in local space
```

A plain `Node` returns false from both, so it never receives mouse events. `RectNode`
implements both for its rectangle (and only when `enableEvents()` was called). Override
them for other shapes (a circle, a 3D object).

### Keyboard Events (broadcast to all active nodes)

```cpp
virtual bool onKeyPress(int key);                  // or onKeyPress(const KeyEventArgs& e)
virtual bool onKeyRelease(int key);                // or onKeyRelease(const KeyEventArgs& e)
```

The `KeyEventArgs` form also carries the modifiers and `isRepeat`. Override either one.

### Timers (public)

```cpp
uint64_t callAfter(double seconds, function<void()> cb);
uint64_t callEvery(double interval, function<void()> cb);
uint64_t callEveryCatchUp(double interval, function<void()> cb, int maxCatchUp);
void cancelTimer(uint64_t id);
void cancelAllTimers();
```

Timers are driven by the node's own update: they pause while the node is inactive.
`callEvery` fires once when it is late by several intervals; `callEveryCatchUp` fires once
per missed interval, at most `maxCatchUp` times per update (`<= 0` = no limit).
For timing that must not wait for a frame (sequencer clocks, LED/MIDI output) there are
`callAfterAsync` / `callEveryAsync` / `cancelAsyncTimer`: the callback runs on a
scheduler thread, so guard shared state and never draw from it. Not available on the web.

### Draw Hooks

```cpp
virtual void beginDraw();    // Before draw() + children
virtual void draw();         // Your rendering code
virtual void drawChildren(); // Default: draws all children
virtual void endDraw();      // After draw() + children (overlays)
```

Order: pushMatrix → beginDraw → **resetStyle** → draw → Mods' draw → drawChildren → **resetStyle** → endDraw → popMatrix

An invisible node skips `draw`, its Mods' `draw` and `drawChildren`; `beginDraw` / `endDraw` still run.

**Style Isolation:** `resetStyle()` is called automatically before `draw()` and `endDraw()`. Each Node starts from default style (white color, fill enabled, no stroke). Parent and sibling styles never leak — always call `setColor()` etc. at the start of your `draw()`.

---

## RectNode (extends Node)

2D rectangle with width/height and hit testing.

### Size

```cpp
setSize(float w, float h);
setSize(float size);         // Square
setSize(Vec2 size);
setWidth(float); setHeight(float);
getWidth(); getHeight(); getSize();
setRect(float x, float y, float w, float h);  // Position + size

virtual void onSizeChanged();  // Override for reactions
```

### Bounds

```cpp
getLeft();   // 0
getRight();  // width
getTop();    // 0
getBottom(); // height
```

### Clipping

```cpp
setClipping(bool enabled);   // Scissor clip children to bounds
isClipping();
```

### Event Members

```cpp
Event<MouseEventArgs> mousePressed;
Event<MouseEventArgs> mouseReleased;
Event<MouseDragEventArgs> mouseDragged;
Event<ScrollEventArgs> mouseScrolled;
```

These fire from RectNode's own handlers, so the owner of a RectNode can react without
subclassing it. Needs `enableEvents()`. RectNode consumes press / release / drag by
default; an override that returns `false` lets an ancestor take the gesture. If you
override `onMousePress` in a subclass and still want `mousePressed` to fire, call
`RectNode::onMousePress(e)`.

```cpp
auto box = make_shared<RectNode>();
box->setRect(20, 20, 120, 40);
box->enableEvents();
pressListener = box->mousePressed.listen([this](MouseEventArgs& e) {   // keep the listener
    if (e.button == MouseButton::Left) count++;
});
addChild(box);
```

### Drawing Helpers

```cpp
drawRectFill();              // Filled rect
drawRectStroke();            // Outline rect
drawRectFillAndStroke();     // Both
```

---

## RectNodeButton (extends RectNode)

A ready-made simple button: a filled rectangle that changes color on hover and press,
with an optional centered label (bitmap font). Events are enabled in its constructor.

```cpp
auto button = make_shared<RectNodeButton>();
button->setRect(20, 20, 120, 40);
button->label = "Start";
button->normalColor = Color(0.3f, 0.3f, 0.3f);   // public members; these are the defaults
button->hoverColor  = Color(0.4f, 0.4f, 0.5f);
button->pressColor  = Color(0.2f, 0.2f, 0.3f);
startListener = button->mouseReleased.listen([this](MouseEventArgs& e) { start(); });
addChild(button);

button->isPressed();   // true while held
```

It has no click event of its own: listen to the inherited `mousePressed` / `mouseReleased`.

---

## ScrollContainer

Scrollable container for content larger than viewport.

```cpp
setContent(Node::Ptr content);   // replaces the old content; content should be a RectNode
getContent();
getContentRect();                // content as RectNode*, or nullptr

// Scroll position
getScrollX(); getScrollY(); getScroll();
setScrollX(float); setScrollY(float); setScroll(float x, float y); setScroll(Vec2);

// Bounds
getMaxScrollX(); getMaxScrollY();
updateScrollBounds();        // Call when content size changes

// Settings
setHorizontalScrollEnabled(bool);  // Default: false
setVerticalScrollEnabled(bool);    // Default: true
setScrollSpeed(float);             // Default: 20.0
```

Constructor: `enableEvents()` + `setClipping(true)` by default. It draws nothing itself
(no background): draw one in the parent or in the content if you want it. The scroll
range is content size minus container size, so the content needs a real size.

---

## ScrollBar

Visual indicator for ScrollContainer.

```cpp
auto bar = make_shared<ScrollBar>(scrollContainer.get(), ScrollBar::Vertical);  // or ::Horizontal; default Vertical
scrollContainer->addChild(bar);   // the bar is a child of the container it shows

bar->updateFromContainer();       // Call in update()

setBarColor(Color);
setBarWidth(float);
setMargin(float);
```

Draggable. Auto-hides when no scrolling needed. Creating it is not enough: it must be
added with `addChild`, or nothing is drawn.

---

## LayoutMod (auto-layout)

Arrange children vertically or horizontally.

```cpp
auto layout = node->addMod<LayoutMod>(LayoutDirection::Vertical, 10.0f);  // direction, spacing
layout->setCrossAxis(AxisMode::Fill);    // Children fill perpendicular axis
layout->setMainAxis(AxisMode::Content);  // Parent shrinks to fit children
layout->setPadding(5);                   // also (vertical, horizontal) and (top, right, bottom, left)
layout->updateLayout();                  // Call after adding/removing children or resizing
```

AxisMode: `None` (no resize), `Fill` (stretch to parent), `Content` (parent fits children)

The setters return `LayoutMod&`, so they chain: `layout->setCrossAxis(AxisMode::Fill).setPadding(5);`

---

## TweenMod (animation)

```cpp
auto tween = node->addMod<TweenMod>();
tween->moveTo(100, 200)
     .scaleTo(2.0f)
     .duration(1.0f)
     .delay(0.5f)
     .ease(EaseType::Cubic, EaseMode::InOut)   // mode defaults to InOut
     .start();
doneListener = tween->complete.listen([this]() { /* done */ });   // keep the listener (a member)
```

Supports: moveTo/By/From, scaleTo/By/From, rotateTo/By/From (radians), quaternion rotation.

`EaseType`: `Linear`, `Quad`, `Cubic`, `Quart`, `Quint`, `Sine`, `Expo`, `Circ`, `Back`,
`Elastic`, `Bounce`. There is no `CubicInOut`: the direction is the second argument.
`listen()` returns an `EventListener`; if you drop it the listener disconnects at once and
the callback never runs.

---

## Event System

### Event<T> + EventListener (RAII)

**Always prefer Event/EventListener over raw `function<>` callbacks.** EventListener auto-disconnects on destruction, preventing dangling references.

```cpp
// === Emitter side: declare Event as public member ===
class MyWidget : public RectNode {
public:
    Event<int> clicked;              // Event with argument
    Event<void> doneEvent;           // Event without argument

    MyWidget() { enableEvents(); }

protected:
    bool onMousePress(const MouseEventArgs& e) override {
        clicked.notify(index_);      // Fire with arg (passed by reference)
        doneEvent.notify();          // Fire void event
        return true;
    }

private:
    int index_ = 0;
};

// === Listener side: store EventListener as member ===
class MyPanel : public RectNode {
public:
    MyPanel() {
        widget_ = make_shared<MyWidget>();
        // listen() returns EventListener — MUST be stored
        clickListener_ = widget_->clicked.listen([this](int& index) {
            handleClick(index);
        });
        // Or a member function, without a lambda:
        doneListener_ = widget_->doneEvent.listen(this, &MyPanel::onDone);
    }

    void setup() override { addChild(widget_); }

private:
    void handleClick(int index) {}
    void onDone() {}

    shared_ptr<MyWidget> widget_;
    EventListener clickListener_;   // RAII: auto-disconnects on destruction
    EventListener doneListener_;
};
```

### Key Rules

1. **Store the EventListener** — `listen()` is `[[nodiscard]]`; if the result is dropped or goes out of scope, the listener disconnects immediately and never fires
2. **Event<T> callback receives T&** (reference) — `listen([](bool& val) { ... })`
3. **Event<void> callback receives nothing** — `listen([]() { ... })`
4. **Member functions work too** — `listen(this, &MyClass::onThing)` with `void onThing(T&)` (or `void onThing()` for `Event<void>`)
5. **notify(arg)** fires all listeners from a snapshot of the list — adding or removing listeners during notify is safe
6. **Multiple listeners per event** — `listen()` can be called multiple times, all fire on notify
7. **Threads** — `notify()` may be called from any thread and runs listeners on that thread. Pass `Deliver::Main` (`listen(fn, Deliver::Main)`) to have a listener run on the main thread instead

### Chaining Events (bubbling up)

Widgets fire events → parent listens and re-fires its own events:

```cpp
// The panel listens to its child toggle and re-fires as its own event
toggleListener_ = toggle_->changed.listen([this](bool& on) {
    changed.notify(on);  // Bubble up to whoever listens to the panel
});
```

### Built-in Node Events

```cpp
// RectNode has built-in events (use alongside override methods):
Event<MouseEventArgs> mousePressed;
Event<MouseEventArgs> mouseReleased;
Event<MouseDragEventArgs> mouseDragged;
Event<ScrollEventArgs> mouseScrolled;
```

### Event Args

```cpp
enum class MouseButton { Left, Right, Middle, None };

struct MouseEventArgs     { Vec2 pos, globalPos; MouseButton button; bool shift, ctrl, alt, super; };
struct MouseMoveEventArgs { Vec2 pos, globalPos, delta, globalDelta; bool shift, ctrl, alt, super; };
struct MouseDragEventArgs { Vec2 pos, globalPos, delta, globalDelta; MouseButton button; bool shift, ctrl, alt, super; };
struct ScrollEventArgs    { Vec2 pos, globalPos, scroll; bool shift, ctrl, alt, super; };
struct KeyEventArgs       { int key; bool isRepeat, shift, ctrl, alt, super; };
struct ResizeEventArgs    { int width, height; };
```

- `pos` is local to the receiving node (equal to `globalPos` at app level); `globalPos` is the screen position.
- `button` is a `MouseButton`: compare with `MouseButton::Left`, not `0`.
- The mouse and key structs also have `bool consumed` (set it in a listener to stop lower-priority listeners) and the older flat fields (`x`, `y`, `deltaX`, `scrollY`, ...), which mirror the `Vec2` ones.

---

## UI Widget Design Patterns

**Reference code in the TrussC repo: `examples/node/` (`uiExample`, `scrollContainerExample`, `layoutModExample`).**

### Rule: Every UI element is a RectNode child

Never draw UI elements (text, buttons, separators) directly in a parent's `draw()`. They won't scroll, won't receive events, and become unmaintainable.

```cpp
// BAD: drawing text in parent's draw()
void draw() override {
    drawBitmapString("Label", 10, 20);  // Won't scroll, no hit testing
}

// GOOD: text as a child RectNode
class TextLabel : public RectNode {
public:
    TextLabel(const string& text, Font* font) : text_(text), font_(font) {}
    void draw() override {
        setColor(0.9f);
        font_->drawString(text_, 8, getHeight() / 2, Direction::Left, Direction::Center);
    }
private:
    string text_;
    Font* font_;
};
content_->addChild(make_shared<TextLabel>("Label", &font_));
```

### Constructor vs setup() initialization

```
Constructor: create shared_ptr members, set sizes, wire Event listeners
setup():     addChild() calls only (requires shared_ptr to be complete)
```

Members used in `setSize()` / `update()` MUST be initialized in the constructor, because `setSize()` can be called before `setup()` runs.

`addChild()` in a constructor asserts: `weak_from_this()` is empty until `make_shared` returns.

### Panel Pattern (ScrollContainer + LayoutMod)

```cpp
class MyPanel : public RectNode {
public:
    MyPanel() {
        scrollContainer_ = make_shared<ScrollContainer>();
        content_ = make_shared<RectNode>();
        scrollBar_ = make_shared<ScrollBar>(scrollContainer_.get(), ScrollBar::Vertical);

        // LayoutMod: auto-stack children vertically
        contentLayout_ = content_->addMod<LayoutMod>(LayoutDirection::Vertical, 2.0f);
        contentLayout_->setCrossAxis(AxisMode::Fill);    // children width = parent
        contentLayout_->setMainAxis(AxisMode::Content);  // parent height = sum of children
        contentLayout_->setPadding(9, 0, 12, 0);         // top, right, bottom, left

        // Create widgets here...
    }

    void setup() override {
        addChild(scrollContainer_);
        scrollContainer_->setContent(content_);
        scrollContainer_->addChild(scrollBar_);   // the bar lives in the container
        content_->addChild(widget1_);
        content_->addChild(widget2_);
        contentLayout_->updateLayout();           // after adding children
    }

    void setSize(float w, float h) override {
        RectNode::setSize(w, h);
        scrollContainer_->setRect(0, 0, w, h);
        content_->setWidth(w - 12);  // scrollbar space
        contentLayout_->updateLayout();  // Must call manually after size change
    }

    void update() override {
        scrollContainer_->updateScrollBounds();
        scrollBar_->updateFromContainer();
    }

    void draw() override {
        // Only non-scrolling elements (background, border)
        setColor(0.09f, 0.09f, 0.11f);
        drawRectFill();
    }

private:
    shared_ptr<ScrollContainer> scrollContainer_;
    shared_ptr<RectNode> content_;
    shared_ptr<ScrollBar> scrollBar_;
    LayoutMod* contentLayout_ = nullptr;
    shared_ptr<RectNode> widget1_, widget2_;
};
```

### LayoutMod notes

- The setters (`setSpacing`, `setPadding`, `setCrossAxis`, `setMainAxis`, `setDirection`) and the Mod's own `setup()` re-run the layout themselves
- It is NOT automatic when children are added or removed, or when a child or the owner changes size — call `updateLayout()` in `setSize()` and after adding/removing children
- `addMod<LayoutMod>(...)` returns `LayoutMod*` (raw pointer) — Node owns the Mod, safe as long as Node lives
- One Mod of each type per node: a second `addMod<LayoutMod>()` replaces the first

### Font rendering

Always use `Font` over `drawBitmapString` for UI text:

```cpp
Font font_;
font_.load(TC_FONT_SANS, 14);   // TC_FONT_SANS_JA for Japanese text
font_.drawString(text, x, y, Direction::Left, Direction::Center);  // h: Left/Center/Right, v: Top/Center/Bottom/Baseline
```

### Widget-to-parent communication

Use `Event<T>` for child → parent communication. Never call parent methods directly.

```
Widget (Event emitter)  →  Panel (listens, re-fires)  →  View (listens, acts)  →  App (listens)
```

Each layer stores `EventListener` members for RAII lifecycle management.
