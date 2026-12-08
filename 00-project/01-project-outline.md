---
name: Sulehan
neptun: CRX1CQ
id: 2026-NP-05
github: https://github.com/lehansu755-a11y/Thesis-2026
github_project: null
supervisor: Novák Péter
---
# Custom 2D Physics Engine for Games

The project aims to design, implement and evaluate an independent, lightweight and configurable 2D rigid-body physics library. Its primary purpose is to help 2D game developers integrate physical simulation into their own projects with a simple API, minimal external dependencies and less manual tuning. Students are secondary users who can observe the same engine through a separate visual sandbox.

The main research focus is Global Step Coordination: a shared policy for coordinating stepping, collision detection, constraint solving and state revalidation. The project will investigate whether this policy can improve the quality–cost trade-off while reducing the developer's configuration effort. Existing coordination mechanisms are not claimed as original contributions.

## Objectives

- **Primary objective:** Deliver a reusable 2D physics core that can be integrated without adopting a specific rendering or game framework.
- **Target users / stakeholders:** 2D game developers (primary), students (secondary); the project supervisor oversees academic scope and evaluation.
- **Measurable success criteria:** Two independent, developer-defined scenes use the same headless library without changing its internals. The library passes motion, supported-shape contact, response and lifecycle tests. The sandbox demonstrates configuration, play, pause, step and reset. Fixed and coordinated policies are compared on the same scenes using documented quality, workload and step-time metrics.
- **User-oriented lightweight design:** Minimise integration steps, mandatory configuration and dependencies; offer useful defaults, code-based configuration and automatic coordination with explicit overrides. Record integration steps, required configuration and example API calls.
- **Constraints:** C++ (standard to be selected before implementation), CMake, minimal core dependencies, no rendering dependency, separate SFML sandbox, fixed outer simulation step, initially single-threaded, version-controlled tests and documentation.

## Scope

### In scope

**Core deliverable / proposed semester-2 MVP**

- Physics World, stable body IDs, static and dynamic rigid bodies, translation, rotation, forces, torque, impulses and fixed-step integration.
- Circle, box and convex polygon colliders; broad and narrow collision detection; contact response with restitution and friction.
- Public C++ API for creation, configuration, safe runtime changes, stepping, state queries and contact events.
- Global Step Coordinator with a fixed-policy baseline and explicit module boundaries, shared world state and validation rules.
- Independent visual sandbox and headless correctness tests, diagnostics and repeatable measurements.

**Staged research extensions**

- Kinematic bodies, joints, islands and sleeping/waking.
- CCD for fast motion, adaptive substeps, local solver effort, change tracking and valid cache reuse.
- Compare fixed policy, individual adaptive mechanisms and combined coordination. Preserve a stable baseline if extensions must be deferred.

### Out of scope

- 3D physics, deformable bodies and fluids.
- Full game engine, rendering engine, game editor, networking or online services.
- Advanced rotational CCD, complex joints and parallel execution as mandatory first-version features.
- Claims of commercial-engine superiority or original algorithms without evidence.

## Notes

- The specification is a design-stage proposal; implementation and benchmark results are not available yet. Scope, tolerances and feasibility assumptions must be confirmed during consultation and prototype testing.
- Presentation 2 is the current technical baseline; Presentation 1 records the earlier, narrower proposal.
- GitHub Projects board: URL not yet verified; the null metadata field must be replaced with the actual board URL before final formal submission.
- Supervisor feedback and final scope approval: not yet recorded in these documents; do not infer approval.
- Related documents: [Specification](02-specification.md), [Presentation 1](presentation-1.md), [Presentation 2](Presentation2.md). Presentation links use current repository filenames pending the separate naming-compliance task.
