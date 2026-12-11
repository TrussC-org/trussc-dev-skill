# TrussC Graphics Reference

## Drawing Primitives

All available as global functions (delegate to default RenderContext).

```cpp
drawRect(x, y, w, h)
drawRectRounded(x, y, w, h, radius)       // Circular arc corners
drawRectSquircle(x, y, w, h, radius)      // Superellipse corners
drawCircle(cx, cy, radius)
drawEllipse(cx, cy, rx, ry)
drawLine(x1, y1, x2, y2)                  // Always 1px (GL_LINES)
drawTriangle(x1, y1, x2, y2, x3, y3)
drawPoint(x, y)

// 3D
drawBox(size)  or  drawBox(w, h, d)       // no zero-argument form
drawSphere(radius, resolution = 16)
drawCone(radius, height, resolution = 16)
```

Most accept Vec3/Vec2 overloads too.

**Note:** `drawLine()` is always 1px. `setLineWidth()` does NOT exist in sokol. For thick lines, build a `Path` and call `path.drawStroke()` (uses StrokeMesh internally), or assemble StrokeMesh directly.

---

## Curves & Bézier

Strokes only — open curves can't be filled. Segment count comes from the
current `CurveStyle` (see **Curve Quality** under Style below).

```cpp
// Bézier (cubic / quadratic / N-th order via de Casteljau).
drawBezier(p0, p1, p2, p3)
drawBezier(p0, p1, p2)
drawBezier(vector<Vec3>& ctrlPoints)

// Catmull-Rom interpolating spline. drawCurve(p0,p1,p2,p3) emits the
// segment p1→p2 with p0/p3 as tangent influences (oF semantics).
drawCurve(p0, p1, p2, p3)
drawCurve(vector<Vec3>& pts)              // chained segments
drawCurve(vector<Vec3>& pts, bool closed) // wraps last↔first when closed

// Arc — radians, counter-clockwise convention.
drawArc(x, y, radius, angleBegin, angleEnd)
drawArc(Vec3 center, radius, angleBegin, angleEnd)
```

For chainable paths use `Path` (also tolerance-aware). A single Path holds
**multiple subpaths** — call `moveTo()` to start a new disjoint contour.
This is how an outer ring + its holes (or several glyphs) fit in one Path:

```cpp
Path p;
p.moveTo(0, 0);                                // start subpath 0
p.lineTo(100, 0);
p.bezierTo(120, 0, 140, 20, 140, 40);          // cubic
p.quadBezierTo(150, 80, 100, 100);             // quadratic
p.curveTo(50, 120);                            // Catmull-Rom (needs ≥4 pts)
p.arc(Vec2(100, 100), 30, 0, HALF_TAU);        // arc segment
p.close();                                     // closes current subpath
p.moveTo(40, 40);                              // start subpath 1 (e.g. hole)
p.lineTo(60, 40); p.lineTo(50, 60); p.close();

p.draw();          // follows fill()/noFill(): convex-only fill, or a 1px outline
p.drawStroke();    // per-subpath thick stroke via StrokeMesh
p.drawFill();      // earcut tessellation: concave + holes (outer + direct
                   // children become holes, grandchildren = new islands)
```

Introspection:
```cpp
p.getNumSubpaths();
auto [start, end] = p.getSubpathRange(i);       // index range into getVertices()
p.isSubpathClosed(i);
```

Pass `resolution = -1` (default) on `Path` curve methods to honour the
current `CurveStyle`; pass a positive int to force a fixed segment count.

---

## Style

### Blend Modes

```cpp
setBlendMode(BlendMode::Alpha)     // default: src-alpha over
setBlendMode(BlendMode::Add)       // additive (glows, trails)
setBlendMode(BlendMode::Multiply) / Screen / Subtract / Disabled
```

`BlendMode::Custom` uses the descriptor set with `setCustomBlendDesc(BlendDesc)`.
`getBlendMode()` / `resetBlendMode()` query and restore. A custom `Shader` draw
follows the current blend mode too.

**Depth and blend modes (3D scenes):** blend pipelines have depth test/write
OFF by default; the depth flag is a separate, persistent setting.

