---
project_outline: "[[00-project/01-project-outline]]"
title: "Custom 2D Physics Engine for Games — Presentation 2 V3.5"
text-scale: 80%
h1-scale: 85%
h2-scale: 70%
h3-scale: 80%
table-scale: 75%
---

<!-- @slide 01 Introduction -->
<!-- @slide-theme slate sky gray -->
<!-- @set-align left -->
<!-- @set-gap 0.55 -->

# Custom 2D Physics Engine for Games

**Presentation 2 — Specification and Initial Technical Proposal (V3.5)**

| Author | Sulehan | Neptun | CRX1CQ |
| --- | --- | --- | --- |
| Supervisor | Novák Péter | Project ID | 2026-OL-05 |

**Goal:** Design, implement and evaluate a complete 2D rigid-body engine, with coordinated simulation as the main research focus.

*Extended research proposal; not an implemented or benchmarked system.*

---

<!-- @slide 02 Specification -->
<!-- @slide-theme slate sky gray -->
<!-- @set-align left -->
<!-- @set-gap 0.55 -->

## Specification summary

**02 — Purpose and scope**

**Problem:** Faster individual modules do not guarantee a better engine. Impulses affect predictions; step size affects stability; sleeping affects detection work.

| Core deliverable | Extended research functions |
| --- | --- |
| World, bodies, forces, rotation, integration | Kinematic bodies, joints, islands, sleeping |
| Circle, box and convex polygon contacts | CCD for fast motion |
| Fixed-step solver, friction, restitution | Adaptive coordination policy |
| Public API, test harness, diagnostics | Cache reuse and systematic comparison |

**Excluded:** fluids, soft bodies, 3D and full rendering/game editor.

---

<!-- @slide 03 Existing Engines -->
<!-- @slide-theme slate sky gray -->
<!-- @set-align left -->
<!-- @set-gap 0.55 -->

## Specification summary

**03 — Initial research findings**

