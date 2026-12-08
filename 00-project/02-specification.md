---
project_outline: "[[00-project/01-project-outline]]"
---
# Custom 2D Physics Engine for Games — Specification

Supervisor: Novák Péter · Project ID: 2026-NP-05

**Status:** Semester-1 design proposal. All implementation, measurements and acceptance results are planned, not achieved. See [Project outline](01-project-outline.md).

## 1. Actors and permissions

The main product is an independent, user-oriented lightweight 2D physics library. It reduces integration and configuration effort while retaining code-based control. Optimising individual algorithms alone does not ensure a stable, efficient engine: changes in velocities, contacts, time steps and activity affect one another.

| Actor | Needs | Responsibility / access |
| --- | --- | --- |
| 2D game developer (primary) | Integrate physics without adopting a new game framework; configure objects and react to interactions | Public C++ API; owns game loop, rendering and game logic |
| Student (secondary) | Observe and understand movement and collisions | Separate sandbox using the same API; configure, run, pause, inspect and reset |

No accounts, authentication or network service are required. The supervisor is an academic stakeholder, not an engine user.

### Proposed MVP and scope

Must-have baseline: independent world, static/dynamic rigid bodies, translation and rotation, forces/torque/impulses, fixed outer step, circle/box/convex polygon contacts, friction and restitution, public API, contact events, sandbox and headless tests. A fixed-policy coordinator establishes the baseline. Adaptive coordination is the staged research objective; kinematic bodies, joints, islands, sleeping and CCD are extensions. Exclude fluids, soft bodies, 3D and a full game engine/editor. Agree final scope with the supervisor before implementation.

## 2. Use cases / user stories

### UC-01 — Integrate the library (primary)
- **Actor:** Game developer.
- **Precondition:** Compatible compiler and built physics library are available.
- **Main flow:** Link the core; create a world with defaults or a configuration; define static and dynamic bodies; schedule physics steps from the game loop; read body states and events; update the game's own rendering and logic.
- **Alternative / error flows:** Invalid geometry, mass or settings are rejected with a clear error; no partially created body remains.
- **Postcondition:** A developer-defined scene runs without changing engine internals or linking SFML.

### UC-02 — Change physical objects during gameplay
- **Actor:** Game developer.
- **Precondition:** World and valid body IDs exist.
- **Main flow:** Apply force, torque or impulse; submit creation, removal or property changes; apply commands at a safe step boundary; advance the world; consume committed states and events.
- **Alternative / error flows:** Reject stale IDs and invalid values; queue permitted changes rather than mutating a solver pass; report failures.
- **Postcondition:** The next committed state reflects legal changes and affected collision caches have been invalidated.

### UC-03 — Configure simulation behaviour
- **Actor:** Game developer.
- **Precondition:** A world is available.
- **Main flow:** Use defaults first; optionally configure gravity, time step, materials and supported coordination settings through code; select fixed baseline or adaptive policy when available; inspect diagnostics if necessary.
- **Alternative / error flows:** Reject unsupported settings; report work-limit saturation and limitations rather than silently accepting unsafe advances.
- **Postcondition:** The developer can control required behaviour without managing individual internal modules.

### UC-04 — Observe physics in the sandbox
- **Actor:** Student.
- **Precondition:** Separate sandbox is available.
- **Main flow:** Create/configure a scene; select bodies and edit their properties; Play; Pause or Step; inspect state and contact overlays; Reset to the saved pre-Play scene.
- **Alternative / error flows:** Invalid settings are explained without changing the last valid configuration. Running/paused sandbox edits are initially locked for reproducibility; Reset returns to configuration.
- **Postcondition:** The student can observe and repeat a simulation through the same public API.

## 3. Functional requirements

