# Floorplan generation research: taxonomy, evidence, and code scrutiny

## Executive summary

Use a two-axis index: classify each work by **task/output representation** and,
separately, by **method family**, then record paper, project, and code verification
at different levels. The strongest direct evidence supports the representation
split and the need for multi-metric evaluation: the 2025 *Computer-Aided Layout
Generation for Building Design* review distinguishes raster/vector generation
and realism, diversity, graph compatibility, and boundary IoU in its §§3.3.1,
3.5, and 6.1. The answer would change if a shared benchmark or a populated
cross-method reproducibility corpus were found; neither was found in this run,
and the user's review paper remains full-text blocked.

## Lead exhibit: the two-axis taxonomy

| Task / output | Procedural | Neural 2D/vector | Neural 3D / mesh | LLM / agent |
|---|---|---|---|---|
| Raster floorplan | Rules, subdivision, optimization | CNN/GAN/VAE/diffusion | — | Text-to-layout prompts |
| Vector / graph floorplan | Graph constraints, shape grammars | GNN, autoregressive, graph diffusion | — | Program synthesis, constraint repair |
| Reconstruction / vectorization | RANSAC, line/plane fitting | Segmentation, transformers, implicit room models | Scan-to-BIM, point-cloud reconstruction | Vision-language extraction |
| 3D layout / building | Massing, extrusion, assembly | Layout transformers, scene graphs | Mesh transformers, neural fields, splatting | Code-as-scene, tool-using agents |
| Editing / completion | Local rules, re-solve | Masked models, refinement | Mesh editing, scene editing | Instruction-driven editing |
| Performance optimization | Evolutionary, constraint, multi-objective | Surrogate-guided generation | 3D performance coupling | LLM-proposed objectives and workflows |

**F-001 — The index must separate representation from method.**
- **Type:** external + product decision.
- **Evidence:** SURVEY-004 §3.3.1 separates rasterized and vectorized
  representations; §6.1 describes a shift toward vectorized layouts and
  Transformers. Read depth: section.
- **Status:** verified for the representation distinction; the combined
  taxonomy is a product decision.
- **Changes:** product-decision — adopt the two-axis taxonomy in `TAXONOMY.md`.
- **Landing site:** `TAXONOMY.md` and the category tables.

**F-002 — Verification level is part of the entry, not a footnote.**
- **Type:** repo + product decision.
- **Evidence:** source inspection of `floorplanner`, `PlanJev`, `meshgpt-ui`,
  and `scan2bim-web` shows that repository names and UI claims can exceed the
  checked implementation. `meshgpt-ui` accepts a prompt but calls a random-file
  endpoint; `scan2bim-web` has empty IFC packages; `floorplanner` passes tests
  but fails its advertised typecheck. Read depth: source.
- **Status:** verified at the pinned commits listed in
  `papers/related-implementations.md`.
- **Changes:** change — require metadata, project, and code statuses plus a
  commit/release for every code claim.
- **Landing site:** `ENTRY_SCHEMA.md` and all paper tables.

## Findings by research question

### 1. Generation is moving from raster outputs toward editable vector structures

**F-003 — Vector/graph generation is a distinct research line, not a rendering
detail.**
- **Type:** external.
- **Evidence:** SURVEY-004 §3.3.1 explains that vectorized methods encode room
  coordinates directly and can integrate constraints more naturally; §3.6
  compares raster GAN and vectorized approaches. Read depth: section.
- **Status:** verified for the review's reported comparison; no benchmark was
  independently re-run.
- **Changes:** background — organize 2D generation into raster and vector/graph
  subfamilies.
- **Landing site:** `papers/2d-generation.md`.

### 2. Evaluation is fragmented across incompatible goals

**F-004 — No single metric establishes floorplan quality.**
- **Type:** external.
- **Evidence:** SURVEY-004 §3.5 defines realism, diversity/quality, graph
  compatibility, and boundary IoU separately. SURVEY-005 “Limitations of
  AFG-EEO” identifies neglected qualitative/user-experience factors and
  tool/region dependence. Read depth: section.
- **Status:** verified.
- **Changes:** measure — require metric family, dataset/split, conditioning,
  and reproduction status with every benchmark claim.
- **Landing site:** `EVALUATION.md`.

### 3. Performance-driven generation is promising but narrow

