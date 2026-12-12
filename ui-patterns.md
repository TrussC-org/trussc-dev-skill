# UI Patterns — nodes, widgets, panels

How to build interactive UI from Nodes. For the why (hierarchy, Mods, event bus),
read [architecture.md](architecture.md) first. Method lists are not repeated here:
look names up in `tc/types/tcNode.h` / `tcRectNode.h` or with `trussc_search`.
Reference examples in the TrussC checkout: `examples/node/` (`uiExample`,
`scrollContainerExample`, `layoutModExample`).

## Debug UI or product UI?

- **Debug / tuning panels** (sliders for parameters, toggles): tcxImGui. Fast to write,
  and every widget is also drivable over MCP (verify.md). While ImGui is on screen,
  run at a fixed rate (`setFps(60)`), not `EVENT_DRIVEN`: tcxImGui requests no redraws,
  so input gets stuck.
- **Product UI** (what the end user sees): RectNode children, styled by you, with
  `Font` text. The rest of this page is about that.

## Every UI element is a RectNode child

Never draw labels, buttons or separators directly in a parent's `draw()`: they won't
scroll, can't be hit-tested and can't be found in the node tree.

```cpp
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
```

Use `Font` for UI text (`drawBitmapString` is for debug overlays). Give nodes names
(`setName("scoreLabel")`): names show up in `tc_get_node_tree` and the inspector.

## Mouse events on nodes

- `enableEvents()` is required (RectNodeButton and ScrollContainer do it themselves).
- `onMousePress(const MouseEventArgs& e)`: `e.pos` is local, `e.globalPos` is the
  window position, `e.button` is a `MouseButton`. Drags use
  `onMouseDrag(const MouseDragEventArgs& e)`. The old `(Vec2 local, int button)`
  overrides are deprecated (removed in v1.0).
- Return `true` to consume; `false` hands press, release, move and scroll to the
  parent chain. The node that consumes the press becomes the grab target for the drag
  and release.
- Hit testing runs topmost first (reverse draw order). A plain `Node` is never hit;
  override `hitTest(Vec2 local)` (or the `Ray` form for 3D) for custom shapes.
- `RectNode` has `mousePressed` / `mouseReleased` / `mouseDragged` / `mouseScrolled`
  `Event` members, so the owner can react without subclassing. A subclass that
  overrides `onMousePress` and still wants `mousePressed` to fire calls
  `RectNode::onMousePress(e)`.
- Key events go to every active node, deepest first, without `enableEvents()`.
- EasyCam and clickable nodes share the mouse: a press a node consumes never reaches
  the camera, and an unconsumed press orbits. Make clickable nodes consume, or move the
  orbit to another button (`cam.setOrbitMouseButton(MouseButton::Right)`).

## State, order, removal

- `setActive(false)`: no update, draw or events for the subtree (scene switching).
- `setVisible(false)`: not drawn, not hittable, but update and timers keep running.
- Draw order is sibling order; `moveToFront()` / `moveToBack()` reorder within one
  parent (bring a clicked card to the top before returning `true`). To lift above an
  unrelated subtree, reparent with `addChild(node, true)` (keeps the global position).
- `destroy()` marks a node dead (`isDead()` is true at once) and the parent sweeps it
  at its next update; it only sets a flag, so it is safe from any thread. `cleanup()`
  runs on actual removal. `removeChild()` erases at once (main thread only).
  Iterating `getChildren()` while changing the tree is safe (it returns a copy).

## Draw hooks and style isolation

Per node: push matrix → `beginDraw()` → reset style → `draw()` → Mods' `draw()` →
`drawChildren()` → reset style → `endDraw()` → pop matrix. An invisible node skips
`draw`, Mods' `draw` and `drawChildren`; `beginDraw` / `endDraw` still run.

Each node's `draw()` starts from the default style (white, fill on), so parent and
sibling styles never leak: set color and fill at the top of every `draw()`.
`beginDraw()` / `endDraw()` bracket the subtree (camera scopes, clipping, overlays).
`RectNode::setClipping(true)` scissors children to the node's rect.

