# Plan: floorplan-generation-survey

- **Date:** 2026-11-28 to 2026-11-29
- **Method:** Vitruvius software engineering research + scholarly-research
- **Effort:** thorough until evidence saturates; no user turn or token ceiling
- **Jurisdiction/edition:** not applicable to the taxonomy; code-compliance claims
  remain out of scope unless directly sourced

## Research question

Build a public repository that classifies and scrutinizes research on floorplan
generation, reconstruction, 2D/vector representations, 3D houses/buildings/meshes,
and procedural, rule-based, LLM, or neural methods, following the organizational
model of `hzxie/Awesome-3D-Scene-Generation` and including the user's paper.

## Problem anchor

- **Artifacts under study:** `hzxie/Awesome-3D-Scene-Generation` as an
  organizational reference; the user's ScienceDirect paper
  `S0926580525005461`; primary papers and repositories discovered in the run.
- **Local artifact snapshot:** the initial empty workspace, then this repository's
  first commit and final research artifacts.
- **Decisions:**
  - D1: Which taxonomy separates tasks without mixing representations, inputs,
    and outputs?
  - D2: Which primary papers belong in each category?
  - D3: What evidence supports each paper's year, venue, method, and status?
  - D4: Which project and repository links are verified, missing, or mismatched?
  - D5: What does the literature agree on, disagree on, and leave unresolved?
- **Non-goals:** reproducing every method, ranking a universal best model,
  certifying building-code compliance, or claiming exhaustive coverage.

## Direction

- **Question:** Which research families should structure a public floorplan
  generation index, and which papers and implementations can be traced reliably?
- **Claim:** A task-and-representation taxonomy is more useful than a single
  chronological list because floorplan papers differ in input, output, and
  supervision; paper-to-code correspondence must be checked separately.
- **World:** primary scholarly indexes, arXiv, publisher metadata, project pages,
  and public source repositories; no Google Scholar scraping.
- **Moments:** the taxonomy matrix and the paper/code scrutiny tables.
- **Signature:** exact search endpoints plus dated repository commit/release
  checks attached to accepted records.

## Evidence needed

- Reference repository structure and inclusion conventions.
- User paper metadata, abstract or accessible full text, and official links.
- Primary papers for each taxonomy branch.
- Official project pages and code repositories.
- Repository file/source evidence for implementation claims.
- Dataset and benchmark sources where methods depend on them.
- Retraction or expression-of-concern status where checkable.

## Scale decision

Broad, multi-faceted survey: four parallel research lanes, followed by lead-owned
synthesis, independent verification, and goal checking.

## Task ledger

- [x] T0: Inspect workspace; initialize repository; freeze requirements.
- [x] T1: Study reference repository organization and user paper.
- [ ] T2: Research 2D/vector generation, reconstruction, and datasets (2D and reconstruction lanes running).
- [x] T3: Research 3D buildings/houses/meshes and procedural methods.
- [ ] T4: Research LLM/agents, optimization, and cross-cutting evaluation (lane running).
- [ ] T5: Build taxonomy, curated tables, and scrutiny fields in the repository (schema, taxonomy, foundations, 3D, large-scale, surveys, and implementation tables drafted; 2D/reconstruction/LLM/dataset tables pending).
- [ ] T6: Draft literature synthesis and provenance artifacts (synthesis draft started; category merge and provenance pending).
- [ ] T7: Run independent verifier, citation audit, craft pass, and goal check.

## Verification log

- V-001: Reference repository cloned at
  `3fb2f78b7084f8e681407877c729b3af8323d443`; README structure and table
  conventions read directly.
- V-002: User paper DOI, authors, venue, year, and status checked through
  Crossref, OpenAlex, and Semantic Scholar. Full text blocked; method claims
  remain partial.
- V-003: Public repository created and pushed; GitHub API reports visibility
  `PUBLIC` and default branch `main`.
- V-004: Four author repositories cloned and source-inspected. Floorplanner
  tests passed (286/286); typecheck failed with 7 errors. MeshGPT UI prompt and
  scan-to-BIM implementation boundaries were checked against source.
- V-005: Six surveys metadata-checked; SURVEY-004 and SURVEY-005 read at section
  depth; SURVEY-006 read at abstract depth. SURVEY-001/002/003 full text remains
  blocked. Search failures and retries are recorded.
- V-006: Five procedural/optimization foundations metadata-checked. Merrell's
  journal DOI is `10.1145/1882261.1866203`; the proceedings DOI is
  `10.1145/1882262.1866203`, with legacy `10.1145/1866158.1866203` as an alias.
- V-007: 3D lane completed: 18 studies, 15 repositories source-inspected. Output
  contracts and partial releases are recorded in `papers/3d-generation.md`.
- V-008: Large-scale/commercial lane added five studies. MSD's default branch has
  dataset code; model code exists on `unet` and `wip-house-diffusion-msd`
  branches, while the README's `yt` branch pointer is stale. Site2Flat source was
  inspected but lacks data/weights/requirements.
- V-009: Lead spot-checked T3 source anchors for ProcTHOR, Plan2Scene, MeshGPT,
  and HouseCrafter; the cited generation/export paths exist at the recorded
  commits.

## Decision log

- D-001: Use structured scholarly APIs and host web search; do not scrape Google
  Scholar because the scholarly-research method prohibits it and it lacks a
  supported automated route.
- D-002: Treat missing skill-local reference files as a tooling limitation; keep
  the required plan, evidence records, provenance, and independent checks.
- D-003: Separate the user's review paper from related author repositories; no
  repository is labeled as the review's implementation without an explicit
  source connection.
- D-004: Keep the repository as static Markdown. No database, site generator, or
  custom automation is needed for the requested curated index.
- D-005: Record output contracts explicitly. Mesh, implicit field, simulator
  scene, and executable code are not interchangeable forms of “3D generation.”

## Phase-boundary reminder

Update task, verification, and decision logs after Gather, Draft, Verify, and
Review. Write evidence notes after each batch.
