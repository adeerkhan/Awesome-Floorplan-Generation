# Related implementations by the review's first author

These repositories were found through the public GitHub account
[`adeerkhan`](https://github.com/adeerkhan). They are **not** presented as code for
*Generative AI approaches for architectural design automation*, which is a review
article. They are listed because they implement adjacent floorplan, layout
judging, mesh visualization, and point-cloud workflows.

Checked 2026-11-28. Commits below identify the exact snapshots inspected.

## Summary

| Repository | Commit | What the source implements | Check level | Main scrutiny finding |
|---|---|---|---|---|
| [`floorplanner`](https://github.com/adeerkhan/floorplanner) | [`9a65de60a30c1c220abb54f3b3dc37084df86afc`](https://github.com/adeerkhan/floorplanner/tree/9a65de60a30c1c220abb54f3b3dc37084df86afc) | Deterministic parametric solver with six strategies, hard constraints, scoring, annealing, SVG/GeoJSON UI | Source + tests run | Tests pass, but the documented typecheck command fails and the README's auto-circulation claim conflicts with current source |
| [`PlanJev`](https://github.com/adeerkhan/PlanJev) | [`c3910368b4a66da906038efaff3256ac9da4a38c`](https://github.com/adeerkhan/PlanJev/tree/c3910368b4a66da906038efaff3256ac9da4a38c) | FastAPI/LitServe service that scores and validates supplied layout candidates | Source | It is a decision/judging service, not a floorplan generator; the README explicitly says the model cannot emit coordinates |
| [`meshgpt-ui`](https://github.com/adeerkhan/meshgpt-ui) | [`12e7837f67a6d8b1cd9f9c5dba37cb02a805098a`](https://github.com/adeerkhan/meshgpt-ui/tree/12e7837f67a6d8b1cd9f9c5dba37cb02a805098a) | Next.js/Three.js viewer for pre-existing OBJ building meshes | Source | The prompt is not sent to inference; Generate selects random local OBJ files. The checked repo does not contain a MeshGPT inference backend |
| [`scan2bim-web`](https://github.com/adeerkhan/scan2bim-web) | [`e6b85731912f7a77c199869a55770ef1682e0ad9`](https://github.com/adeerkhan/scan2bim-web/tree/e6b85731912f7a77c199869a55770ef1682e0ad9) | Flask/Three.js point-cloud viewer plus an experimental React shell | Source | The primary viewer is functional point-cloud tooling; the IFC and point-cloud React packages are empty placeholders, so scan-to-BIM conversion is not implemented in the checked snapshot |

## `floorplanner`

**Verified behavior**

- `FloorplanSolver` registers `slicing-tree`, `kiwi`, `greedy`, `treemap`,
  `b-star-tree`, and `units-treemap` strategies
  ([`FloorplanSolver.ts:18-30`](https://github.com/adeerkhan/floorplanner/blob/9a65de60a30c1c220abb54f3b3dc37084df86afc/packages/solver/src/solver/FloorplanSolver.ts#L18-L30)).
- The annealing implementation evaluates candidate states, accepts uphill moves
  with a temperature-dependent probability, and tracks mutation statistics
  ([`Annealing.ts:40-79`](https://github.com/adeerkhan/floorplanner/blob/9a65de60a30c1c220abb54f3b3dc37084df86afc/packages/solver/src/optimization/Annealing.ts#L40-L79)).
- Randomized tests assert hard-constraint satisfaction, boundary containment,
  minimum area/dimensions, non-overlap, and required adjacency
  ([`invariants.test.ts:45-85`](https://github.com/adeerkhan/floorplanner/blob/9a65de60a30c1c220abb54f3b3dc37084df86afc/packages/solver/tests/invariants.test.ts#L45-L85)).

**Measured checks**

- `npm ci`: completed; 66 packages installed. npm reported 4 vulnerabilities
  (2 moderate, 2 high) at check time, in `@vitest/mocker`/`vitest`,
  `source-map-js`, and `vite`. These are development/build-tool findings, not
  evidence of a solver-runtime exploit.
- `npm test`: **35 test files passed; 286 tests passed**.
- `npm run typecheck`: **failed with 7 TypeScript errors** in
  `tests/tmp-ext.test.ts` and `tests/units-facade.test.ts`, including missing
  `console` types, a non-existent `ConstraintEvaluation.info` property, invalid
  `RoomKind` strings, and a polygon/segment type mismatch.

**Mismatch**

- The README says the solver auto-adds a Circulation room
  ([`README.md:41-43`](https://github.com/adeerkhan/floorplanner/blob/9a65de60a30c1c220abb54f3b3dc37084df86afc/README.md#L41-L43)).
- The checked source says corridors are user-declared and no circulation room is
  auto-inserted
  ([`SlicingTreeStrategy.ts:121-123`](https://github.com/adeerkhan/floorplanner/blob/9a65de60a30c1c220abb54f3b3dc37084df86afc/packages/solver/src/solver/SlicingTreeStrategy.ts#L121-L123)).

**Interpretation:** the solver core is substantial and its runtime tests pass,
but the repository is not clean under its advertised typecheck gate. The
auto-circulation documentation is stale relative to the checked commit.

## `PlanJev`

**Verified behavior**

- The backend exposes `/api/v1/score`, `/api/v1/validate`, and `/api/v1/decide`
  ([`api/main.py:82-114`](https://github.com/adeerkhan/PlanJev/blob/c3910368b4a66da906038efaff3256ac9da4a38c/backend/api/main.py#L82-L114)).
- Requests supply candidate room placements; responses return scores,
  violations, and ranked candidate IDs
  ([`schemas.py:68-80`](https://github.com/adeerkhan/PlanJev/blob/c3910368b4a66da906038efaff3256ac9da4a38c/backend/engine/schemas.py#L68-L80),
  [`schemas.py:93-111`](https://github.com/adeerkhan/PlanJev/blob/c3910368b4a66da906038efaff3256ac9da4a38c/backend/engine/schemas.py#L93-L111)).
- The model wrapper takes a text state and typed questions and returns scores or
  probabilities
  ([`model_loader.py:91-154`](https://github.com/adeerkhan/PlanJev/blob/c3910368b4a66da906038efaff3256ac9da4a38c/backend/engine/model_loader.py#L91-L154)).

**Boundary:** the README explicitly describes the model as a judge that cannot
emit coordinates and reports weak/partial-state ranking behavior
([`README.md:138-155`](https://github.com/adeerkhan/PlanJev/blob/c3910368b4a66da906038efaff3256ac9da4a38c/backend/README.md#L138-L155)).
No model weights were downloaded and no inference was run in this check.

## `meshgpt-ui`

**Verified behavior**

- The UI stores a prompt and displays a text input
  ([`MeshGPTApp.tsx:26-31`](https://github.com/adeerkhan/meshgpt-ui/blob/12e7837f67a6d8b1cd9f9c5dba37cb02a805098a/components/MeshGPTApp.tsx#L26-L31),
  [`MeshGPTApp.tsx:114-122`](https://github.com/adeerkhan/meshgpt-ui/blob/12e7837f67a6d8b1cd9f9c5dba37cb02a805098a/components/MeshGPTApp.tsx#L114-L122)).
- `handleGenerate()` does not use the prompt. It calls `/api/random-buildings`
  and inserts returned files into four display slots
  ([`MeshGPTApp.tsx:42-63`](https://github.com/adeerkhan/meshgpt-ui/blob/12e7837f67a6d8b1cd9f9c5dba37cb02a805098a/components/MeshGPTApp.tsx#L42-L63)).
- The API randomly samples `.obj` filenames from a sibling `obj_files` directory
  ([`route.ts:19-41`](https://github.com/adeerkhan/meshgpt-ui/blob/12e7837f67a6d8b1cd9f9c5dba37cb02a805098a/app/api/random-buildings/route.ts#L19-L41)).

**Mismatch:** the interface says “Finetuned MeshGPT backend” and “Text Prompt,”
but the checked request path is random-file retrieval, not text-conditioned model
inference. The repository labels itself a private internal demo
([`README.md:52-54`](https://github.com/adeerkhan/meshgpt-ui/blob/12e7837f67a6d8b1cd9f9c5dba37cb02a805098a/README.md#L52-L54)).
Treat it as a visualization shell unless a separate inference service is
provided.

## `scan2bim-web`

**Verified behavior**

- The README identifies the vendored Flask/Three.js point-cloud viewer as the
  primary product and the React monorepo as experimental/deferred
  ([`README.md:1-32`](https://github.com/adeerkhan/scan2bim-web/blob/e6b85731912f7a77c199869a55770ef1682e0ad9/README.md#L1-L32)).
- The architecture note records the pivot to the point-cloud viewer
  ([`architecture.md:194-198`](https://github.com/adeerkhan/scan2bim-web/blob/e6b85731912f7a77c199869a55770ef1682e0ad9/architecture.md#L194-L198)).
- The React IFC and point-cloud packages contain only `export {}` placeholders
  ([`packages/ifc/src/index.ts:1-2`](https://github.com/adeerkhan/scan2bim-web/blob/e6b85731912f7a77c199869a55770ef1682e0ad9/packages/ifc/src/index.ts#L1-L2),
  [`packages/pointcloud/src/index.ts:1-2`](https://github.com/adeerkhan/scan2bim-web/blob/e6b85731912f7a77c199869a55770ef1682e0ad9/packages/pointcloud/src/index.ts#L1-L2)).

**Boundary:** the checked snapshot supports point-cloud viewing and analysis,
not an implemented scan-to-IFC/BIM conversion pipeline. The product name should
not be read as proof that conversion exists.
