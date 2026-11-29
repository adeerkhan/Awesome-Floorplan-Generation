# Large-scale, commercial, and community floorplans

Most learned floorplan papers use isolated apartments. This collection tracks
work on building complexes, public/commercial buildings, modular high-rise
housing, and residential communities.

| ID | Year | Venue | Method | Input → output | Paper | Project | Repo | Verification / main caveat |
|---|---|---|---|---|---|---|---|---|
| LARGE-001 | 2024 | ECCV 2024 | MSD benchmark + Modified HouseDiffusion and graph-informed U-Net | Structure + zoning graph → complex floorplan image/graph | [arXiv:2407.10121v3](https://arxiv.org/abs/2407.10121v3) | [Kaggle dataset](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings) | [caspervanengelenburg/msd](https://github.com/caspervanengelenburg/msd) | Paper sections read; dataset code @ `a5d069e`; model code on `unet`/`wip-house-diffusion-msd` branches, not main |
| LARGE-002 | 2025 | *Applied Intelligence* 55:400 | Multi-scale edge-aware GNN + P-PLAN | R-PLAN/P-PLAN graphs → public/large-scale layouts | [DOI](https://doi.org/10.1007/s10489-025-06311-w) | [Publisher](https://link.springer.com/article/10.1007/s10489-025-06311-w) | not found | Metadata + abstract; P-PLAN has 4,535 annotated layouts; academic-use access via author |
| LARGE-003 | 2024 | *Automation in Construction* 159:105264 | Graph-constrained GAN | Modular high-rise requirements → floorplans | [DOI](https://doi.org/10.1016/j.autcon.2023.105264) | not found | not found | Metadata; no official repo found |
| LARGE-004 | 2024 | *Automation in Construction* 166:105668 | TranSD-GAN + transfer learning | Site → building/flat layouts | [DOI](https://doi.org/10.1016/j.autcon.2024.105668) | Repo README | [lufengWong/Site2Flat](https://github.com/lufengWong/Site2Flat) | Metadata + source @ `19a479e`; MIT; no data, weights, or requirements file |
| LARGE-005 | 2024 online; 2025 issue | *Knowledge and Information Systems* 67:2453–2480 | Deep reinforcement learning | Community requirements → community layouts | [DOI](https://doi.org/10.1007/s10115-024-02291-4) | not found | not found | Metadata; no official repo found |

## MSD: dataset code is real, model code is pending

The official MSD repository links the ECCV 2024 paper and Kaggle dataset. Its
source implements the data pipeline:

- `graphs.py:19-86` extracts access graphs from room polygons, doors, and entrance
  doors, with passage/door/entrance edge types.
- `plot.py:88-115` renders floorplan graphs with room shapes and connectivity.

The main-branch README lines 54-68 say model code “will be released soon,” so
the main branch is a dataset/curation release. Two development branches do
contain model code:

- [`unet`](https://github.com/caspervanengelenburg/msd/tree/unet) at
  `4b6e372109c0bbad6b971bd7c9e88cb2680a1fb0` includes U-Net/GNN training, SAM
  preprocessing, evaluation, requirements, and an external weights link.
- [`wip-house-diffusion-msd`](https://github.com/caspervanengelenburg/msd/tree/wip-house-diffusion-msd)
  at `e504099c383b601ab028896b64c15ad05d667424` includes preprocessing,
  training, inference, and evaluation for the Modified HouseDiffusion baseline.

The main README points to a `yt` branch for U-Net, but the repository's actual
U-Net branch is `unet`. Code exists, but it is not consolidated on the default
branch and was not executed in this check.

## Site2Flat: source exists, reproduction inputs do not

The official repository links the paper and provides:

- conditioned U-Net/spatial-transformer generator code
  (`b_TranSD_GAN/Model/Model_Unet_all_condition_tran_Dplus.py:115-181`);
- dataset and discriminator-training code
  (`b_TranSD_GAN/pix2pix_SD_building_train_Dplus.py:49-166`);
- a separate transfer-learning path under `c_TransferLearning/`;
- Grasshopper programs that require Rhino8.

No requirements file, trained weights, or training data are present in the checked
snapshot. Code existence is verified; reproduction remains partial.

All five entries have a published venue. No retraction or expression-of-concern
notice was identified in the checked metadata on 2026-11-28/29.

## Coverage gap

OpenAlex broad queries for commercial, large-scale, and community floorplans were
rate-limited during this run, and exact-phrase web searches returned no results.
The table is therefore a bounded collection, not an exhaustive census. No official
repository was found for P-PLAN, the modular high-rise GAN paper, or the community
DRL paper in the checked search boundary.

## Detailed evidence

See
[`outputs/.drafts/floorplan-generation-survey-research-large-scale.md`](../outputs/.drafts/floorplan-generation-survey-research-large-scale.md)
for exact endpoints, failures, and code anchors.