```cpp
enableDepthTest();     // depth test (LESS_EQUAL) for the current and later blend modes
disableDepthTest();    // back to the default
isDepthTestEnabled();
```

- `EasyCam::begin()` saves the flag and enables it, keeping the current blend
  mode; `end()` restores it. Inside a camera scope `setBlendMode()` stays
  depth-tested.
- Without a camera, the frame starts on the depth-tested 3D pipeline, and an
  explicit `setBlendMode()` replaces it with a blend pipeline (depth off unless
  the flag is on). Call `enableDepthTest()` after the change to keep depth.
  `pushStyle()` / `popStyle()` / `resetStyle()` alone do not drop it.
- `Add`, `Screen`, `Multiply`, `Subtract` test depth without writing it.
  `Alpha` and `Disabled` write it. Translucent `Alpha` writes depth too, and
  draws are not sorted: draw opaque first, translucent back to front.
- The flag persists across frames and Fbo passes. Call `disableDepthTest()`
  before a 2D overlay (HUD, text) so it draws on top.

```cpp
cam.begin();
drawSolidGeometry();              // depth-tested
setBlendMode(BlendMode::Add);
drawGlowyDots();                  // tested against the geometry, no depth write
setBlendMode(BlendMode::Alpha);
cam.end();

disableDepthTest();               // HUD on top: 2D sits at z=0 and can hide behind 3D otherwise
drawHud();
```

Stencil is style state as well: `setStencilDesc(StencilDesc)` / `resetStencilDesc()`.

### Color

```cpp
setColor(r, g, b, a = 1.0)        // 0.0–1.0 float
setColor(gray, a = 1.0)           // Grayscale
setColor(Color c)
getColor() -> Color

// Other color spaces
setColorHSB(h, s, b, a)           // H: 0–1
setColorOKLab(L, a, b, alpha)
setColorOKLCH(L, C, H, alpha)
```

### Fill / Stroke

```cpp
fill()                             // Solid shapes (disables stroke)
noFill()                           // Outlines only (disables fill)
isFillEnabled()
isStrokeEnabled()
```

Fill and stroke are **mutually exclusive**.

### Stroke Settings

```cpp
setStrokeWeight(float)
setStrokeCap(StrokeCap)            // Butt, Round, Square
setStrokeJoin(StrokeJoin)          // Miter, Round, Bevel

// Points of a Mesh drawn in PrimitiveMode::Points
setPointSize(float px)             // logical pixels
setPointStyle(PointStyle)          // Square (default), Round, Pixel (true 1px)
```

### Style Stack

```cpp
pushStyle()                        // Save color, fill/stroke, textAlign
popStyle()                         // Restore
resetStyle()

auto st = scopedStyle();           // RAII: pushStyle() now, popStyle() at scope end
```

### Curve Quality

One knob controls segment count for **circle, ellipse, roundedRect,
squircle, arc, bezier, curve, and `Path` curves**.

```cpp
setCurveTolerance(0.5f);          // adaptive mode (the default mode, default
                                  // value 0.1): target pixel error. Accounts
                                  // for scale()/zoom, so curves stay smooth.
setCurveResolution(24);           // fixed segment count regardless of zoom.

setCircleResolution(20);          // deprecated alias — forwards to
                                  // setCurveResolution with a warning.
```

---

## Color Class

```cpp
Color(r, g, b, a = 1.0)
Color(gray, a = 1.0)
Color::fromBytes(r, g, b, a = 255)    // 0–255 range
Color::fromHex(0xRRGGBB)
Color::fromHSB(h, s, b, a)            // H: 0–1
Color::fromOKLCH(L, C, H, a)
Color::fromOKLab(L, a, b, alpha)

// Interpolation (default uses OKLab — perceptually uniform)
color.lerp(target, t)
color.lerpRGB(target, t)
color.lerpHSB(target, t)
color.lerpOKLab(target, t)
color.lerpOKLCH(target, t)

// Conversion
color.toLinear()    // ColorLinear
color.toHSB()       // ColorHSB
color.toOKLab()     // ColorOKLab
color.toOKLCH()     // ColorOKLCH

// Predefined named colors
colors::white, colors::black, colors::cornflowerBlue, colors::salmon ...
```

