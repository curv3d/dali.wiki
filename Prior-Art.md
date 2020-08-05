2D Vector Graphics on a GPU:
* [piet-gpu](https://github.com/linebender/piet-gpu) : [Fast 2D rendering on GPU](https://raphlinus.github.io/rust/graphics/gpu/2020/06/13/fast-2d-rendering.html) by Raph Levien. A new, experimental architecture for fast 2D path rendering on modern GPUs.
* [Pathfinder 3](https://github.com/servo/pathfinder) : A fast, practical, GPU-based rasterizer for fonts and vector graphics. Under development. [A Look at Pathfinder](https://nical.github.io/posts/a-look-at-pathfinder.html) (May 2019)
* [Skia](https://skia.org/) : Backends for CPU, OpenGL, Metal. WASM. Mature, production quality, full-featured.
  * Closed figures bounded by line segments, quadratics, cubics, conic sections. All the boolean operations (which operate on the boundary representation: very complex).

Text Rendering using Signed Distance Fields on the GPU:
* [GLyphy](https://github.com/behdad/glyphy) is a signed-distance-field (SDF) text renderer using OpenGL ES2 shading language. [video](http://vimeo.com/behdad/glyphy) High quality, not using texture sampling. Glyph boundaries approximated by arc segments (not line segments).
* The most well known technique is to sample the SDF as a texture. [original paper](https://steamcdn-a.akamaihd.net/apps/valve/2007/SIGGRAPH2007_AlphaTestedMagnification.pdf)
* using ASDF data structure (Friskin)

3D Graphics Engine using Signed Distance Fields (Open Source):
* Curv
* mTec

3D Graphics Engine using Signed Distance Fields (Commercial):
* [Unbound](https://www.unbound.io)
* Dreams