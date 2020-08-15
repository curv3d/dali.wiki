Text rendering for Demo 1. Goals:
* Truetype fonts (lines and quadratric Beziers), but not Type 1/Postscript fonts (cubic beziers)
* ASCII, but not the full complexity of Unicode font rendering
* Scaleable, from unreadably small, to huge, suitable for a Zoomable User Interface (ZUI).
  Large amounts of text can be rendered quickly.
  We can reproduce this: http://wdobbie.com/warandpeace/
* A fixed set of SDF operators that are useful with text. Eg:
  * `offset`: vary font weight from light to bold
  * `shell`: construct an outline font
  * affine transformations
  * fisheye lens transformation (might be useful for a ZUI)

An ideal text rendering implementation has:
1. *Flexibility*: Full support for SDF semantics. Exact and mitred distance fields, accurate in a relatively
   wide region around the glyph. Gradients.
2. *Performance*: High rendering speed.
   Low latency: avoids expensive preprocessing on the CPU before text rendering can begin.
3. *Quality*: High quality at all zoom scales: accurate outlines with sharp corners, subpixel antialiasing.
4. *Portability*: Runs on all currently used hardware and operating environments.
5. *Simplicity*: Simple code.

No real implementation can match this ideal. There are tradeoffs among the goals. For this project:
 * Flexibility is paramount. It's the main purpose of the Dali project,
   and it's what no mainstream graphics engine delivers right now.
 * Rendering speed is important. But we can accept an expensive pre-processing step
   to convert a font into a more efficient data structure, especially in the Demo 1 release.
 * Quality is important. But there are two features from the era before retina displays
   and compositing window managers that we don't care about: font hinting, and the type of sub-pixel rendering
   that takes into account the layout of R, G, B phosphors within a pixel.
* We get portability to all operating environments (including to WASM and web browsers) by targeting WebGPU,
  at the cost of supporting only modern GPU hardware.
* Simplicity is bought by only targetting generic WebGPU, at the expense of the performance
  that could be obtained with multiple specialized backends targetting Vulkan, DX12 and Metal,
  with separate tuned parameter sets for each GPU vendor + architecture.

Design Concepts:
* High performance on a modern GPU:
  * A pipeline of compute shaders, as seen in Piet, Spinel, etc.
  * Tile based rendering. The frame buffer is partitioned into 16x16 pixel tiles.
    Only geometric primitives that intersect a tile are considered when rendering a tile.
    As seen in Piet, Spinel, etc.
* Flexibility:
  * Full SDF semantics, as seen in "Real-Time, Texture-Mapped Vector Glyphs".
  * Vector textures (random access vector graphics).
    Each glyph is represented by a data structure that efficiently maps [x,y] coordinates
    to the sample value (signed distance) at that coordinate.
    As seen in "Real-time texture-mapped vector glyphs" (vector textures),
    "Massively Parallel Vector Graphics" (shortcut trees), etc.