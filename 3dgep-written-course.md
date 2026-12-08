# DirectX 12 — 3D Game Engine Programming Written Course Checklist

**Course:** "Learning DirectX 12" by Jeremiah van Oosten (3D Game Engine Programming / 3dgep.com)
**Start:** https://www.3dgep.com/learning-directx-12-1/
**Format:** Written lessons + downloadable source code, free
**Lessons:** 4 (Initialize → Rendering → Framework → Textures)
**Prereq:** C++ (course assumes no prior graphics knowledge)

Each lesson comes with a "Download the Source" link and a References section. Tick the box as you complete each section.

---

## Lesson 1 — Initialize DirectX 12  (https://www.3dgep.com/learning-directx-12-1/)

### Background
- [ ] DirectX 12 components (Direct3D 12, DirectXMath, etc.)
- [ ] DirectX 12 graphics pipeline overview (all stages) — worth reading fully once before any code
- [ ] GPU synchronization: Fence, Command List, Command Queue

### Setup / Dependencies
- [ ] Environment: Windows 10, Visual Studio, CMake

### The demo, step by step
- [ ] Preamble + parse command-line arguments
- [ ] Enable the Direct3D 12 Debug Layer
- [ ] Register the window class + create window instance
- [ ] Query a DirectX 12 adapter
- [ ] Create the DirectX 12 device
- [ ] Create the command queue
- [ ] Check for tearing support
- [ ] Create the swap chain
- [ ] Create a descriptor heap
- [ ] Create the render target views (RTVs)
- [ ] Create a command allocator + command list
- [ ] Create a fence + event
- [ ] Signal the fence / wait for fence value / flush the GPU
- [ ] Update + Render (clear + present)
- [ ] Resize / fullscreen state
- [ ] Window message procedure + main entry point

### Practice
- [ ] Build the provided source and get a cleared/colored window presented on screen
- [ ] Modify the clear color and observe the change (confirm the render path works end to end)

---

## Lesson 2 — Rendering  (https://www.3dgep.com/learning-directx-12-2/)
*(contains the only explicitly-tagged "Exercise" in the series)*

### Resources & root signature (theory)
- [ ] Committed / Placed / Reserved resources
- [ ] Shader registers & register spaces
- [ ] Root signature parameters: 32-bit constants, inline descriptors, descriptor tables
- [ ] Static samplers + root signature constraints

### Command queue class
- [ ] CommandQueue header + class definition
- [ ] CommandQueue implementation (allocators, lists, execute)

### Shaders (directly relevant to your VS/PS question)
- [ ] Vertex Shader: semantics, transformation and spaces, VS output, entry point
- [ ] Pixel Shader
- [ ] Game class: Initialize / Destroy

### The demo, step by step
- [ ] Tutorial2 Preamble + constructor
- [ ] UpdateBufferResource
- [ ] LoadContent: upload vertex buffer, upload index buffer, DSV descriptor heap, load shaders, input layout, root signature, pipeline state object, depth buffer
- [ ] ResizeDepthBuffer / OnResize / OnUpdate
- [ ] TransitionResource, ClearRTV, ClearDepth
- [ ] OnRender: clear render targets, set PSO + root signature, set up input assembler, set rasterizer state, bind render targets, update root parameters, draw, present
- [ ] OnKeyPressed (input handling)

### ✅ Exercise (from the lesson)
- [ ] **Convert the demo to packed vertex formats instead of interleaved vertex formats. Draw the mesh 1,000–10,000 times and compare performance — is it better or worse than interleaved?** (Use RenderDoc or a profiler to measure.)

---

## Lesson 3 — Framework  (https://www.3dgep.com/learning-directx-12-3/)
*(builds reusable classes on top of Lessons 1–2 — no separate exercise, practice = coding along)*

### Core classes
- [ ] UploadBuffer class (page-based dynamic upload allocation)
- [ ] DescriptorAllocator + DescriptorAllocatorPage (free-list descriptor allocation)
- [ ] DescriptorAllocation (RAII handle)
- [ ] DynamicDescriptorHeap (staging + committing descriptors, root signature parsing)
- [ ] ResourceStateTracker (resource barriers: Transition / UAV / Alias)
- [ ] CommandList class (barriers, copy resource, set constants, SRVs, draw)

### Practice
- [ ] Code along with each class; build the framework incrementally against Lessons 1–2
- [ ] Confirm the mini-engine still renders the scene using the new abstractions

---

## Lesson 4 — Textures  (https://www.3dgep.com/learning-directx-12-4/)

### Texture theory
- [ ] Texture coordinates
- [ ] Mipmapping
- [ ] Texture sampler: filter, mipmap filtering, address mode

### Loading & mip generation
- [ ] CommandList::LoadTextureFromFile
- [ ] CommandList::CopyTextureSubresource
- [ ] Dispatch / group shared memory / non-power-of-two / sRGB (why mips matter)
- [ ] The compute shader (GenerateMips)
- [ ] GenerateMipsPSO header + preamble + PSO creation
- [ ] CommandList::GenerateMips / GenerateMips_UAV

### Practice
- [ ] Load a texture and bind it via the pipeline; verify it samples correctly
- [ ] Test different sampler filter + address-mode combinations and observe the visual difference

---

## Suggested order
1. Lesson 1 (foundation, reads well as an overview of the whole API)
2. Lesson 2 (first draw — do the Exercise here)
3. Olympus Mons videos Ep 1–16 alongside Lessons 1–2 (see the video checklist)
4. Lesson 3 (framework) then Lesson 4 (textures)

Each lesson has a "Download the Source" + "References" section at the bottom.
Only Lesson 2 tags an explicit "Exercise"; the other lessons' practice is code-along + experiment (flagged per lesson above).