---

## Text

### Bitmap String (built-in fixed font)

```cpp
drawBitmapString(text, x, y)                 // screen-fixed: ignores rotation/scale
drawBitmapString(text, x, y, false)          // screenFixed = false: follows the matrix
drawBitmapString(text, x, y, 2.0f)           // scale. Pass a float: an int literal
                                             // is ambiguous with the bool overload
drawBitmapString(text, x, y, hAlign, vAlign)
drawBitmapStringHighlight(text, x, y, background, foreground)  // text on a filled box
// Each also takes a Vec3 pos instead of x, y.

getBitmapStringWidth(text)
getBitmapStringHeight(text)
getBitmapStringBBox(text) -> Rect
getBitmapFontHeight()              // 16 (13px glyph + padding)

setTextAlign(Direction h, Direction v)
setBitmapLineHeight(float)
```

`drawBitmapString` accepts **UTF-8** and mixes halfwidth (8×13) +
fullwidth (16×13) glyphs in a single atlas. ASCII (U+0020–U+007E) is
built in (freeglut/X11 8×13). Codepoints with no registered glyph render
as a **TOFU □** marker at atlas cell 95.

### Extending the bitmap font

The atlas is allocated **lazily** and grows row-by-row as needed. Headless
apps and apps that never call `drawBitmapString` pay 0 KB of GPU memory.
Apps or addons register additional glyphs via `tc::bitmapfont::`:

```cpp
using namespace bitmapfont;

constexpr auto STAR = compile16x13({
    "................",
    "......##........",
    "....######......",
    "..############..",
    "....########....",
    "....##....##....",
    "...##......##...",
    "................",
    "................",
    "................",
    "................",
    "................",
    "................",
});

void setup() {
    static constexpr Glyph GLYPHS[] = {
        { 0x2605, STAR.data(), Width::Fullwidth },  // ★
    };
    registerGlyphs(GLYPHS);
}
```

API:
```cpp
namespace tc::bitmapfont {
    enum class Width : uint8_t { Halfwidth = 1, Fullwidth = 2 };
    struct Glyph { uint32_t codepoint; const uint8_t* data; Width width; };

    void registerGlyph(const Glyph&);
    template<size_t N> void registerGlyphs(const Glyph (&)[N]);
    void updateGlyph(uint32_t cp, const uint8_t* newData);

    constexpr std::array<uint8_t, 13> compile8x13(const char* const (&rows)[13]);
    constexpr std::array<uint8_t, 26> compile16x13(const char* const (&rows)[13]);
}
```

Data format: halfwidth = 13 bytes (1 byte/row, MSB-first); fullwidth = 26
bytes (2 bytes/row: left 8 px + right 8 px, MSB-first).

- **PUA convention:** Use U+E000–U+F8FF for custom logos/icons. No collision risk.
- **Animation:** `updateGlyph(cp, newData)` swaps a glyph's data each frame
  without reshuffling atlas cells. The atlas is rebuilt at the next bitmap
  string draw and copied to the GPU right away, so several updates in one
  frame are fine and the next draw shows the latest data.
- **Bulk packs:** Big glyph sets like Japanese kana live in separate addons
  (e.g. `tcxBitmapStringKana`). Don't dump 200+ glyph data files into core.

### Font (TrueType via stb_truetype)

```cpp
Font font;
font.load("/path/to/font.ttf", 14);
font.load(TC_FONT_SANS, 14);             // platform font (PostScript / family name)
font.setAlign(Direction::Center, Direction::Center);
font.setLineHeightEm(1.2);
font.drawString(text, x, y);
// Also: drawString(text, x, y, hAlign, vAlign) overload

font.getWidth(text);                     // logical pixels
font.getHeight(text);                    // line height × wrapped line count
```

