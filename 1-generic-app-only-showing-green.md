---
type: Sehnsucht Implementation
belongs_to: "[[sehnsucht-engine]]"
Domains:
  - "[[Platform & Window]]"
  - "[[Graphics & Visualization]]"
status: Draft
---
# #1: Open a generic app and show nothing else but green

## Goal

A Zig executable that opens a window filled entirely with solid green and keeps it green until the window is closed. Runs on both target machines. Nothing else.

## Why this step

Clearing the screen to a color is the smallest program that forces the **entire Vulkan skeleton** end-to-end: instance → surface → device → swapchain → command buffers → synchronization → present loop. It needs **zero shaders, zero pipelines, zero geometry** — a clear is expressed purely as a "load operation" on the swapchain image. Everything built here is permanent infrastructure; later steps only add to it.

---

## Scope: what it does and what it does not

**Does:**

- GLFW window creation and event loop ([[Platform & Window]])
- Vulkan instance with validation layers (debug builds)
- Surface creation, handed from platform code to renderer per the contract in [[Graphics & Visualization]]
- Physical device selection (must support presenting to the surface) and logical device creation
- Swapchain creation, FIFO present mode
- 2 frames in flight: per-frame command buffers, semaphores, fences
- Render loop: acquire image → record a command buffer that clears to green → submit → present
- Swapchain recreation on `VK_ERROR_OUT_OF_DATE_KHR` / `SUBOPTIMAL` (window resize must not crash)
- Clean shutdown: everything destroyed in order, zero validation errors on exit

**Does not:**

- No shaders, no graphics pipeline, no vertex data
- No depth buffer
- No input handling beyond the window close button
- No frame timing / delta time
- No abstraction layers — this step is allowed to be plain, linear code; patterns get extracted later when there is something to abstract over

---

## Decisions made in this step

- **Dynamic rendering (Vulkan 1.3), not legacy render passes.** The clear happens via `loadOp = CLEAR` when beginning rendering — the same mechanism real rendering will use later, and far less boilerplate than `VkRenderPass`/`VkFramebuffer`. Supported by MoltenVK.
- **Clear color: pure green `(0.0, 1.0, 0.0, 1.0)`** — deliberately obnoxious so a wrong color or black frame is unmissable.
- Resize is handled by reacting to the out-of-date error at acquire/present time, not by listening to resize callbacks (the more robust habit, per [[Graphics & Visualization]])

## Build order (milestones)

1. GLFW window opens and closes cleanly — no Vulkan yet
2. Vulkan instance created, validation layers active and silent
3. Surface + device + swapchain created (window still shows nothing)
4. First green frame on screen
5. Stable loop: green survives resizing and minimizing; clean exit with no validation errors

## Success criteria

- [ ] Window opens showing solid green on Linux (Arch/Wayland)
- [ ] Window opens showing solid green on macOS (M1 via MoltenVK)
- [ ] Resizing the window does not crash and stays green
- [ ] Closing the window exits cleanly with **zero validation errors**

## Retrospective

_(fill in after the step is done: what was harder than expected, what was learned, which decisions should be promoted to [[#0 - Generic Implementation Decisions]] or a domain note)_