| ID / Requirement | Acceptance criteria | Priority |
| --- | --- | --- |
| FR1 — Create a world and bodies; stable IDs; configure properties | Given valid body definitions, create distinct bodies; remove a body and reject its stale ID; reject invalid mass or geometry without mutation. | Must |
| FR2 — Force, torque, impulse and fixed-step movement | Given a known initial state, compare free fall, constant force, rotation and impulse against reference solutions with documented tolerance; static bodies do not integrate forces. | Must |
| FR3 — Detect supported shape pairs | Given overlapping and separated circles, boxes and convex polygons (including rotated boxes), obtain valid contact normals/depths for supported contacts and no false contacts beyond tolerance. | Must |
| FR4 — Resolve contacts | Given bounce, sliding and simple stack tests, apply restitution, friction and bounded penetration correction; report residual errors against documented tolerances. | Must |
| FR5 — Public API, state queries and events | Given a game-style client, create, step, read and remove bodies without graphics; Begin/End occur on the corresponding committed contact transitions. | Must |
| FR6 — Safe runtime configuration | Given a valid change submitted between steps, the following step uses the updated state; invalid or stale commands cannot corrupt existing state. | Must |
| FR7 — Fixed-policy coordinator | Given a configured outer step, execute the defined module order, publish one committed state and apply one-shot impulses once. | Must |
| FR8 — Sandbox | Given a valid custom scene, Play, Pause, Step, Inspect and Reset behave as specified; Reset restores the configured initial scene. | Must |
| FR9 — Tests and diagnostics | Run repeatable headless tests and record step times, candidate pairs, confirmed contacts and relevant quality metrics. | Must |
| FR10 — Adaptive coordination | Given contrasting workloads, log risk, substep and solver decisions; compare against fixed baseline under equivalent inputs and quality criteria. | Should |
| FR11 — CCD | Given defined analytic fast-wall cases, detect impacts without misses within the supported domain; report unsupported cases. | Should |
| FR12 — Islands and sleeping | Given disconnected groups and a sleeping body struck by an active body, correctly group independent constraints and wake affected bodies before solving. | Should |
| FR13 — Kinematic bodies and joints | Given prescribed motion or a supported distance constraint, verify the expected interaction and bounded joint error. | Should |
| FR14 — Advanced policies, additional joints or adapters | Demonstrate a compatible replacement through a documented module contract, without requiring the client to change unrelated code. | Could |

Must = required core product; Should = staged important extension; Could = optional if time permits. The research comparison is a planned deliverable, not a guarantee of improvement. Core features take precedence if feasibility limits arise.

## 4. Business rules and constraints

| Rule or constraint | Rationale |
| --- | --- |
| Use metres, kilograms and seconds, X right/Y up; rendering conversion belongs to the client. | Consistent physical units and independent rendering. |
| Dynamic bodies need positive finite mass/inertia and valid geometry; static bodies have zero inverse mass/inertia. | Avoid undefined dynamics. |
| Circle radius and box extents are positive; convex polygons are finite, nondegenerate and consistently wound. | Predictable collision geometry. |
| A fixed outer step H advances the common simulation clock; internal synchronized substeps sum to H. | Consistent time across modules and separation from rendering FPS. |
| Structural edits are applied only at safe boundaries; no solver re-entry. | Prevent invalid body references and inconsistent contacts. |
| Persistent step forces act across substeps; a one-shot impulse is applied only once; clear step force accumulators after commit. | Avoid accidental force/impulse multiplication. |
| AABB candidates are not confirmed collisions; deduplicate pairs and filter inappropriate static-static solves. | Correct contact accounting. |
| Geometry, transform, velocity and activity changes invalidate dependent caches where relevant. | Avoid stale predictions and missed interactions. |
| Events and snapshots represent committed states; define Begin/End from contact transitions, not every internal substep. | Stable game-facing event semantics. |
| Body removal invalidates handles and associated caches; event payloads must not expose dangling references. | Safe lifetime management. |
| Work limits have explicit diagnostics and a documented safe fallback; never claim an unchecked advance is safe. | Bounded workload without hiding errors. |
| The sandbox's edit lock is a UI choice, not a restriction on safe runtime API changes. | Preserve developer flexibility. |

Exceptional cases to test: zero/negative time step, nonfinite values, invalid polygon, stale body ID, simultaneous contacts, empty world, dense grid cells, body deletion while a contact exists, capped substeps and unsupported fast-motion cases.

