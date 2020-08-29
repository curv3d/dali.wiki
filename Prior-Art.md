## 2D Vector Graphics on a GPU
* [Piet](https://github.com/linebender/piet-gpu) : A fast, simple, general architecture for path rendering on modern GPUs.
  * [Fast 2D rendering on GPU](https://raphlinus.github.io/rust/graphics/gpu/2020/06/13/fast-2d-rendering.html) (2020 June 13).
    "This is the architecture to beat."
    * The architecture is derived from principles and is founded on a general pipeline. As much work as possible is offloaded to the GPU, which minimizes the risk of jank in UI rendering.
    * The performance is *understandable*. Every cost in the pipeline has a reason. It has “performance smoothness;” there aren’t workloads where the performance degrades.
    * "I am unaware of any published renderer with comparable performance"
  * [A sort-middle architecture for 2D graphics](https://raphlinus.github.io/rust/graphics/gpu/2020/06/12/sort-middle.html) (2020 June 12).
    [Additional notes](https://docs.google.com/document/d/1HNf5PDLz-uzNRIEDLt787J9GHYKKPb511JU6so3OadU).
    * "We’ve taken a pipeline originally designed for 3D rendering, and adapted it to 2D. The pipeline itself is quite general."
  * [Piet-GPU progress report](https://raphlinus.github.io/rust/graphics/gpu/2020/06/01/piet-gpu-progress.html) (2020 June 1).
    New design using Vulkan.
  * [A Taste of GPU Compute](https://www.youtube.com/watch?v=eqkAaplKBc4)
    (2020 Feb 26). 2D Rendering at 22:10.
  * [2D Graphics on Modern GPU](https://raphlinus.github.io/rust/graphics/gpu/2019/05/08/modern-2d.html) (2019 May 8).
    [Additional notes](https://docs.google.com/document/d/1LILagXyJgYtlm6y83x1Mc2VoNfOcvW_ZiCldZbs4yO8/).
    * "The prototype mostly does just does fills and strokes of vector paths, but the *architecture* of the renderer is designed to accommodate a full 2D graphics imaging model...including distance-field rendering techniques."
    * "By [ignoring the fixed-function pipeline and] treating “modern compute” as a big SIMD computer, I actually can write a competitive path renderer in a week."
* [Pathfinder 3](https://github.com/servo/pathfinder) :
  [A Look at Pathfinder](https://nical.github.io/posts/a-look-at-pathfinder.html) (May 2019).
  [Related approaches](https://github.com/servo/pathfinder/wiki/Related-approaches).
   * Paths are split into tiles on the CPU.
   * Mask tiles are rendered in a float texture on the GPU. No compute shaders.
   * Solid tiles, which were detected during the tiling phase, are rendered into the destination color target.
   * Mask tiles are composited into the color target, reading from the mask tiles that were rendered in the float texture.

  Mask tiles may be rendered in any order. Constructing the float textures is a separate phase from compositing,
  and the float textures could be generated in other ways, such as using 2D distance fields.

* [Skia](https://skia.org/) : Backends for CPU, OpenGL, Metal. WASM. Used by Chrome and Android.
  * Immediate mode API that renders back to front. Overdraw makes it slower than newer designs (Pathfinder and Piet).
  * Closed figures bounded by line segments, quadratics, cubics, conic sections. All the boolean operations (which operate on the boundary representation: very complex).
* [GPU Text Rendering with Vector Textures](http://wdobbie.com/post/gpu-text-rendering-with-vector-textures/). 2016, WebGL.
* [Massively-Parallel Vector Graphics](http://w3.impa.br/~diego/projects/GanEtAl14/) 2014. Open source. CUDA.
  1. Preprocessing on the GPU creates a "shortcut tree" (quadtree), fast enough for dynamic graphics.
     This structure allows random access to sample* colours, supporting non-affine transformations.
     (*)Multiple samples per pixel.
  2. Rendering phase.
* [Random Access Vector Graphics](http://hhoppe.com/proj/ravg/) 2008.
  1. Preprocessing on the CPU creates a "vector texture" (a 2D grid, each cell contains the primitives that affect the pixels in that cell). This is costly, prevents animation.
  2. A fragment shader maps [x,y] coords to pixel colours (random access). Which supports non-affine transformations.
* [Efficient GPU Path Rendering Using Scanline Rasterization](http://kunzhou.net/zjugaps/pathrendering/GPUpathrendering.pdf) 2016.
  Almost as fast as Piet. "Even if the precomputation cost of vector textures is disregarded, supporting random sample access necessitates a data  structure querying  cost  at  each  sample,  whereas  our method does not have such a cost for span-covered samples. In addition, the underlying data structure can have significant variation in the query cost among different texture locations, which leads to poor load-balancing on the wide SIMD threads of modern GPUs."
* [Spinel](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/master/src/graphics/lib/compute/spinel/).
  Vulkan 1.1; each GPU vendor/architecture has a parameter set.
  Data structures:
   * Paths: first-class standalone objects
   * Rasters: transformed-to-screen-space rasterized Paths
   * Compositions: an arrangement of Rasters on Layers
   * Stylings: rendering instructions for each Layer in a Composition

  Extensible rendering model.
  The pipeline rasterizes paths, builds a scene graph of where paths appear on layers, and encodes how each layer is rendered.
  These inputs are passed to a fast tile-based renderer that is a “virtual machine” for rendering vector graphics, blending layers, applying masks, etc.
* [Slug](http://sluglibrary.com/) (proprietary & patented) uses
  [GPU-Centered Font Rendering Directly from Glyph Outlines](http://jcgt.org/published/0006/02/02/) 2017.
  OpenGL 3.x and DX10.
  Renders fonts directly from path data. Fonts are precompiled into a special format, which is then loaded
  from a file.

## GPU Text Rendering using Signed Distance Fields
Given an SDF representation of a font, you can use SDF operations to
dynamically add special effects, like outlining, varying the font weight,
glows and drop shadows.
[Emboldening requires a mitred SDF, glows require an exact SDF.]
* The most well known technique is to sample the SDF as a texture.
  [Original paper](https://steamcdn-a.akamaihd.net/apps/valve/2007/SIGGRAPH2007_AlphaTestedMagnification.pdf).
  Rendering is very fast.
  * [Practical analytic 2D signed distance field generation](https://dl.acm.org/doi/10.1145/2897839.2927417) 2016.
    [Extended abstract](https://sci-hub.tw/10.1145/2897839.2927417).
    Instead of computing the distance from each sample pixel to the pixels in the rasterized path,
    this technique computes the true distance. Used by Skia.
  * How Skia renders SDF textures (tutorial):
    [Part 1](https://www.essentialmath.com/blog/?p=111),
    [Part 2](https://www.essentialmath.com/blog/?p=128),
    [Part 3](https://www.essentialmath.com/blog/?p=151).
  * [Qt uses SDF textures.](https://www.qt.io/blog/2011/07/15/text-rendering-in-the-qml-scene-graph)
  * A simple SDF texture is limited by the sampling resolution in how accurately it can reproduce the underlying SDF.
    Scaling the SDF beyond the Nyquist frequency results in artifacts like rounded corners.
  * [Multi-channel Signed Distance Fields](https://github.com/Chlumsky/msdfgen)
    eliminate most artifacts, but some remain. Constructing the SDF texture is more expensive.
* Vector Textures: An OpenType font glyph is an outline made of line segments and Bezier splines.
  A vector texture is a map from pixel coordinates to the outline segments closest to the pixel,
  and can reconstruct an SDF on the fly.
  * [Real-time texture-mapped vector glyphs](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.154.9948) [Qin 2006].
    Supports mitering and embossing by providing an accurate distance field in a relatively wide region around the contour.
    Supports exact _and_ mitred distance fields, and gradients.
    Constructing a vector texture is expensive, but unlike an SDF texture it isn't resolution dependent.
  * [Precise vector textures for real-time 3D rendering](https://www.researchgate.net/publication/220792067_Precise_vector_textures_for_real-time_3D_rendering) [Qin 2008].
    How to quickly compute the signed distance to a bezier curve segment on a GPU (for implementing vector textures).
  * [GLyphy](https://github.com/behdad/glyphy) 2010. [Video](http://vimeo.com/behdad/glyphy). OpenGL ES2.
    Glyph boundaries approximated by arc segments.
* [Adaptively Sampled Distance Fields](https://graphics.stanford.edu/courses/cs468-03-fall/Papers/frisken00adaptively.pdf)
  [Frisken 2000] (proprietary and patented)
  * Uses an octtree or quadtree to represent a sampled SDF: higher resolution and more tree levels where the rate of change is higher (eg near corners). Saffron adds patented extensions: a biquadratic approximation of the sampled distance field and an explicit representation of the distance field around sharp corners. This combination reduces the lookup and storage cost by using multiple cell types.
  * [A New Framework for Representing, Rendering, Editing, and Animating Type](http://ronaldperry.org/SaffronTechDocs/Saffron_Paper_SIGGRAPH_Submission.pdf) 2002, from the [Saffron project](http://ronaldperry.org/SaffronTechDocs/).
  * [Nitro (Saffron successor) on GPU outperforms FreeType on CPU with much simpler code](http://ronaldperry.org/SaffronTechDocs/Nitro_Versus_FreeType.pdf) 2014.
  * Note: Other hierarchical sampled SDF structures with better GPU support: VDB, mipmap

## 3D Graphics Engines using Signed Distance Fields
Open Source:
* [Curv](https://github.com/curv3d/curv)
* Matt Keeter
* mTec

Proprietary:
* [Unbound](https://www.unbound.io)
* Dreams