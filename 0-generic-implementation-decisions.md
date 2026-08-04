---
type: Sehnsucht Implementation
belongs_to: "[[sehnsucht-engine]]"
_organized: true
status: Active
---
# #0 - Generic Implementation Decisions

Decisions that apply to every implementation step of [[Sehnsucht Engine]]. Step-specific decisions live in their own numbered note; when a decision turns out to outlive its step, it gets promoted here or into the affected domain note.

---

## Workflow

- Every implementation step gets its own numbered note (#1, #2, …) so the build can be retraced later
- Step notes track progress via the `status` property: **Draft** (planning/design), **In progress** (writing code), **Done** (success criteria met on both machines *and* Retrospective filled in). This note (#0) stays **Active** permanently — it has no lifecycle
- Each step note records: **Goal**, **Why this step**, **Scope** (does / does not), **Decisions made in this step**, **Success criteria**, and a **Retrospective** filled in after the step is done
- A step is only done when its success criteria are met on **both** target machines (Linux/Wayland and macOS)
- Working mode follows [[Sehnsucht Engine]]: discuss → plan → mentor generates code → Raphael writes and understands it

## Language, Build & Toolchain

- Language: **Zig** (see [[Sehnsucht Engine]])
- Build: `zig build` with `build.zig` / `build.zig.zon`; no external build system
- Pin one Zig release and record it here; upgrade deliberately between steps, never mid-step
  - Currently pinned: _(fill in installed version at start of step #1)_
- Formatting: `zig fmt`, no debate

## Libraries

- **C interop via `@cImport` directly against C headers** — no Zig wrapper libraries for now. Wrappers hide what the API actually does; for learning, transparency beats ergonomics. Revisit once the raw API is understood.
- **GLFW** implements the [[Platform & Window]] domain: window, surface creation, input, event loop. Chosen over SDL3 because it does exactly window+surface+input and nothing more (matching the domain's slim scope) and every Vulkan learning resource assumes it. SDL3 is the fallback if platform needs grow (audio, gamepads).
- **LunarG Vulkan SDK** installed on both machines: provides the loader, validation layers, and MoltenVK on macOS (see [[Graphics & Visualization]] decisions)

## Code Conventions

- Errors are Zig error unions everywhere; no silent failures. Fatal path = log the error, exit cleanly (consistent with the device-lost decision in [[Graphics & Visualization]])
- **Validation layers ON in debug builds, off in release.** A step is not done while validation errors are printed.
- Code structure mirrors the domain notes: platform/window code and renderer code live in separate modules from day one, talking only through the thin contract described in [[Graphics & Visualization]] (platform hands over a surface and resize events; renderer never calls into the windowing system)

## Code Repository

- Engine code lives **outside the vault** in a sibling folder with its own git repo and remote: `~/Personal/rqrb-sehnsucht`. The vault holds notes only — a code repo nested inside the vault would pollute the note list and nest git repos.
- Split of responsibilities: the vault is the source of truth for decisions and rationale (this note + the numbered step notes); the repo carries a thin `AGENTS.md` (with `CLAUDE.md` shim) holding only the mechanical rules, pointing back here for the why.
- **One branch per implementation step**, named after the step note: `step-N-<note-slug>` (e.g. `step-1-generic-app-only-showing-green`). The branch is created when the step note flips to **In progress**; merging into `main` is gated on the same criteria as **Done** (success criteria met on both machines). So `main` only ever contains completed steps, the merge commit gets tagged `step-N`, and git history and step notes mirror each other one-to-one. Small follow-up fixes to an already-done step go directly on `main`.

## Open

- **Zig version pin** (see Toolchain above): fill in once Raphael has checked/installed Zig, before writing step #1 code
