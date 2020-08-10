Text rendering for Demo 1. Goals:
* Truetype fonts (lines and quadratric Beziers), but not Type 1/Postscript fonts (cubic beziers)
* ASCII, but not the full complexity of Unicode font rendering
* Scaleable, from unreadably small, to huge, suitable for a Zoomable User Interface (ZUI).
  Large amounts of text can be rendered quickly.
  We can reproduce this: http://wdobbie.com/warandpeace/
* A fixed set of SDF operators that are useful with text.
  * `offset`: vary font weight from light to bold
  * `shell`: construct an outline font
  * affine transformations
  * fisheye lens transformation (might be useful for a ZUI)

An ideal implementation has:
 * low latency: avoids expensive preprocessing on the CPU before text rendering can begin
 * high speed
 * high quality at all zoom scales: accurate outlines with sharp corners, subpixel antialiasing
 * simple code

The design space (implementation alternatives):
 * Preprocess the glyphs into a volumetric representation:
    * A single SDF texture has quality problems: rounded corners. Nobody does this anymore.
    * [MSDF](https://github.com/Chlumsky/msdfgen): Delegates hard work to the MSDFgen library.
      Looks like a fast path to first working demo, doesn't require compute shaders, but doesn't
      generalize to support the Dali project goals.
    * ADFs (Adaptively Sampled SDFs): lack of open source examples, patents.
      Absent the patented specifics, the general idea is a hierarchical sampled SDF data structure.
      * Other hierarchical sampled SDF structures: VDB, mipmap
    * [Vector textures](http://wdobbie.com/post/gpu-text-rendering-with-vector-textures/)
  * Pathfinder ideas:
    * [Pathfinder 1, as of 2017](https://pcwalton.github.io/2017/02/14/pathfinder.html)
    * [A look at Pathfinder, May 2019](https://nical.github.io/posts/a-look-at-pathfinder.html)
  * Piet-GPU ideas:
    * [github repo](https://github.com/linebender/piet-gpu)
    * [Fast 2D rendering on GPU, 2020 June 13](https://raphlinus.github.io/rust/graphics/gpu/2020/06/13/fast-2d-rendering.html).
      "This is the architecture to beat." Supports signed distance fields. Overview only, code in repo.
    * [A sort-middle architecture for 2D graphics, 2020 June 12](https://raphlinus.github.io/rust/graphics/gpu/2020/06/12/sort-middle.html).
      This is an older design.
    * [Piet-GPU progress report, 2020 June 1](https://raphlinus.github.io/rust/graphics/gpu/2020/06/01/piet-gpu-progress.html).
      A still older design.

I want to use Piet-GPU as the starting point for the Dali architecture. It's not the same as Piet because:
 * Dali has a much richer graphics model.
 * Piet and Dali use compute shaders, and optimizing a compute pipeline relies on advanced features that are not widely available. CUDA has the best compute API, but doesn't render, and is proprietary and only runs on nVidia hardware. Vulkan (used by Piet) is second tier for compute, and some of the needed features are quite new and probably not available everywhere. WebGPU is third tier. Building on WebGPU means we initially won't be able to optimize as heavily as with Vulkan, but the situation should improve over time.
