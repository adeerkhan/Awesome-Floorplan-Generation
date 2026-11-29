# Evaluation and reproducibility

Floorplan generation has no single quality score. A visually plausible image
can violate adjacency, contain unreachable rooms, or ignore environmental
performance. Evaluate the output representation and the design task separately.

## Metric families

| Family | What it checks | Common measures | Main caveat |
|---|---|---|---|
| Visual realism | Similarity to real plan images | FID; user rankings | FID can hide low diversity and says nothing about constraints |
| Diversity | Variety under fixed conditions | Precision/Recall for Distributions, intra-FID; task-specific diversity scores | Dataset and conditioning define what counts as different |
| Geometric validity | Boundary adherence, overlap, alignment | Boundary IoU, overlap area, wall alignment | A valid polygon can still be a poor design |
| Topological compatibility | Room/door connectivity against input | Graph edit distance, door-graph errors | Graph correctness does not guarantee circulation quality |
| Architectural quality | Access, privacy, zoning, proportions, space syntax | Accessibility indices, circulation measures, expert/user studies | Metrics encode values and need stated thresholds |
| Environmental performance | Energy, daylight, ventilation, thermal comfort | Simulation outputs and surrogate-model error | Climate, tool, and geometry assumptions limit transfer |
| Reproducibility | Whether the result can be regenerated | Released code/data, pinned environment, seeds, checkpoints | A repository link alone is not evidence |

## Source-grounded guidance

- The *Computer-Aided Layout Generation for Building Design* review separates
  realism, diversity/quality, graph compatibility, and boundary IoU
  ([§3.5](https://arxiv.org/html/2504.09694v1#S3.SS5)). Its discussion reports
  remaining door-placement and wall artifacts even in strong generative samples
  ([§3.6](https://arxiv.org/html/2504.09694v1#S3.SS6)).
- The high-performance floorplan review frames generation, evaluation, and
  optimization as coupled stages, and identifies simulation cost, tool/region
  dependence, and weak qualitative coverage as limitations
  ([article](https://www.nature.com/articles/s44406-025-00002-8)).
- The MSD benchmark uses both MIoU and graph compatibility, but switches from
  graph edit distance to edge-retention compatibility because doors are not
  predicted in its task formulation
  ([§4.1](https://arxiv.org/html/2407.10121v3#S4.SS1)). A metric name alone is
  therefore insufficient; record its exact implementation.
- The spatial-layout review distinguishes data-driven and knowledge-driven
  methods and calls for human-value alignment, explainability, and hybrid
  workflows ([DOI](https://doi.org/10.1080/13467581.2025.2512235), abstract read).

## Minimum record for a benchmark claim

Record the dataset and split, input conditions, output representation, metric
implementation, seed/checkpoint, hardware or runtime budget, and whether the
number was copied from the paper or independently reproduced. If any item is
missing, mark the comparison `partial`.

## Repository scrutiny scale

1. Link resolves.
2. README and paper association checked.
3. Named source files inspected.
4. Setup/tests or inference actually run.

This repository uses the highest level actually completed. For example,
`floorplanner` reached source inspection and test execution; `meshgpt-ui` reached
source inspection and revealed that its prompt is not connected to inference.
See [`papers/related-implementations.md`](papers/related-implementations.md).