## 5. User interface and workflow

The developer interface is the Public C++ API, not a mandatory GUI. Defaults should support a simple world without requiring manual selection of every algorithm; advanced settings remain accessible through code. The optional sandbox provides a small visual interface for students.

```mermaid
flowchart LR
 A[Create world] --> B[Configure bodies and settings]
 B --> C[Run or step]
 C --> D[Read committed states and events]
 D --> E[Game logic and rendering]
 E --> F{Continue?}
 F -->|Yes| B
 F -->|No| G[Dispose world]
```

### Developer API sketch (illustrative, not implemented)

```cpp
WorldConfig config;
PhysicsWorld world(config);
BodyId ball = world.createBody(ballDef);
world.applyForce(ball, inputForce);
world.step();
auto state = world.getBodyState(ball);
auto events = world.getCollisionEvents();
```

The client supplies its own body definitions, schedules fixed physics steps and reads results. A separate rendering loop may run at another frequency. The core contains no hard-coded demo scenes.

### Sandbox low-fidelity wireframe

```mermaid
flowchart TB
 subgraph Window["Physics Sandbox window"]
 direction TB
 T["Toolbar: Play / Pause / Step / Reset"]
 subgraph Main["Main workspace"]
 direction LR
 L["Scene / body list<br/>Add / remove / select"]
 V["Simulation viewport<br/>Bodies / AABB / contact overlays"]
 R["Inspector<br/>Position / shape / mass / velocity<br/>Friction / restitution / world settings"]
 end
 D["Status and diagnostics: step count / contacts / errors"]
 T ~~~ Main
 Main ~~~ D
 end
```

This is a low-fidelity layout proposal rather than a finished GUI. Scene selection and object selection do not modify physics by themselves. In configuration mode the inspector permits editing; during running and paused inspection it displays committed values.

```mermaid
stateDiagram-v2
 [*] --> Configuration
 Configuration --> Running: Play / save initial scene
 Running --> Paused: Pause
 Paused --> Running: Resume
 Paused --> Paused: Step once
 Running --> Configuration: Reset
 Paused --> Configuration: Reset
```

## 6. Non-functional requirements

| Requirement | How it will be verified |
| --- | --- |
| Easy integration: independent core, minimal mandatory external dependencies | Build and run two independent headless clients with the same core; record dependencies and setup steps. |
| Simple usage and configuration | Document a minimal create/step/query example; count mandatory settings and API calls; compare fixed vs automatic tuning effort in representative scenarios. |
| Flexible control | Configure supported settings through code and demonstrate manual baseline alongside automatic policy when available. |
| Accuracy and stability | Compare analytic and reference tests; record position/velocity errors, penetration, residual speeds and missed impacts. |
| Predictable workload | Record median, P95 and maximum step time, memory usage and coordinator overhead on documented hardware. |
| Repeatability | Repeat ordered inputs and seeds on the same build and platform; compare states within defined tolerance. Cross-platform bitwise equality is not promised. |
| Maintainability | Separate core, sandbox and tests; explicit interfaces and state ownership; verify module replacement where supported. |
| Robustness | Invalid-input and lifecycle regression tests; diagnostics for overload and unsupported cases. |
| Portability | CMake build on documented supported toolchains; test available platforms rather than promising universal compatibility. |

Provisional targets from Presentation 2: free-fall position error within 1% at 1 s with H = 1/60 s and sufficient substeps; zero misses in the defined analytic CCD cases if CCD is delivered. Calibrate tolerances, solver and substep caps after baseline tests. No benchmark or usability results exist yet.

## 7. Open questions and risks