Platform fonts (resolved via CoreText / DirectWrite / fontconfig — falls back
to a CDN URL on Web):
```cpp
TC_FONT_SANS      // Latin sans
TC_FONT_SERIF     // Latin serif
TC_FONT_MONO      // Latin monospace
TC_FONT_SANS_JA   // Japanese sans (Hiragino / Yu Gothic / Noto Sans CJK JP)
TC_FONT_SERIF_JA  // Japanese serif
// No TC_FONT_MONO_JA — no clean cross-platform CJK mono. Use a bundled .ttf if needed.

tc::systemFontPath("HiraginoSans-W3");   // resolve a name yourself
tc::listSystemFonts();                   // discovery — empty on Web/Android
```

### Vertical writing (tategaki) + wrap + kinsoku

```cpp
font.setWritingMode(WritingMode::VerticalRL);   // top→bottom, cols flow right→left
font.enableWrap(true);                          // off by default
font.setMaxLineLength(380);                     // px — column height when vertical
font.setLatinHyphenation(true);                 // insert '-' on forced Latin break (horizontal)
font.setKinsoku(KinsokuLevel::Standard);        // Off / PunctuationOnly / Standard
font.setHangingPunctuation(true);               // 行頭禁則 chars hang past edge (ぶら下げ)
font.setTcyDigits(2, TcyMode::Combine, TcyMode::Rotate);   // 縦中横 — ≤2 digits combine, longer rotate
font.setTcyLatin(TcyMode::Rotate);              // Rotate / Upright / Combine
```

Default is horizontal — existing `drawString` calls are unchanged. Vertical
mode uses Unicode vertical-form glyphs (U+FE10–FE4F) when the font has them;
otherwise rotates the upright glyph 90° CW. Kinsoku tables cover `、。」』）`
and friends. The same wrap / kinsoku API works for horizontal text too.

### Vector glyph paths (Font::getStringPath / getGlyphPath)

For animation / scaling / rotation / hit testing / stroke / fill — atlas
glyphs blur at large scale; paths stay crisp.

```cpp
Path text = font.getStringPath("Hello", 100, 200);   // logical pixels at (x, y)
text.drawStroke();
text.drawFill();                                     // holes auto-detected

Path glyph = font.getGlyphPath(U'あ');                // em-normalized (1.0 = em)
// glyph contains one subpath per contour. Walk with
// glyph.getNumSubpaths() / glyph.getSubpathRange(i) / isSubpathClosed(i).
// Coords: Vec3 in em units, Y-down, baseline at y=0, pen at x=0.
```

`getStringPath` routes through the same layout pipeline as `drawString`
(writing mode, alignment, wrap, kinsoku, TCY), so tategaki / TCY / wrap
work transparently. Quadratic / cubic beziers tessellate with explicit
resolution (12 / 16) so curves stay smooth even when drawn at large scale.
`drawFill` uses earcut + spatial-containment grouping — glyphs with holes
(`O`, `日`, `e`, `a`, `あ` ...) render correctly without any special code.

### Direction Enum

```cpp
Direction::Left, Center, Right, Top, Bottom, Baseline
// Also: tc::Left, tc::Center, tc::Right (without ::)
```

---

## Matrix Transforms

```cpp
pushMatrix()
popMatrix()
resetMatrix()

translate(x, y)  or  translate(x, y, z)  or  translate(Vec3)
rotate(radians)                         // Z-axis
rotateX(radians); rotateY(radians); rotateZ(radians);
rotateDeg(degrees); rotateXDeg(degrees); ...   // degree variants
scale(s)  or  scale(sx, sy)  or  scale(sx, sy, sz)

getMatrix() -> Mat4                     // getCurrentMatrix() is deprecated
setMatrix(Mat4); multMatrix(Mat4)

auto m = scopedMatrix();                // RAII: pushMatrix() now, popMatrix() at scope end
```

---

## Pixels (CPU-only pixel buffer)

Safe in background threads. No GPU dependency.

