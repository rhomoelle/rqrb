---
type: Sehnsucht Implementation
belongs_to: "[[sehnsucht-engine]]"
Domains:
  - "[[Platform & Window]]"
  - "[[Graphics & Visualization]]"
Status: In progress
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

- **Dynamic rendering, not legacy render passes.** The clear happens via `loadOp = CLEAR` when beginning rendering — the same mechanism real rendering will use later, and far less boilerplate than `VkRenderPass`/`VkFramebuffer`. Supported by MoltenVK.
- **…but via the** `VK_KHR_dynamic_rendering` **extension, not Vulkan 1.3 core.** The installed SDK (`1.3.250.0`) ships MoltenVK 1.2.4, whose ICD reports `api_version: 1.2.0` — 1.3 core is simply not available on the Mac. `libMoltenVK.dylib` *does* export `vkCmdBeginRenderingKHR`, so the feature is there under its extension name. Concretely: `apiVersion = VK_API_VERSION_1_2` in `VkApplicationInfo`, `VK_KHR_dynamic_rendering` enabled as a device extension with `VkPhysicalDeviceDynamicRenderingFeaturesKHR` chained into device creation, and `vkCmdBeginRenderingKHR` / `vkCmdEndRenderingKHR` at the call site.
- **The instance's** `apiVersion` **is a ceiling, not a floor — so the KHR extension is the only road on** ***both*** **machines.** Requesting `VK_API_VERSION_1_2` in `VkApplicationInfo` forbids using functionality above 1.2, so even on the RTX 3080, where dynamic rendering is core 1.3, `vkCmdBeginRendering` is off limits to this program. The earlier reading of this decision was wrong: the Mac and the Linux box do not take different paths, they take the same extension path for different reasons. The capability check still accepts *either* signal — extension present *or* device reporting ≥1.3 — but only so that a 1.3-core-only device is not silently rejected; `Device.init` then refuses it explicitly with `DynamicRenderingUnavailable`, because a 1.2 instance could not use it anyway. The `dynamic_rendering_is_core` flag therefore survives as information, not as a branch. It becomes a real branch only after the SDK upgrade raises the requested version.
- **MoltenVK is a portability driver** (`is_portability_driver: true`), so the instance needs `VK_KHR_portability_enumeration` plus `VK_INSTANCE_CREATE_ENUMERATE_PORTABILITY_BIT_KHR`, and the device needs `VK_KHR_portability_subset`. This requirement does **not** go away with a newer SDK — it is inherent to running Vulkan on Metal.
- **Toolchain deliberately not upgraded mid-step.** Vulkan is officially at 1.4 and MoltenVK at 1.4.2, which would make dynamic rendering plain core and delete the KHR workaround above. Deferred on purpose per [[#0 - Generic Implementation Decisions]]: step #1 finishes on the installed SDK, the upgrade becomes its own step — and covers both machines together, since mismatched SDKs across the two targets would be worse than matching old ones.
- **Clear color: pure green** `(0.0, 1.0, 0.0, 1.0)` — deliberately obnoxious so a wrong color or black frame is unmissable.
- Resize is handled by reacting to the out-of-date error at acquire/present time, not by listening to resize callbacks (the more robust habit, per [[Graphics & Visualization]])
- **Libraries come from system packages, not vendored builds:** GLFW from the OS package manager (pacman on Arch, Homebrew on macOS), Vulkan loader + headers from the already-installed LunarG SDK; `build.zig` links them as system libraries. Vendoring GLFW via `build.zig.zon` for reproducible builds is a later concern — two dev machines don't need it yet.
- **No** `pkg-config` **on the macOS machine**, so `build.zig` spells out Homebrew's `/opt/homebrew/include` and `/opt/homebrew/lib` explicitly for macOS targets; on Arch the default search paths already cover it. The include/library paths hang off the platform **module**, not the executable — that is what keeps GLFW headers reachable from platform code and invisible to renderer code, enforcing the module boundary at build level rather than by convention.
- \*\*The platform module owns the surface's whole lifetime — creation \*and\* destruction. – \*\*\`Window.createSurface\` makes it, \`platform.destroySurface\` destroys it; the renderer receives the handle, stores it for swapchain recreation, and never frees it. Ordering is expressed in `main` through plain \`defer\`, which unwinds swapchain → device → surface → instance → window. Splitting creation and destruction across the module boundary would have put half of an object's life on each side; keeping both in \`platform\` means the boundary carries a borrowed handle and nothing else.
- **GLFW's** \`glfwCreateWindowSurface\` **is declared by hand instead of through** \`@cImport\`. GLFW only exposes that prototype behind \`GLFW\_INCLUDE\_VULKAN\`, which makes \`glfw3.h\` pull \`vulkan.h\` into the platform module's own \`@cImport\` block — and a second import of that header produces a second, incompatible set of Zig types, exactly what \`src/vulkan.zig\` exists to prevent. One five-line \`extern fn\` written against the shared module's types keeps a single Vulkan type universe. A deliberate, narrowly scoped deviation from the "\`@cImport\` against raw headers, no wrappers" rule in [[#0 - Generic Implementation Decisions]]: one function, not a wrapper layer.
- \`VK\_KHR\_portability\_subset\` **is spelled as a string literal**, because its name macro lives in \`vulkan\_beta.h\`, which \`vulkan.h\` only includes under \`VK\_ENABLE\_BETA\_EXTENSIONS\` — unreachable from our \`@cImport\`. Nothing about portability on macOS is actually beta; the guard is an artefact of how the header ships.


## Build order (milestones)

1. **(DONE)** GLFW window opens and closes cleanly — no Vulkan yet
2. **(DONE)** Vulkan instance created, validation layers active and silent
3. **(Done)** Surface + device + swapchain created (window still shows nothing)
4. First green frame on screen
5. Stable loop: green survives resizing and minimizing; clean exit with no validation errors

## Success criteria

- [ ] Window opens showing solid green on Linux (Arch/Wayland)
- [ ] Window opens showing solid green on macOS (M1 via MoltenVK)
- [ ] Resizing the window does not crash and stays green
- [ ] Closing the window exits cleanly with **zero validation errors**

## Retrospective

*(fill in after the step is done: what was harder than expected, what was learned, which decisions should be promoted to *[[#0 - Generic Implementation Decisions]]* or a domain note)*

- the output of Claude Code can be hard to read and to understand what's going on - especially if it does pro commandline magic. I also still have to get used to the interface
- Local MoltenVK was old, turns out local Vulkan is, too. Claude and I decided on upgrading to ^1.4 for both in the next step.
- The design decision in milestone 2 are hard to me to understand for now but connecting platform and renderer via *main* sounds about right for me. I want the subsystems to be de-coupled.
- Sometimes code gets mangled when presented by Claude in it's chat window. Writing the files explicitly to its scratchpad helps as a workaround.
