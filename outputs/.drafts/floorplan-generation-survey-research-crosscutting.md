# Cross-cutting discovery and search record

Date: 2026-11-28. Scope: recent arXiv work, review articles, and search-quality
checks. This is a curated search, not a systematic review.

## Named questions

- Q0: Which recent arXiv works add tasks or representations missing from the
  older floorplan canon?
- Q1: Which review articles can support the literature synthesis?
- Q2: How precise are broad `floorplan generation` and `floor plan
  reconstruction` index queries?

## Search log

| ID | Index and exact endpoint | Result | Status |
|---|---|---|---|
| S1 | `https://api.openalex.org/works?filter=title_and_abstract.search:floorplan%20generation,publication_year:2019-2026&per-page=50&sort=cited_by_count:desc&select=id,display_name,publication_year,publication_date,cited_by_count,doi,open_access,best_oa_location,authorships,primary_location` | 206 matching records; first 50 screened | complete for first page; broad-query precision poor |
| S2 | `https://api.openalex.org/works?filter=title_and_abstract.search:floor%20plan%20reconstruction,publication_year:2019-2026&per-page=30&sort=cited_by_count:desc&select=id,display_name,publication_year,publication_date,cited_by_count,doi,open_access,best_oa_location,authorships,primary_location` | 870 matching records; first 30 screened | complete for first page; many medical false positives |
| S3 | `https://api.semanticscholar.org/graph/v1/paper/search?query=floorplan%20generation&limit=20&fields=title,year,abstract,externalIds,openAccessPdf,citationCount,venue,authors` | HTTP 429 | partial; keyless shared-pool rate limit |
| S4 | Same endpoint as S3, one retry | 20 records returned | recovered; query precision still poor |
| S5 | `https://export.arxiv.org/api/query?search_query=all:%22floorplan%20generation%22&start=0&max_results=50&sortBy=submittedDate&sortOrder=descending` | 22 records, all returned | complete for exact phrase |
| S6 | `https://api.crossref.org/works?query.bibliographic=S0926580525005461&rows=5&select=DOI,title,issued,container-title,author,URL` | 0 records | definitive zero for PII query; title query later resolved the paper |
| S7 | `https://api.openalex.org/works?search=S0926580525005461&per-page=5&select=id,display_name,publication_year,publication_date,cited_by_count,doi,open_access,best_oa_location,authorships` | 0 records | definitive zero for PII query |
| S8 | `https://api.crossref.org/works?query.title=Generative%20AI%20approaches%20for%20architectural%20design%20automation&rows=5&select=DOI,title,issued,container-title,author,URL,type` | Correct DOI as first result | resolved user paper |

## Screening observations

- S1 included chip-floorplanning and VLSI papers because `floorplan` is not
  architecture-specific. These were rejected.
- S2 included rectal, pelvic-floor, orbital, and other medical reconstruction
  papers. These were rejected.
- S4 reported a corpus-sized `total` inconsistent with the narrow intent; only
  individual relevant records were used, not the total as a coverage count.
- S5 was the most precise recent-work query because the exact phrase and arXiv
  corpus acted as filters. Two records were excluded from the core set: an
  analog-IC floorplanning paper and a LiDAR castle dataset paper. The remaining
  20 are candidates, not yet all fully verified; the point-cloud simplification
  paper is retained as a reconstruction candidate.

## Recent arXiv candidates from S5