| Question / risk | Impact | Owner | Resolution / decision |
| --- | --- | --- | --- |
| Final MVP and extension scope | Schedule and completeness | Student / supervisor | Confirm staged scope; stable core first. |
| C++ standard and build toolchains | Integration compatibility | Student | Select supported standard before implementation. |
| Global substep inflation from one fast body | Unnecessary work across world | Student | Measure overhead, consider targeted CCD and per-island solver effort. |
| Stale caches after impulses or structural changes | Incorrect detection | Student | Define invalidation contracts and regression tests. |
| Stacking instability and tunnelling | Simulation quality | Student | Measure residuals, penetration and missed impacts; document limitations. |
| Uniform Grid sensitivity to scale and density | Candidate explosion | Student | Test multiple distributions and configurable cell size. |
| Overlap with existing physics engines | Research contribution | Student / supervisor | Review existing mechanisms; evaluate combined policy rather than claim invention. |
| Automatic tuning hides instability | User trust | Student | Expose diagnostics, limits and manual overrides. |
| Projects Board URL and consultation feedback | Formal course compliance | Student | Verify actual board and record feedback; no invented approval. |

## 8. Initial technical specification proposal

### Proposed solution

Use a modular monolith delivered as an independent native C++ library with a small public API and shared authoritative world state. Internals are system-centric, with explicit state ownership. A Global Step Coordinator manages execution order, policy decisions and cross-module validation. The separate SFML sandbox is an API client, not part of the core. Start with one thread and straightforward data structures; introduce complexity only when justified by evidence.

### Technology direction

| Area | Candidate technology / approach | Reason | Open question / risk |
| --- | --- | --- | --- |
| Language | C++ | Native library integration, reusable standard containers/RAII, future compatible C/C++ collision-library adapters | Exact standard and supported ABI/toolchains TBD |
| Build | CMake | Separate core, sandbox and test targets | Verify clean build and packaging |
| World state | Contiguous body storage, stable external IDs, module-specific caches | Reduce duplication and support safe access | Profile before switching to SoA |
| Integration | Semi-implicit Euler, fixed outer step | Simple, testable baseline | Accuracy and stability under larger steps |
| Broad phase | Configurable Uniform Grid, cached unchanged static occupancy, deduplicated candidates | Simple spatial partitioning and replaceable interface | Dense scenes and large colliders; compare alternatives if justified |
| Narrow phase | Circle special cases and SAT for convex polygons/boxes | Supported convex shape contact tests | Contact manifold and degeneracy handling |
| Solver | Iterative sequential impulses, friction, restitution, bounded correction | Practical rigid-body baseline | Convergence and stack stability |
| Coordination | Fixed baseline, then feedback-based policy | Reduce manual tuning and unnecessary work | Overhead and quality trade-off |
| Sandbox | SFML separate executable | Independent visual validation | UI implementation effort |
| Tests | Headless unit/integration tests and reproducible benchmark harness | Validate correctness and research claims | Hardware and scenario selection |

C++ is selected for user-oriented integration and developer reuse, not a claim that C++ is faster than every other language. C offers a small native baseline but more manual infrastructure; C# offers convenient development with managed-runtime considerations; Rust offers native execution and memory-safety tools but a different integration and learning trade-off. The exact C++ standard remains undecided. Any third-party adapter must be optional and reviewed for interface and licensing compatibility.

### Initial architecture sketch

```mermaid
flowchart TD
 G[Game application] --> A[Public API]
 S[Optional SFML sandbox] --> A
 A --> C[Global Step Coordinator]
 C --> T[Time and integration]
 C --> D[Collision and CCD]
 C --> R[Contact and joint solver]
 C --> I[Island and activity manager]
 T <--> W[Shared world state]
 D <--> W
 R <--> W
 I <--> W
 D --> C
 R --> C
 I --> C
 C --> E[Committed states / events / diagnostics]
 E --> A
```

The coordinator orchestrates rather than replaces physics algorithms. Each module has explicit read/write responsibilities. The world owns bodies, transforms, velocities and material state; collision modules own derived bounds, candidate pairs and contacts; the solver owns temporary constraint data. Stable IDs are distinct from storage indices. A change list and dirty flags identify affected data; cache reuse requires validation of dependencies, not merely an unchanged body flag.

### Simulation step and coordination policy

