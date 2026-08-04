---
belongs_to: "[[sehnsucht-engine]]"
Status: Draft
type: Sehnsucht Subsystem
_organized: true
---
# Graphics & Visualization

Provides visual feedback of interactive world data through a viewport lens. It operates the abilities of supported and used hardware, maps specific visual content data to make use of certain features and translates the data so a visual interface can understand, enhance and show it.

It should be able to support a wide range of targets in the future. It may also provide the ability to plug-in completely new renderers far in the future (console render, render to AI). It should be usable for a wider range of use cases in the far future, e.g. not only directly in a game but also in editors, app, object viewers.

---

## Boundaries: what it does and what it does not

**Does:**

- receives visual world data relevant for the scene to render
- receives the surface to draw on and any changes happening to it from the Platform and Window Subsystem
- Draws that data
- owns and recreates the swapchain

**Does not:**

- own the "game/Interaction" loop
- know anything about game/world logic
- load assets from disk
- manage windows or input
- decide's which world content is in front of the camera

---

## Current Decisions

- Go with Vulkan first and use MoltenVK as a bridge for macOS Metal – learn only one API first and advance slowly
- 2 Frame in flight – 1 frame makes the CPU wait for the GPU and slows Throughput down
- FIFO Present mode
- Command recording is single-threaded for now to keep it simpler
- Device lost is fatal: log and exit cleanly, no runtime device recovery – far-future vision: recoverable device (possibly as a toggleable dev feature) so the engine never hard-crashes on a driver hiccup; opaque resource handles keep that door open
- Resource lifetime (standard pattern, adopted on trust – revisit once buffers/uploads are implemented and understood in practice): the renderer creates and owns all GPU objects (buffers, textures) and hands only opaque handles outward, never raw Vulkan objects; uploads go from CPU data through staging buffers to the GPU; destroyed resources go into a per-frame deletion queue and are only freed once that frame's fence signals (i.e. after frames-in-flight frames), because the GPU may still be reading them

## Open and Missing aspects

- **Input contract** – unclear what exactly the relevant world data is (meshes and shaders for a simple 3D renderer, what else? - will be shaped on learning path)
- **Validation / Debugging** – Needs to be defined (see Linux RenderDoc and macOS XCode's GPU frame capture)

---

## Current Features

- Simple 3D render

---

## Current Support Targets (not all will support all features)

### Standard API support & Features:

- Apple Metal via MoltenVK
- Vulkan 1.3 core
  - 3D Rendering

### Out of Scope Standard API support & Features:

- DirectX (any)
- OpenGL(any)
- Hardware supported 2D Rendering
- Render to AI (not optimized for human eyes)
- Software Rendering
- Console Rendering
- WebGL

### Operating Systems:

- Native Linux (Arch / Manjaro, Wayland)
- MacOS

### Ouf of Scope Operating Systems:

- Android
- iOS
- Windows
- Any Browser

### (Available) Hardware

- Nvidia RTX 3080, 12 GB vRAM, 64 GB RAM, AMD Ryzen 7 7800X3D 8-Core
- 4K Resolution, sRGB, 60 fps
- Apple M1 Silicon, 32 GB RAM