**F-005 — Energy/performance coupling is not yet a general solution for complex
building typologies.**
- **Type:** external.
- **Evidence:** SURVEY-005 “Limitations of AFG-EEO” says the methodology is
  primarily applied to small residential/single-story projects and that
  mixed-use, school, and hospital applications remain under-investigated; its
  “Future research” calls for early sustainability constraints, surrogate
  modeling, interoperability, and architect involvement. Read depth: section.
- **Status:** verified as the review's assessment, not an independent census.
- **Changes:** background — keep performance-driven generation as a separate
  application track.
- **Landing site:** `papers/procedural-llm.md` and `EVALUATION.md`.

### 4. LLMs expand control but do not remove geometric refinement

**F-006 — LLM-generated layouts remain preliminary outputs that need geometric
or constraint-based refinement.**
- **Type:** external.
- **Evidence:** SURVEY-004 §6.2 says LLM outputs should be considered preliminary
  and notes that generated layouts are generally limited to regular shapes such
  as bounding boxes, unlike complex polygonal or non-Manhattan plans. Read
  depth: section.
- **Status:** verified as the review's assessment.
- **Changes:** background — distinguish language/program agents from methods
  that actually guarantee geometric feasibility.
- **Landing site:** `papers/procedural-llm.md`.

### 5. Reconstruction is a separate evidence problem

**F-007 — Reconstruction entries must state both the observed input and the
editable output.**
- **Type:** external + product decision.
- **Evidence:** the review literature distinguishes floorplan generation from
  scene synthesis and other layout formats (SURVEY-004 §1); the reconstruction
  search returned image-, scan-, and point-cloud-to-plan/BIM work with different
  outputs. Read depth: section + metadata.
- **Status:** verified for the need to distinguish tasks; individual
  reconstruction papers remain at their recorded depths.
- **Changes:** product-decision — give reconstruction its own top-level family.
- **Landing site:** `papers/reconstruction.md`.

### 6. “3D generation” is not one output contract

**F-008 — Editable mesh, implicit field, simulator scene, and executable code
must be separate output tags.**
- **Type:** external + product decision.
- **Evidence:** the 3D lane's source checks show CC3D rendering a neural field,
  Holodeck producing AI2-THOR scene data, MeshGPT exporting OBJ, and SceneCraft
  producing Blender Python. Read depth: paper sections + repository source.
- **Status:** verified at the pinned commits in `papers/3d-generation.md`.
- **Changes:** product-decision — require an explicit output-contract field.
- **Landing site:** `papers/3d-generation.md` and `ENTRY_SCHEMA.md`.

**F-009 — A repository link does not establish a full paper reproduction.**
- **Type:** repo.
- **Evidence:** AnyHome and 3D-GPT are partial releases; HouseCrafter requires
  external checkpoints and has a broken advertised project URL; MSD's model code
  is on development branches rather than its default branch. Read depth:
  repository README + source/branch inspection.
- **Status:** verified.
- **Changes:** measure — record release scope and missing assets for every code
  link.
- **Landing site:** `papers/3d-generation.md`, `papers/large-scale-commercial.md`,
  and `EVALUATION.md`.

## Consensus

At least two independent reviews support each statement below.

1. **Representation matters.** SURVEY-004 §§3.3.1 and 6.1 and SURVEY-006's
   abstract both distinguish method families from the way spatial layouts are
   represented and combined. Condition: this is a taxonomy insight, not a claim
   that one representation wins every task.
2. **Constraints and user input are central.** SURVEY-004 §§1 and 6.2 and
   SURVEY-005's discussion treat user requirements, architect involvement, and
   feedback as part of the design problem rather than post-processing.
3. **Generalization and evaluation remain open.** SURVEY-004 §6.2 identifies
   single-dataset training as a shared limitation; SURVEY-005 identifies
   tool/region dependence and weak qualitative coverage. Condition: the reviews
   assess different subfields, so the agreement is at the problem level.
4. **Hybrid workflows are more credible than a single universal model.**
   SURVEY-006's abstract calls for combining data-driven and knowledge-driven
   approaches; SURVEY-005 calls for coupling generation, simulation, and
   optimization with architect feedback.
5. **Intermediate structure is a recurring control mechanism in 3D.** Plan2Scene,
   CC3D, and HouseCrafter condition on architectural layout; Graph-to-3D,
   DiffuScene, and EchoScene condition on object graphs; AnyHome and Holodeck use
   LLM-produced plans or graphs before 3D assembly. Condition: object-scene
   methods are adjacent, not proof of architectural-shell generation.
6. **Code availability is weaker than paper availability.** The 3D lane found 15
   official repositories for 18 studies, but partial releases and external
   assets prevent a full-reproduction claim. MSD likewise has dataset code on
   its default branch and model code on development branches.

