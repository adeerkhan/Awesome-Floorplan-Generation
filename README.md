# Awesome Floorplan Generation

A public research index for floorplan generation, reconstruction, and related
2D, 3D, building, and mesh workflows.

The repository is being assembled from primary papers, project pages, and source
repositories. Entries are organized by research problem rather than by model
name so that readers can compare methods across representations and tasks.

## Scope

- 2D raster and vector floorplan generation
- 3D floorplans, houses, buildings, and mesh generation
- Floorplan reconstruction from drawings, images, point clouds, and scans
- Procedural, rule-based, optimization, neural, and LLM-based methods
- Datasets, benchmarks, evaluation methods, and reproducibility notes
- Residential, commercial, and mixed-use applications

## Status

The repository is public and the first research corpus is being assembled. Each
accepted entry must have a primary paper, a checked year and venue, and explicit
paper, project, and code verification. Missing or unavailable links are marked
rather than inferred. Research snapshot: 2026-11-29.

## How to use the index

Start with the taxonomy, then use the paper tables for a specific task. Read the
verification columns before treating an entry as reproducible: a project page or
repository link alone does not establish that code implements the paper.

## Featured paper

[Generative AI approaches for architectural design automation](https://doi.org/10.1016/j.autcon.2025.106506)
— Adeer Khan, Seongju Chang, and Hojong Chang, *Automation in Construction* 180,
106506 (2025). Metadata and references are verified; publisher full text was
blocked in this environment. See [featured surveys](papers/featured-surveys.md).

## Current collections

- [Taxonomy](TAXONOMY.md) — task/representation and method axes
- [Procedural foundations](papers/procedural-foundations.md) — graph, grammar,
  treemap, optimization, and procedural architecture
- [3D generation](papers/3d-generation.md) — floorplan-to-3D, houses, buildings,
  scene graphs, and mesh-native methods
- [Large-scale and commercial](papers/large-scale-commercial.md) — building
  complexes, public buildings, modular high-rise housing, and communities
- [Featured surveys](papers/featured-surveys.md) — review articles and access
  scrutiny, including
  *Generative AI approaches for architectural design automation*
- [Related implementations](papers/related-implementations.md) — pinned
  source-code checks, test results, and paper/code mismatches
- [Evaluation](EVALUATION.md) — metric families and reproducibility requirements
- [Entry schema](ENTRY_SCHEMA.md) — required fields and verification levels
- [Organizational reference](REFERENCE_REPOSITORY.md) — what was adopted from
  `Awesome-3D-Scene-Generation`

Category tables for 2D/vector generation, reconstruction, 3D/mesh generation,
LLM/agent methods, and datasets are in progress.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Corrections should include a primary
source or a source-code locator.

## Research integrity

This index does not scrape Google Scholar. Paper discovery uses arXiv, OpenAlex,
Semantic Scholar, Crossref, and ordinary web search. Search endpoints, retrieval
depth, and blocked access are recorded in the research artifacts.

Research-only collection; it is not an engineering sign-off or a substitute for
review of a design against applicable codes.