```cpp
Pixels pix;
pix.allocate(w, h, channels = 4, PixelFormat::U8);
pix.load("/path/to/image.jpg");
pix.save("/path/to/output.png");

pix.isAllocated();
pix.getWidth(); pix.getHeight(); pix.getChannels();
pix.getData();                     // unsigned char*
pix.getDataF32();                  // float* (if F32 format)

pix.getColor(x, y);
pix.setColor(x, y, Color);
pix.clone();                       // Deep copy

// In-place edits (CPU)
pix.halve();                       // 2x2 box average
pix.resize(w, h);                  // box on downscale, bicubic on upscale
pix.crop(x, y, w, h);
pix.mirror(horizontal, vertical);  // also mirrorH(), mirrorV()

// No copy constructor — use std::move()
Pixels p2 = std::move(pix);
```

PixelFormat: `U8` (unsigned char) or `F32` (float)

---

## Texture (GPU-only)

Main thread only. Created from Pixels or empty.

```cpp
Texture tex;
tex.allocate(pix, TextureUsage::Immutable);    // From Pixels
tex.allocate(w, h, 4, TextureUsage::Dynamic);  // Empty

tex.draw(x, y);
tex.draw(x, y, w, h);
tex.drawSubsection(x, y, w, h, sx, sy, sw, sh);

tex.loadData(pix);                 // Update (Dynamic/Stream only)
tex.bind(); tex.unbind();          // For shader use

tex.setFilter(TextureFilter::Linear);     // Linear or Nearest
tex.setWrap(TextureWrap::ClampToEdge);    // ClampToEdge, Repeat, MirroredRepeat

tex.clear();
```

**TextureUsage:**
- `Immutable` — set once, fastest (for loaded images)
- `Dynamic` — update occasionally (for live editing)
- `Stream` — update every frame (for video)
- `RenderTarget` — for Fbo attachment

**Uploads:** `loadData()` copies right away through a staging buffer, and several
calls per frame are fine. Outside a render pass it copies immediately. Inside a
pass it flushes pending drawing, suspends the pass, copies, and resumes with the
pass contents kept, so the next draw shows the new pixels.

---

## Image (CPU + GPU unified)

Main thread only. Combines Pixels + Texture.

```cpp
Image img;
img.load("/path/to/image.jpg");    // Creates Immutable texture (load(path, true) for mipmaps)
img.loadAsync("/path/to/image.jpg");  // decode off the main thread
img.allocate(w, h, 4);             // Creates Dynamic texture

img.draw(x, y);
img.draw(x, y, w, h);

// Pixel manipulation
img.getColor(x, y);
img.setColor(x, y, Color);
img.update();                      // Sync setColor() changes to GPU
img.getPixels();                   // Pixels& reference. After editing through it:
img.setDirty(); img.update();      // update() does nothing unless dirty

// These rebuild and upload the texture themselves — no update() needed
img.halve(); img.resize(w, h); img.crop(x, y, w, h); img.mirror(h, v);

img.save("/path/to/output.png");
img.clear();
```

---

## Fbo (Framebuffer / Off-screen Render)

Main thread only.

```cpp
Fbo fbo;
fbo.allocate(w, h, sampleCount = 1);  // sampleCount > 1 for MSAA
                                      // then: TextureFormat = RGBA8, mipmaps = false

fbo.begin();                    // Start rendering to fbo
fbo.begin(r, g, b, a);         // With clear color
// ... draw commands ...
fbo.end();                      // Back to screen

fbo.draw(x, y);                // Display result
fbo.save("screenshot.png");

fbo.getTexture();               // For shader binding
fbo.copyTo(Image&);             // Readback to Image
fbo.readPixels(Pixels&);        // Readback to Pixels (after end())
```

Nested Fbos work: `begin()` on another Fbo inside an active one is fine.
Beginning the same Fbo again inside itself is refused. Each Fbo keeps its own
matrices, camera and clipping.

---

## Shader

```cpp
Shader shader;
shader.load(myShaderDesc);         // sokol-shdc generated descriptor

shader.begin();
shader.setUniform(0, someValue);   // float, Vec2/3/4, Color
shader.setTexture(0, tex.getImage(), tex.getSampler());
drawRect(0, 0, 100, 100);         // Drawn with shader
shader.end();

drawCircle(50, 50, 20);           // Normal sokol_gl drawing
```

Shader draws are deferred and execute between sokol_gl layers. Stack-based for nesting.