## Disagreements

| Question | Evidence side A | Evidence side B | What would resolve it |
|---|---|---|---|
| Raster vs vector | SURVEY-004 §3.6 reports stronger diversity/compatibility for vectorized methods in its comparison | Raster pipelines remain common and can be refined into vectors; the review also reports artifacts in strong vector samples | A shared benchmark with identical inputs, splits, constraints, and compute budgets |
| LLM-first vs geometry-first | SURVEY-004 §6.2 sees promise in multi-modal/LLM assistance | The same section says LLM outputs are preliminary and geometrically limited | Direct comparison on non-Manhattan plans, hard constraints, and repair rate |
| Early performance vs later simulation | SURVEY-005 advocates moving sustainability earlier | It also documents simulation cost and tool dependence | Matched case studies reporting accuracy, runtime, and design quality |

No positions are averaged into a false middle.

## Trajectories

1. **Rules and optimization → learned priors.** Mitchell et al. (1976) and Stiny
   (1980) established graph/grammar foundations; Marson and Musse (2010) applied
   squarified treemaps; Schwarz and Müller (2015) expanded procedural architecture
   with CGA++. Graph and learning methods later priors over those structures
   (SURVEY-002 reference table; SURVEY-004 §§3.2–3.3).
2. **Raster → vector/graph.** The 2025 review describes a shift toward
   vectorized representations and Transformers (SURVEY-004 §6.1), following
   raster CNN/GAN pipelines.
3. **Generation → constrained control.** Boundary, bubble-diagram, partial-layout,
   and text conditioning broaden the input interface (SURVEY-004 §§3.3.2, 6.2).
4. **2D → 3D/mesh and scene assembly.** Building-level layout, scene synthesis,
   and mesh generation extend the same spatial constraints into 3D outputs
   (SURVEY-004 §§4–5; category papers pending final merge).
5. **Performance as post-check → coupled objective.** SURVEY-005 frames a move
   from separate generation/evaluation stages toward integrated AFG-EEO, while
   documenting the cost and scope limits.
6. **Procedural building layout → plan-conditioned neural 3D.** So et al. (1998)
   and Merrell et al. (2010) instantiate structure from plans; Plan2Scene (2021),
   CC3D (2023), and HouseCrafter (2025) move toward learned texture, implicit
   fields, and multi-view RGB-D fusion.
7. **Scene graphs → object layout/shape diffusion.** Graph-to-3D (2021),
   DiffuScene (2024), and EchoScene (2024) shift control from retrieval toward
   diffusion over object layouts and shapes.
8. **Single-apartment benchmarks → complex-building datasets.** MSD (2024) and
   P-PLAN (2025) expose the gap between isolated dwellings and multi-apartment or
   public/commercial layouts.

## What the literature does not settle

- A universal metric or threshold for architectural quality.
- Cross-dataset and cross-typology generalization, especially for commercial,
  mixed-use, multi-unit, and non-Manhattan plans.
- Whether LLM agents can guarantee hard geometric constraints without a
  separate solver or repair stage.
- Standardized scan-to-BIM evaluation across sensors, clutter, and building
  types.
- Reproducibility: official code, checkpoints, datasets, and environment pins
  are uneven across the corpus.
- A common floorplan-to-editable-3D benchmark across mesh, implicit-field,
  simulator, and code outputs.
- Jurisdiction-specific code compliance; this run does not certify it.

## Source status

- **Published journal articles:** SURVEY-001 through SURVEY-006; all six were
  reported `is_retracted: false` by OpenAlex on 2026-11-28. No expression-of-concern
  notice was identified in the checked metadata.
- **Published proceedings/journal papers:** the 18 studies in the 3D lane and the
  five large-scale studies. Where an arXiv version exists, it is merged with the
  published record and the read version is noted.
- **Preprints:** recent arXiv candidates remain `preprint` until a venue is
  verified; the final category tables must preserve that distinction.
- **Repositories:** source-checked at pinned commits; a repository is not a
  publication and does not inherit the paper's status.
- **Blocked full texts:** SURVEY-001, SURVEY-002, SURVEY-003, and So et al. (1998)
  remain `blocked` for section-level claims.

## What we did not find

- No Google Scholar scraping was performed; structured indexes and host web
  search were used instead.
- No populated resource at the checked commit of the survey-linked
  `awesome-building-layout-generation` repository.
- No paper-specific repository for SURVEY-001 in the checked publisher metadata
  or author publication list.