## Event rules (Event<T> / EventListener)

1. Store the `EventListener` returned by `listen()` as a member. It is `[[nodiscard]]`;
   dropped, it disconnects at once and never fires. Destruction disconnects (RAII).
2. `Event<T>` callbacks receive `T&`: `listen([](bool& on) { ... })`.
   `Event<void>` callbacks take nothing.
3. Member functions work: `listen(this, &MyPanel::onDone)`.
4. `notify(arg)` takes an lvalue and fires a snapshot of the listeners, so adding or
   removing listeners during notify is safe. Many listeners per event are fine.
5. `notify()` may run on any thread and calls listeners on that thread. Pass
   `Deliver::Main` (`listen(fn, Deliver::Main)`) to run a listener on the main thread.

Prefer `Event<T>` over raw `function<>` callbacks: no dangling captures.

## Widget-to-parent communication

Dependencies point downward. A widget fires an `Event`; its parent listens and
re-fires a coarser event of its own:

```
Widget (Event emitter) → Panel (listens, re-fires) → View (listens, acts) → App
```

```cpp
toggleListener_ = toggle_->changed.listen([this](bool& on) {
    changed.notify(on);              // the panel's own event
});
```

Never call parent methods directly. App-wide signals go on an event bus
(architecture.md § AppEvents).

## Panel pattern (ScrollContainer + LayoutMod)

```cpp
class MyPanel : public RectNode {
public:
    MyPanel() {
        scroll_ = make_shared<ScrollContainer>();      // enables events + clipping itself
        content_ = make_shared<RectNode>();
        bar_ = make_shared<ScrollBar>(scroll_.get(), ScrollBar::Vertical);
        layout_ = content_->addMod<LayoutMod>(LayoutDirection::Vertical, 2.0f);
        layout_->setCrossAxis(AxisMode::Fill);         // children take the content width
        layout_->setMainAxis(AxisMode::Content);       // content height = sum of children
    }
    void setup() override {
        addChild(scroll_);
        scroll_->setContent(content_);
        scroll_->addChild(bar_);                       // the bar lives in the container
        for (auto& w : widgets_) content_->addChild(w);
        layout_->updateLayout();                       // after adding children
    }
    void setSize(float w, float h) override {
        RectNode::setSize(w, h);
        scroll_->setRect(0, 0, w, h);
        content_->setWidth(w - 12);                    // room for the bar
        layout_->updateLayout();                       // after resizing
    }
    void update() override {
        scroll_->updateScrollBounds();
        bar_->updateFromContainer();
    }
    void draw() override {                             // non-scrolling parts only
        setColor(0.09f, 0.09f, 0.11f);
        drawRectFill();
    }
private:
    shared_ptr<ScrollContainer> scroll_;
    shared_ptr<RectNode> content_;
    shared_ptr<ScrollBar> bar_;
    LayoutMod* layout_ = nullptr;
    vector<shared_ptr<RectNode>> widgets_;
};
```

- The constructor creates members and wires listeners; `setup()` only adds children.
- ScrollContainer draws no background. Its scroll range is content size minus its own
  size, so the content needs a real size (here from `AxisMode::Content`).
- A ScrollBar draws nothing until it is added with `addChild`.

## LayoutMod

- The setters (`setSpacing`, `setPadding`, `setCrossAxis`, `setMainAxis`,
  `setDirection`) and the Mod's own `setup()` relayout by themselves, and they chain.
- Adding or removing children, or resizing a child or the owner, does **not**: call
  `updateLayout()` (in `setSize()` and after changing children).
- `AxisMode`: `None` (no resize), `Fill` (stretch to the parent), `Content` (parent
  fits the children).
- `addMod<LayoutMod>()` returns a raw pointer owned by the node: valid while the node
  lives. A second `addMod<LayoutMod>()` replaces the first.