```mermaid
flowchart LR
 A[Prepare] --> B[Calculate]
 B --> C[Validate and advance]
 C -->|Repeat remaining substeps| B
 C -->|Outer step complete| D[Commit]
```

Prepare: apply queued commands, wake eligible bodies, select substeps. Calculate: integrate forces, refresh relevant bounds and contacts, build islands when available, solve velocities. Validate/advance: recheck motion after impulses, use supported CCD/time of impact when required, advance and correct contacts. Commit: update caches, sleeping, state and events.

| Signal | Proposed coordinator action |
| --- | --- |
| Travel relative to feature scale | Choose synchronized substeps and flag supported CCD |
| Contact or velocity changes | Revalidate affected bounds, motion predictions and contact data |
| Contact/joint residual error | Allocate additional solver effort to relevant islands within caps |
| Low activity | Sleep eligible islands and propagate wake-up |
| Work limit | Report overload and use a validated conservative fallback |

Illustrative heuristic: travel = speed × H; risk = travel / feature scale; n = clamp(ceil(max active risk / 0.5), 1, 8). For H = 1/60 s and feature scale = 0.1 m, speeds 0.6, 12 and 60 m/s yield individual estimates 1, 4 and 8 (capped); the synchronized world uses 8. This exposes global over-computation and does not replace CCD. Rotation, acceleration and thin features require conservative extensions. The threshold and cap are provisional. Independent island clocks are deferred.

### Feasibility and technical risks

| Assumption | Validation planned for semester 2 | Fallback |
| --- | --- | --- |
| Core can be integrated without graphics | Two independent headless clients | Simplify build/API boundary |
| Supported convex contact and impulse solver are feasible | Shape-pair, bounce and stack tests | Prioritise reliable circle/box baseline; stage more complex shapes |
| Feedback can improve quality–cost trade-off | Same-engine controlled comparisons | Retain fixed policy and report negative results |
| Cache invalidation can safely reduce work | Compare against full recomputation on controlled scenes | Disable invalid cache reuse |
| CCD and joints can fit the semester | Analytic impact and joint tests | Defer advanced extensions and document limitations |

### Related work and evaluation

Review [Box2D simulation](https://box2d.org/documentation/md_simulation.html), [Rapier simulation structures](https://rapier.rs/docs/user_guides/rust/simulation_structures/) and [Chipmunk2D documentation](https://files.slembcke.net/chipmunk/release/ChipmunkLatest-Docs/) for substeps, islands, CCD, contacts and activity. Existing coordination mechanisms are not original contributions of this project.

Research question: Can a unified policy for stepping, solving and revalidation improve quality at comparable computational cost, or reduce cost at comparable quality, while reducing manual configuration?

Use identical scenes, inputs, seeds, compiler settings and hardware. Compare fixed policy, individual adaptive mechanisms and combined coordination where implemented. Record error, penetration, residual speed, missed impacts, candidate/solver workload, median/P95 step time, memory and coordinator overhead. Include free fall, sparse and dense scenes, stacks, fast motion and mixed workloads. Compare integration steps and mandatory settings through documented client tasks. No result or novelty is asserted before testing.

### Semester-2 implementation plan

| Weeks | Deliverable | Exit condition |
| --- | --- | --- |
| 1–3 | Math, state, API, fixed-step dynamics | Analytic movement and headless integration tests |
| 4–6 | Broad/narrow phase, impulses, sandbox | Shape-pair, contact and workflow tests |
| 7–9 | CCD, joints, islands, sleeping (staged) | Supported fast-wall, joint and wake-up tests |
| 10–11 | Coordination, invalidation, diagnostics | Replay and state-contract tests |
| 12–14 | Benchmarks, ablation, documentation | Quality–cost curves and documented limitations |

Proposed teaching weeks, not official calendar dates. Prioritise stable core and fixed-policy baseline. Supervisor feedback and unresolved decisions will be recorded after consultation; no approval or feedback is inferred.

Related presentations: [Presentation 1](presentation-1.md), [Presentation 2](Presentation2.md). Links use existing filenames pending course naming corrections.