- No full text for SURVEY-001, SURVEY-002, or SURVEY-003 in this environment.
- No single benchmark that jointly scores realism, diversity, constraints,
  architectural quality, environmental performance, and reproducibility.

## Impact vs. evidence

| Recommendation | Evidence | Cost of being wrong | Owner / condition |
|---|---|---|---|
| Keep two-axis taxonomy | Direct section reads in SURVEY-004; abstract in SURVEY-006 | Some papers need multiple tags; maintainers must deduplicate | Repository maintainer; revisit if users cannot find a paper by task |
| Require code verification level | Pinned source checks in `related-implementations.md` | Fewer entries may qualify as source-checked | Contributors; promote a level only after the matching check |
| Report metric families, not one score | SURVEY-004 §3.5; SURVEY-005 limitations | Tables become wider and manual review takes longer | Contributors; required for every benchmark claim |
| Keep performance track separate | SURVEY-005 limitations/future research | May understate cross-over methods | Maintainer; merge only if a method couples geometry and performance directly |
| Require output-contract tags | 3D lane source checks: CC3D, Holodeck, MeshGPT, SceneCraft | More manual tagging; some papers span contracts | Contributors; required for every 3D entry |

## Search coverage

This is a curated review, not a systematic review. Exact endpoints, counts,
failures, and screening decisions are recorded in
`outputs/.drafts/floorplan-generation-survey-research-crosscutting.md`,
`outputs/.drafts/floorplan-generation-survey-research-surveys.md`,
`outputs/.drafts/floorplan-generation-survey-research-foundations.md`,
`outputs/.drafts/floorplan-generation-survey-research-3d-generation.md`, and
`outputs/.drafts/floorplan-generation-survey-research-large-scale.md`.

Current bounded counts: 6 survey articles, 5 procedural foundations, 18 unique
3D studies with 15 repository source checks, 5 large-scale/commercial studies,
and 22 exact-phrase arXiv records screened into 20 candidates. The 2D,
reconstruction, and LLM/evaluation lane counts will be merged before final
delivery. Counts describe this run; they are not a claim of exhaustive coverage.

## Handback

`engineering-research` must decide the final inclusion boundary, resolve duplicate
preprint/journal records, and set the maintenance cadence. Product policy,
licensing, and jurisdiction-specific compliance remain user decisions.

## Sources

1. Liu et al., *Computer-Aided Layout Generation for Building Design: A Review*,
   <https://arxiv.org/html/2504.09694v1>.
2. Meselhy and Almalkawi, *A review of artificial intelligence methodologies in
   computational automated generation of high performance floorplans*,
   <https://www.nature.com/articles/s44406-025-00002-8>.
3. Yan, Wu, and Zhang, *Generative design for architectural spatial layouts: a
   review of technical approaches*, <https://doi.org/10.1080/13467581.2025.2512235>.
4. Weber, Mueller, and Reinhart, *Automated floorplan generation in architectural
   design: A review of methods and applications*,
   <https://doi.org/10.1016/j.autcon.2022.104385>.
5. Yenew and Assefa, *From Algorithms to Architecture: Computational Methods for
   House Floorplan Generation*, <https://doi.org/10.1007/s42979-024-02907-0>.
6. Khan, Chang, and Chang, *Generative AI approaches for architectural design
   automation*, <https://doi.org/10.1016/j.autcon.2025.106506>.
7. Source-inspected author repositories:
   <https://github.com/adeerkhan/floorplanner>,
   <https://github.com/adeerkhan/PlanJev>,
   <https://github.com/adeerkhan/meshgpt-ui>,
   <https://github.com/adeerkhan/scan2bim-web>.
8. 3D evidence ledger:
   `outputs/.drafts/floorplan-generation-survey-research-3d-generation.md`.
9. MSD benchmark and official repository:
   <https://arxiv.org/abs/2407.10121v3>,
   <https://github.com/caspervanengelenburg/msd>.
10. P-PLAN and Site2Flat:
    <https://doi.org/10.1007/s10489-025-06311-w>,
    <https://doi.org/10.1016/j.autcon.2024.105668>,
    <https://github.com/lufengWong/Site2Flat>.
11. Procedural foundations:
    <https://doi.org/10.1068/b030037>,
    <https://doi.org/10.1068/b070343>,
    <https://doi.org/10.1145/1882261.1866203>,
    <https://doi.org/10.1155/2010/624817>,
    <https://doi.org/10.1145/2766956>.