| arXiv version | Title | Candidate task | Read depth |
|---|---|---|---|
| 2610.21366v1 | RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design | Renovation + furniture layout; LLM/RL pipeline | abstract |
| 2606.21159v1 | DPLAN: Minimal Connectivity to Floorplan Generation | Graph/rule-based constrained generation | abstract |
| 2606.06390v1 | HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes | LLM floorplan + 3D furnished scenes | abstract |
| 2604.04859v1 | Unified Vector Floorplan Generation via Markup Representation | Vector generation; structured grammar + transformer | abstract |
| 2602.22507v4 | Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement | Evaluation + post-training | abstract |
| 2602.07100v1 | TLC-Plan: A Two-Level Codebook Based Network for End-to-End Vector Floorplan Generation | Hierarchical vector generation | abstract |
| 2602.01949v1 | Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity | Raster generation + diversity evaluation | abstract |
| 2506.21562v2 | FloorPlan-DeepSeek (FPDS): A multimodal approach to floorplan generation using vector-based next room prediction | Autoregressive vector generation | abstract |
| 2506.08363v2 | FloorplanMAE: A self-supervised framework for complete floorplan generation from partial inputs | Partial-plan completion | abstract |
| 2501.11097v1 | Unit Region Encoding: A Unified and Compact Geometry-aware Representation for Floorplan Applications | Shared representation | abstract |
| 2411.12279v4 | HouseTune: Two-Stage Floorplan Generation with LLM Assistance | LLM + diffusion | abstract |
| 2408.06814v2 | Structure-preserving Planar Simplification for Indoor Environments | Point-cloud reconstruction/simplification | abstract |
| 2407.15723v1 | DStruct2Design: Data and Benchmarks for Data Structure Driven Generative Floor Plan Design | Constraint benchmark + LLM baseline | abstract |
| 2305.15420v1 | A Hybrid Semantic-Geometric Approach for Clutter-Resistant Floorplan Generation from Building Point Clouds | Scan-to-plan | abstract |
| 2211.13287v1 | HouseDiffusion: Vector Floorplan Generation via a Diffusion Model with Discrete and Continuous Denoising | Vector diffusion | abstract |
| 2207.13268v1 | End-to-end Graph-constrained Vectorized Floorplan Generation with Panoptic Refinement | Graph-to-vector | abstract |
| 2204.12338v1 | Generating Topological Structure of Floorplans from Room Attributes | Topology prediction + generation | abstract |
| 2103.02574v1 | House-GAN++: Generative Adversarial Layout Refinement Networks | Graph/raster generation + refinement | abstract |
| 2004.13204v1 | Graph2Plan: Learning Floorplan Generation from Layout Graphs | Graph/boundary-to-floorplan | abstract |
| 2003.07356v1 | Scan2Plan: Efficient Floorplan Generation from 3D Scans of Indoor Scenes | Scan-to-plan | abstract |

The arXiv API returned 22 entries; this table lists the 20 non-excluded entries.
The excluded Royal Reveals record remains an adjacent dataset lead rather than a
core generation method.

## Review candidates

| DOI | Title | Note |
|---|---|---|
| 10.1016/j.autcon.2022.104385 | Automated floorplan generation in architectural design: A review of methods and applications | Broad methods/applications review |
| 10.1007/s42979-024-02907-0 | From Algorithms to Architecture: Computational Methods for House Floorplan Generation | Procedural vs deep generative methods |
| 10.26599/cvm.2025.9450484 | Computer-Aided Layout Generation for Building Design: A Review | Recent review candidate |
| 10.1038/s44406-025-00002-8 | A review of artificial intelligence methodologies in computational automated generation of high performance floorplans | Performance-driven focus |
| 10.1016/j.autcon.2025.106506 | Generative AI approaches for architectural design automation | User paper; see `papers/featured-surveys.md` |

## Reconstruction candidates from S2

- 10.1109/CVPR46437.2021.01644 — Residential floor plan recognition and
  reconstruction.
- 10.1109/CVPR52729.2023.00088 — Connecting the Dots: Floorplan Reconstruction
  Using Two-Level Queries.
- 10.1016/j.isprsjprs.2021.02.012 — Floorplan generation from 3D point clouds:
  A space partitioning approach.
- 10.1016/j.jobe.2024.109238 — Floor plan reconstruction from indoor 3D point
  clouds using iterative RANSAC line segmentation.
- 10.1016/j.autcon.2022.104422 — BIM generation from 3D point clouds by combining
  3D deep learning and improved morphological approach.
- 10.1016/j.aei.2024.102643 — Automated data-driven method for creating digital
  building models from dense point clouds and images.
- 10.1016/j.jobe.2022.105486 — Rapid generation of editable engineering drawings
  from 3D point cloud reconstruction for large-scale buildings.
- 10.23919/MVA57639.2023.10215746 — Automatic Reconstruction of Semantic 3D
  Models from 2D Floor Plans.

## Negative coverage and limits

- No Google Scholar scraping was performed.
- OpenAlex broad-query totals are not treated as architecture-paper counts.
- No claim of exhaustive 2019-2026 coverage is made; only the stated first pages
  and exact arXiv phrase were screened.
- Project and repository checks for these candidates remain with the four
  category research lanes and the lead's merge step.
