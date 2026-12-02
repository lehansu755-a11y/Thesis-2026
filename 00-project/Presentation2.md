---
project_outline: "[[00-project/01-project-outline]]"
title: "Custom 2D Physics Engine for Games — Presentation 2 V3.5"
text-scale: 80%
h1-scale: 85%
h2-scale: 95%
h3-scale: 85%
table-scale: 80%
---

<!-- @slide 01 Introduction -->
<!-- @slide-theme slate sky gray -->

# Custom 2D Physics Engine for Games

### Presentation 2 — Specification and Initial Technical Proposal (V3.5)

| | |
| --- | --- |
| Author | Sulehan |
| Neptun | CRX1CQ |
| Supervisor | Novák Péter |
| Project ID | 2026-OL-05 |

**Goal:** Design, implement and evaluate a complete 2D rigid-body engine, with coordinated simulation as the main research focus.

*Extended research proposal; not an implemented or benchmarked system.*

---

<!-- @slide 02 Specification -->
<!-- @slide-theme slate sky gray -->

## Specification summary

### 02 — Purpose and scope

**Problem:** Optimizing a single module does not necessarily improve the whole engine. Impulses change motion predictions; step size affects contact stability; sleeping affects detection work.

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

## Specification summary

### 03 — Initial research findings

| Existing solution | What it teaches us |
| --- | --- |
| [Box2D](https://box2d.org/documentation/md_simulation.html): substeps, islands, buffered events | Coordinate solving and step boundaries |
| [Rapier](https://rapier.rs/docs/user_guides/rust/simulation_structures/): simulation pipeline, CCD and island work | Allocate computation through a unified pipeline |
| [Chipmunk2D](https://files.slembcke.net/chipmunk/release/ChipmunkLatest-Docs/): persistent contacts, group sleeping | Reuse valid state and propagate wake-up |
| Broadmark / Small Steps | Compare workload and quality under controlled conditions |

**Research question:** Can a shared policy for time stepping, contact solving and state revalidation improve the quality–cost trade-off?

Existing mechanisms are not claimed as original contributions.

---

<!-- @slide 04 User Journey -->
<!-- @slide-theme slate sky gray -->

## Main user journeys and requirements

### 04 — Two users, one engine

**Users:** 2D game developers and students / researchers.

```mermaid
flowchart LR
 A[Create world] --> B[Configure bodies and settings]
 B --> C[Run or step]
 C --> D[Read states and events]
 D --> E[Inspect or integrate]
 E --> F{Change or reset?}
 F -->|Yes| B
 F -->|No| C
```

Game developers use the public API; students use the same API through a separate sandbox. The core works without rendering.

Sandbox: configure → play → pause/step → inspect → reset. Structural changes occur at safe step boundaries.

---

<!-- @slide 05 Requirements -->
<!-- @slide-theme slate sky gray -->

## Main user journeys and requirements

### 05 — Requirements and acceptance checks

| ID | Capability | Acceptance check |
| --- | --- | --- |
| FR1 | World/body lifecycle and configuration | Create/remove; reject invalid mass and geometry |
| FR2 | Force, torque, impulse and fixed stepping | Free-fall and rotation tests |
| FR3 | Detection, friction and restitution | Shape-pair and impact tests |
| FR4 | CCD, joints and activity (extended) | Fast-wall, joint and wake-up tests |
| FR5 | API, events, queries and diagnostics | Committed state, begin/end events and reset |

**Non-functional:** rendering independence; repeatability on the same build; accuracy/stability measured against reference cases; median/p95 step time; interchangeable internal modules.

Provisional thresholds: 1% free-fall position error at 1 s with H=1/60 s and sufficient substeps; zero misses in the defined analytic CCD cases. Final tolerances after baseline tests.

---

<!-- @slide 06 Architecture -->
<!-- @slide-theme slate sky gray -->

## Initial technical proposal

### 06 — Modular architecture with global coordination

```mermaid
flowchart TD
 G[Game / Sandbox / Tests] --> A[Public API and command queue]
 A --> C[Global Step Coordinator]
 C --> T[Time and integration]
 C --> D[Collision and CCD]
 C --> S[Contacts and joints solver]
 C --> I[Island and activity manager]
 T <--> W[Authoritative world state]
 D <--> W
 S <--> W
 I <--> W
 D --> C
 S --> C
 I --> C
 C --> E[Committed states / events / diagnostics]
 E --> G
```

**Coordinator:** controls execution order, shared signals and invalidation. It does not replace specialist algorithms.

Proposed stack: C++17, CMake, automated tests, separate SFML sandbox.

---

<!-- @slide 07 Coordination Policy -->
<!-- @slide-theme slate sky gray -->

## Initial technical proposal

### 07 — Main research: coordination policy

Fixed outer step `H`; synchronized internal substeps `h = H/n`.

| Shared signal | Coordinator action |
| --- | --- |
| Predicted travel / local feature scale | Choose global substeps; flag CCD work |
| New contacts / changed velocity | Refresh affected bounds and contacts |
| Contact or joint residual | Increase island solver iterations within a cap |
| Low activity over time | Sleep eligible islands; wake before solving |
| Work limit reached | Record overload; conservative fallback, no unchecked advance |

Deterministic thresholds; no wall-clock-driven simulation decisions. Global substeps first; independent island clocks are deferred.

**Hypothesis:** coordinated resource allocation can improve quality at comparable cost, or reduce cost at comparable quality.

---

<!-- @slide 08 Global Pipeline -->
<!-- @slide-theme slate sky gray -->

## Initial technical proposal

### 08 — One outer simulation step

```mermaid
flowchart TD
 A[Apply commands and wake] --> B[Choose synchronized substeps]
 B --> C[Integrate external forces]
 C --> D[Refresh bounds and contacts]
 D --> E[Update islands and solve velocities]
 E --> F[Revalidate motion / CCD]
 F --> G[Advance with TOI handling]
 G --> H[Refresh contacts / correct positions]
 H --> I{Outer step complete?}
 I -->|No| C
 I -->|Yes| J[Update caches and sleeping]
 J --> K[Commit states and events]
```

All bodies reach the same outer-step clock. Structural edits wait for safe boundaries. Apply one-shot impulses once; persistent forces across the intended step.

---

<!-- @slide 09 Scheduling Example -->
<!-- @slide-theme slate sky gray -->

## Initial technical proposal

### 09 — Concrete example: motion-aware substeps

Simplified scheduling heuristic for translation at constant velocity:

`travel = |v| * H`, `risk = travel / feature_scale`

`n = clamp(ceil(max_active_risk / 0.5), 1, 8)`

For H = 1/60 s and a local feature scale of 0.1 m:

| Speed | Estimated travel | Risk | Requested n |
| --- | --- | --- | --- |
| 0.6 m/s | 0.01 m | 0.1 | 1 |
| 12 m/s | 0.20 m | 2 | 4 |
| 60 m/s | 1.00 m | 10 | 8 (cap) |

If these bodies coexist, the whole world uses 8 substeps. Rotation, acceleration and thin features require conservative extensions; CCD and revalidation remain necessary.

*Illustrative calculations, not measured results; threshold and cap are provisional.*

---

<!-- @slide 10 Implementation Plan -->
<!-- @slide-theme slate sky gray -->

## Semester-2 implementation plan

### 10 — Proposed 14-week semester plan

| Weeks | Deliverable | Exit condition |
| --- | --- | --- |
| 1–3 | Math, state, API, fixed-step dynamics | Analytic movement tests pass |
| 4–6 | Broad/narrow phase, impulse solver, sandbox | Supported shape pairs and contacts pass |
| 7–9 | CCD, joints, islands and sleeping (staged) | Fast-wall, joint and wake-up tests |
| 10–11 | Coordination, invalidation, diagnostics | Replay and state-contract tests |
| 12–14 | Benchmarks, ablation, documentation | Recorded quality–cost curves and limitations |

**Priority:** finish a stable core first. If time is limited, defer advanced CCD rotation, revolute joints and SoA optimization; preserve the fixed-policy baseline.

Relative teaching weeks are proposed, not official calendar dates.

---

<!-- @slide 11 Risks and Next Steps -->
<!-- @slide-theme slate sky gray -->

## Open risks and next steps

### 11 — Open risks and next steps

| Risk | Mitigation / next action |
| --- | --- |
| Coordination overhead or global substep inflation | Profile; compare against fixed policy; cap and report work |
| Stale bounds, impulses and sleeping state | Explicit invalidation and wake-up tests |
| Tunneling or unstable constraints | Analytic CCD cases; residual and penetration tests |
| Scope too large | Deliver stable core before extensions |
| Overlap with existing research | Extend literature review; evaluate policy, not mechanism names |

**Current output:** literature-informed architecture, concrete state rules, scheduling example and evaluation protocol.

**Next:** prototype baseline, verify contracts, calibrate thresholds and run controlled comparisons. No confirmed novelty or experimental improvement yet.
