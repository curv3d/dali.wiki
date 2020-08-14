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

An ideal text rendering implementation has:
1. *Flexibility*: Full support for SDF semantics. Exact and mitred distance fields, accurate in a relatively
   wide region around the contour. Gradients.
2. *Performance*: High rendering speed.
   Low latency: avoids expensive preprocessing on the CPU before text rendering can begin.
3. *Quality*: High quality at all zoom scales: accurate outlines with sharp corners, subpixel antialiasing.
4. *Portability*: Runs on all currently used hardware and operating environments.
5. *Simplicity*: Simple code.

No real implementation matches this ideal. There are tradeoffs among the goals. For this project:
 * Flexibility is paramount. It's the main purpose of the Dali project.
 * Rendering speed and quality are important.
 * We can accept an expensive pre-processing step to convert a font
   into a more efficient data structure.
 * Simplicity is bought by only targetting generic WebGPU, at the expense of the performance
   that could be obtained by targetting Vulkan, DX12 and Metal, with separate performance
   profiles and parameters for each GPU vendor + architecture.
* We get portability to all operating environments (including to WASM and web browsers) by targeting WebGPU,
  at the cost of supporting only modern GPU hardware.

-----------------------
The design space (implementation alternatives):
1. Preprocess the glyphs into a volumetric representation:
    * A single SDF texture has quality problems: rounded corners. Nobody does this anymore.
    * [MSDF](https://github.com/Chlumsky/msdfgen): Delegates hard work to the MSDFgen library.
      Looks like a fast path to first working demo, doesn't require compute shaders, but doesn't
      generalize to support the Dali project goals.
    * ADFs (Adaptively Sampled SDFs): lack of open source examples, patents.
      Absent the patented specifics, the general idea is a hierarchical sampled SDF data structure.
      * Other hierarchical sampled SDF structures: VDB, mipmap
    * [Vector textures](http://wdobbie.com/post/gpu-text-rendering-with-vector-textures/)
2. Minimal preprocessing. Do everything on the GPU.
   * Pathfinder ideas:
     * [Pathfinder 1, as of 2017](https://pcwalton.github.io/2017/02/14/pathfinder.html)
     * [A look at Pathfinder, May 2019](https://nical.github.io/posts/a-look-at-pathfinder.html)
       * Paths are split into tiles on the CPU.
       * Mask tiles are rendered in a float texture on the GPU.
       * Solid tiles, which were detected during the tiling phase, are rendered into the destination color target.
       * Mask tiles are composited into the color target, reading from the mask tiles that were rendered in the float texture.

       Mask tiles may be rendered in any order. Constructing the float textures is a separate phase from compositing,
       and the float textures could be generated in other ways, such as using 2D distance fields.

     * [Alternatives to Pathfinder 3](https://github.com/servo/pathfinder/wiki/Related-approaches)
       -- includes abandoned ideas from Pathfinder 1 & 2.
   * Piet-GPU ideas:
     * [github repo](https://github.com/linebender/piet-gpu)
     * [Fast 2D rendering on GPU, 2020 June 13](https://raphlinus.github.io/rust/graphics/gpu/2020/06/13/fast-2d-rendering.html).
       "This is the architecture to beat." Supports signed distance fields. Overview only, code in repo.
     * [A sort-middle architecture for 2D graphics, 2020 June 12](https://raphlinus.github.io/rust/graphics/gpu/2020/06/12/sort-middle.html).
       This is an older design.
     * [Piet-GPU progress report, 2020 June 1](https://raphlinus.github.io/rust/graphics/gpu/2020/06/01/piet-gpu-progress.html).
       A still older design.

I want to use Piet-GPU as the starting point for the Dali architecture.
This means:
 * Do all the rendering on the GPU. SVG and font paths are rendered using the Piet design.
 * Use a pipeline of compute shaders, again inspired by Piet, but Dali has a more complex
   design due to the richer graphics model.
 * Piet uses Vulkan, which has a richer set of features for optimizing compute pipelines
   than WebGPU. So Dali will diverge from Piet where it uses Vulkan-only features.

The Pathfinder "Related approaches" page rejects compute shaders, because:
 * "More limited hardware compatibility." For Dali, this is a consequence of using WebGPU.
 * "Harder to fit into traditional GPU pipelines like WebRender and game engines."
   Dali wants to be a general purpose render engine, supporting a range of rendering techniques
   in a single engine. So I consider this a warning that there is work to do.

