# Graphics — choices and traps

Judgment calls only. Signatures and overloads: `trussc_search`, or the headers
(`TrussC.h`, `tc/graphics/`, `tc/gpu/`). Ready code: [recipes.md](recipes.md).

## Which pixel class?

| Class | Lives on | Threads | Use for |
|-------|----------|---------|---------|
| `Pixels` | CPU | any | decoding, per-pixel math, saving, background work |
| `Texture` | GPU | main only | drawing pixels you prepared; shader inputs |
| `Image` | CPU + GPU | main only | load-and-draw; small edits via `allocate()` |
| `Fbo` | GPU target | main only | offscreen drawing, trails, post effects, captures |

- `Image` textures are Dynamic by default (v0.9.2+): `setColor()` edits, then one
  `update()` uploads them. `setUsage(TextureUsage::Immutable)` opts out; `update()` then
  warns. Before v0.9.2 `load()` made an immutable texture and `update()` uploaded nothing.
  `crop()` / `resize()` / `halve()` / `mirror()` rebuild the texture themselves.
- `TextureUsage`: `Immutable` (set once), `Dynamic` (occasional updates), `Stream`
  (every frame, video). `loadData()` is ignored on `Immutable`.
- None of them can be copied: `std::move()` or `clone()`.
- Off the main thread, work in `Pixels` (or `Image::loadAsync()`), then create the
  GPU object on the main thread.
- Fbo: `begin(r, g, b, a)` clears, `begin()` keeps contents. Nested Fbos work (not the
  same Fbo inside itself). Read back with `readPixels()` after `end()`. Content drawn
  into an Fbo cannot be mouse-picked on screen.

## Lines and strokes

- `drawLine()`, `noFill()` outlines and `beginShape()` outlines are always 1 px.
  There is no `setLineWidth()`.
- `setStrokeWeight(w)` (plus `setStrokeCap`, `setStrokeJoin`) applies to
  `drawStroke(x1, y1, x2, y2)`, `beginStroke()` / `vertex()` / `endStroke(close)`, and
  `Path::drawStroke()`. Use `StrokeMesh` when you want to keep and redraw the mesh.
- Thick outline of a circle, rect or any shape: build a `Path` (`arc`, `lineTo`,
  `bezierTo`, `close`) and call `drawStroke()`.
- `fill()` and `noFill()` are exclusive; draw twice for fill plus outline.
- `Path::draw()` fills convex shapes only; `Path::drawFill()` tessellates concave
  shapes and holes (each `moveTo()` starts a subpath).

## Curve quality

One setting controls circles, ellipses, rounded rects, arcs, Béziers and Path curves:
`setCurveTolerance(px)` (adaptive, the default mode, follows zoom) or
`setCurveResolution(n)` (fixed segment count). `setCircleResolution()` is a deprecated
alias.

## Depth and blend modes (3D)

Blend pipelines default to depth test and write **off**; `enableDepthTest()` /
`disableDepthTest()` is a separate, persistent flag (it survives frames and Fbo passes).

- Inside `EasyCam::begin()` / `end()` depth is on and `setBlendMode()` keeps it;
  `end()` restores the previous flag.
- Without a camera, the frame starts on a depth-tested 3D pipeline, but an explicit
  `setBlendMode()` swaps in a blend pipeline with depth off: a box's back face draws over
  its front. Call `enableDepthTest()` after the change.
- `Add`, `Screen`, `Multiply`, `Subtract` test depth without writing it. `Alpha` and
  `Disabled` write it, translucent `Alpha` too, and nothing is sorted: draw opaque
  first, then translucent back to front.
- Call `disableDepthTest()` before a HUD or text overlay so it draws on top.
- Lit drawing ignores the flag: while `setMaterial()` is active, any mesh with normals
  (`drawBox()` and `drawSphere()` included) uses the PBR pipeline, which always tests
  and writes depth. Call `clearMaterial()` before `disableDepthTest()` for overlays.

```cpp
cam.begin();
drawSolidGeometry();              // depth-tested
setBlendMode(BlendMode::Add);
drawGlowyDots();                  // tested against the geometry, no depth write
setBlendMode(BlendMode::Alpha);
cam.end();
disableDepthTest();               // HUD on top
drawHud();
```

`BlendMode::Custom` takes a descriptor (`setCustomBlendDesc`). Custom `Shader` draws
follow the current blend mode unless the shader holds its own blend
(`shader.setBlendMode(BlendMode::Add)` or `shader.setBlendDesc(desc)`, undone with
`clearBlendMode()`); that applies only to the shader's draws and leaves the global mode
alone. A blend written in `createPipelineDesc()` is ignored (the `load()` warning shows
the replacement line).

## Text: Font or bitmap string?

- `Font` (TrueType): product UI and anything rotated, scaled or styled.
  `font.load(TC_FONT_SANS, size)` uses a platform font (`TC_FONT_SERIF`, `TC_FONT_MONO`,
  `TC_FONT_SANS_JA`, `TC_FONT_SERIF_JA`; there is no Japanese mono). Loading is main
  thread or `Font::loadAsync()`. Alignment defaults to left/top. Wrapping, vertical
  writing (tategaki), kinsoku and vector glyph paths (`getStringPath`) exist: search
  for them.
- `drawBitmapString()`: debug overlays. Built-in 8×13 font, UTF-8 with tofu for
  missing glyphs, screen-fixed by default (ignores rotation and scale; pass `false` to
  follow the matrix). Pass the scale as a float (`2.0f`): an int literal is ambiguous
  with the `bool` overload.

## Shaders

`Shader::load()` takes the sokol-shdc generated descriptor **function**
(`shader.load(myshader_shader_desc)`, type `const sg_shader_desc* (*)(sg_backend)`),
not a descriptor struct. Then `begin()`, set uniforms and textures, draw, `end()`.
See `examples/shader/` for the build setup.

## Color

`Color::lerp()` is OKLab (perceptual); `lerpRGB`, `lerpHSB`, `lerpOKLCH` exist.
`setColorHSB()` / `Color::fromHSB()` use hue 0–1. Named colors live in `colors::`
(`colors::cornflowerBlue`). `Color * s` scales alpha too.

## Style and matrix scopes

`auto st = scopedStyle();` and `auto m = scopedMatrix();` push now and pop at scope
end. Node `draw()` already starts from a reset style.

## Platform note

IBL (`Environment::loadProcedural` / `loadFromHDR`) is skipped on iOS/iPadOS Safari
(web): PBR falls back to flat ambient plus direct lights there. Native, desktop web
and Android web bake IBL normally.