| Existing solution | What it teaches us |
| --- | --- |
| [Box2D](https://box2d.org/documentation/md_simulation.html): substeps, islands, buffered events | Coordinate solving and step boundaries |
| [Rapier](https://rapier.rs/docs/user_guides/rust/simulation_structures/): simulation pipeline, CCD and island work | Allocate computation through a unified pipeline |
| [Chipmunk2D](https://files.slembcke.net/chipmunk/release/ChipmunkLatest-Docs/): persistent contacts, group sleeping | Reuse valid state and propagate wake-up |
| Broadmark / Small Steps | Compare workload and quality under controlled conditions |

**Research question:** Can coordinated stepping, contact solving and state revalidation improve the quality–cost trade-off?

Existing mechanisms are not claimed as original contributions.

---

<!-- @slide 04 User Journey -->
<!-- @slide-theme slate sky gray -->
<!-- @set-align left -->
<!-- @set-gap 0.55 -->

## Main user journeys and requirements

**04 — Two users, one engine**

**Users:** 2D game developers and students / researchers.

```mermaid
flowchart LR
 A["Create<br/>world"] --> B["Configure bodies<br/>and settings"]
 B --> C["Run / step"]
 C --> D["Read states/events<br/>Inspect / integrate"]
 D -->|Change or reset| B
 D -->|Continue| C
```

**Developers:** Public API. **Students:** Separate sandbox using the same API. Rendering-independent core.

Sandbox: configure → play → pause/step → inspect → reset. Structural edits only at safe step boundaries.

---

<!-- @slide 05 Requirements -->
<!-- @slide-theme slate sky gray -->
<!-- @set-align left -->
<!-- @set-gap 0.55 -->

## Main user journeys and requirements

**05 — Requirements and acceptance checks**

| ID | Capability | Acceptance check |
| --- | --- | --- |
| FR1 | World, bodies, configuration | Create/remove; reject invalid mass/geometry |
| FR2 | Force, torque, impulse, fixed step | Free fall; rotation |
| FR3 | Detection, friction, restitution | Shape pairs; impacts |
| FR4 | CCD, joints, activity (extended) | Fast-wall; joints; wake-up |
| FR5 | API, events, queries, diagnostics | Committed state; begin/end events; reset |

**Non-functional:** no rendering dependency; repeatability on the same build; reference accuracy/stability tests; median/p95 step time; replaceable modules.

**Provisional targets:** 1% free-fall position error at 1 s (H=1/60 s, sufficient substeps); zero misses in defined analytic CCD cases. Calibrate after baseline tests.

---

<!-- @slide 06 Architecture -->
<!-- @layout AA/BC/BC/BC/BC/BC/BC/BC collapse -->
<!-- @slide-theme slate sky gray -->

<!-- @set-align left -->
<!-- @set-gap 0.4 -->

## Initial technical proposal

**06 — Modular architecture with global coordination**

***

<!-- @set-align left -->
<!-- @set-gap 0.4 -->
<!-- @set-scale 80% -->

```mermaid
flowchart TD
 A["Game / Sandbox / Tests"] --> B["Public API / Commands"]
 B <--> C["Global Step Coordinator"]
 C <--> M["Physics Modules"]
 M <--> W["Shared World State"]
```

***

<!-- @set-align left -->
<!-- @set-gap 0.45 -->
<!-- @set-scale 90% -->

**Physics modules**

- Time management and integration
- Collision detection and CCD
- Contact and joint solver
- Island and activity manager

**Coordinator:** controls execution order, module feedback and cache invalidation; does not replace algorithms.

**Output:** committed states, events and diagnostics through the API.

**Stack:** C++17, CMake, automated tests, separate SFML sandbox.

---

<!-- @slide 07 Coordination Policy -->
<!-- @layout AA/BC/BC/BC/BC/BC/BC/BC collapse -->
<!-- @slide-theme slate sky gray -->

<!-- @set-align left -->
<!-- @set-gap 0.4 -->

## Initial technical proposal

**07 — Main research: coordination policy**

***

<!-- @set-align left -->
<!-- @set-gap 0.45 -->
<!-- @set-scale 90% -->

**Time management**

Fixed outer step `H`; synchronized substeps `h = H/n`.

**Motion risk**

Travel / local feature scale → choose global substeps and flag CCD.

**Changed velocity or new contacts**

Refresh affected bounds and contacts.

**Contact or joint error**

Increase island solver iterations within a cap.

***

<!-- @set-align left -->
<!-- @set-gap 0.45 -->
<!-- @set-scale 90% -->

**Low activity**

Sleep eligible islands; wake before solving.

**Work limit**

Log overload; conservative fallback; no unchecked advance.

**Scheduling rules**

Deterministic thresholds, not wall-clock decisions. Global substeps first; independent island clocks deferred.

**Hypothesis**

Better quality at comparable cost, or lower cost at comparable quality.

---

<!-- @slide 08 Global Pipeline -->
<!-- @layout AA/BC/BC/BC/BC/BC/BC/BC collapse -->
<!-- @slide-theme slate sky gray -->

<!-- @set-align left -->
<!-- @set-gap 0.4 -->

## Initial technical proposal

**08 — One outer simulation step**

***

<!-- @set-align left -->
<!-- @set-gap 0.4 -->
<!-- @set-scale 80% -->

```mermaid
flowchart TD
 A["1. Prepare"] --> B["2. Calculate"]
 B --> C["3. Validate / Advance"]
 C -->|More substeps| B
 C -->|Complete| D["4. Commit"]
```

**Time rule:** All bodies reach the same outer-step clock.

***

<!-- @set-align left -->
<!-- @set-gap 0.45 -->
<!-- @set-scale 85% -->

**1. Prepare:** apply commands, wake bodies, choose global substeps.

**2. Calculate:** integrate forces, refresh bounds and contacts, update islands, solve velocities.

**3. Validate / Advance:** revalidate motion and CCD, advance with TOI, refresh contacts and correct positions.

**4. Commit:** update caches and sleeping; publish states and events.

**Safe boundaries:** structural edits wait; one-shot impulses apply once, persistent forces across the intended step.

---

<!-- @slide 09 Scheduling Example -->
<!-- @layout AA/BC/BC/BC/BC/BC/BC/BC collapse -->
<!-- @slide-theme slate sky gray -->

<!-- @set-align left -->
<!-- @set-gap 0.4 -->

## Initial technical proposal

**09 — Concrete example: motion-aware substeps**

***

<!-- @set-align left -->
<!-- @set-gap 0.5 -->
<!-- @set-scale 90% -->

**Constant-velocity translation heuristic**

`travel = |v| * H`

`risk = travel / feature_scale`

`n = clamp(`

`ceil(max_active_risk / 0.5), 1, 8)`

**Example settings**

- Outer step: H = 1/60 s
- Local feature scale: 0.1 m

*Threshold and cap are provisional.*

***

<!-- @set-align left -->
<!-- @set-gap 0.45 -->
<!-- @set-scale 90% -->

| Speed (m/s) | Travel (m) | Risk | n |
| --- | --- | --- | --- |
| 0.6 | 0.01 | 0.1 | 1 |
| 12 | 0.20 | 2 | 4 |
| 60 | 1.00 | 10 | 8 (cap) |

**Together:** 8 global substeps.

Rotation, acceleration and thin features require conservative extensions. CCD and motion revalidation remain necessary.

*Illustrative calculations, not measured results.*

---

<!-- @slide 10 Implementation Plan -->
<!-- @slide-theme slate sky gray -->
<!-- @set-align left -->
<!-- @set-gap 0.55 -->

## Semester-2 implementation plan

**10 — Proposed 14-week semester plan**

| Weeks | Deliverable | Exit condition |
| --- | --- | --- |
| 1–3 | Math, state, API, fixed-step dynamics | Analytic movement tests |
| 4–6 | Broad/narrow phase, impulses, sandbox | Shape-pair and contact tests |
| 7–9 | CCD, joints, islands, sleeping (staged) | Fast-wall, joint, wake-up tests |
| 10–11 | Coordination, invalidation, diagnostics | Replay and state-contract tests |
| 12–14 | Benchmarks, ablation, documentation | Quality–cost curves and limitations |

**Priority:** stable core and fixed-policy baseline. Defer advanced rotational CCD, revolute joints and SoA if needed.

*Proposed teaching weeks, not official calendar dates.*

---

<!-- @slide 11 Risks and Next Steps -->
<!-- @slide-theme slate sky gray -->
<!-- @set-align left -->
<!-- @set-gap 0.55 -->

## Open risks and next steps

**11 — Open risks and next steps**

| Risk | Mitigation / next action |
| --- | --- |
| Coordination cost / substep inflation | Profile vs fixed policy; cap and report work |
| Stale bounds, impulses, sleep state | Invalidation and wake-up tests |
| Tunneling / unstable constraints | Analytic CCD, residual and penetration tests |
| Scope too large | Stable core before extensions |
| Research overlap | Literature review; evaluate the policy |

**Current output:** literature-informed architecture, state rules, scheduling example, evaluation protocol.

**Next:** baseline, contract tests, threshold calibration, controlled comparisons. No confirmed novelty or experimental improvement yet.
