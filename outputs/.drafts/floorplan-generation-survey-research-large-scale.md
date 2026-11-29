# Large-scale, commercial, and community floorplans

Date: 2026-11-28/29. Question: which works move beyond single-apartment floorplans
to building complexes, public/commercial buildings, modular high-rise housing,
or residential communities?

## Search log

| ID | Endpoint / action | Result | Status |
|---|---|---|---|
| L1 | `https://api.openalex.org/works?filter=title_and_abstract.search:commercial%20floorplan%20generation,publication_year:2018-2026&per-page=20&sort=cited_by_count:desc&select=id,display_name,publication_year,publication_date,cited_by_count,doi,open_access,best_oa_location,authorships,primary_location` | HTTP 429 | partial |
| L2 | `https://api.openalex.org/works?filter=title_and_abstract.search:large-scale%20floorplan%20generation,publication_year:2018-2026&per-page=20&sort=cited_by_count:desc&select=id,display_name,publication_year,publication_date,cited_by_count,doi,open_access,best_oa_location,authorships,primary_location` | HTTP 429 | partial |
| L3 | `https://api.openalex.org/works?filter=title_and_abstract.search:residential%20community%20layout%20generation,publication_year:2018-2026&per-page=20&sort=cited_by_count:desc&select=id,display_name,publication_year,publication_date,cited_by_count,doi,open_access,best_oa_location,authorships,primary_location` | HTTP 429 | partial |
| L4 | Host web searches for exact phrases | No results | complete zero-result searches for those phrases |
| L5 | `https://api.crossref.org/works/10.1007/s10489-025-06311-w` | Metadata; publisher abstract read | complete |
| L6 | `https://api.crossref.org/works/10.1016/j.autcon.2023.105264` | First 429; retry succeeded | recovered |
| L7 | `https://api.crossref.org/works/10.1016/j.autcon.2024.105668` | Metadata | complete |
| L8 | `https://api.crossref.org/works/10.1007/s10115-024-02291-4` | Metadata | complete |
| L9 | `https://export.arxiv.org/api/query?search_query=ti:%22MSD%20A%20Benchmark%20Dataset%20for%20Floor%20Plan%20Generation%20of%20Building%20Complexes%22&start=0&max_results=5` | One exact record: arXiv:2407.10121v3 | complete |
| L10 | `https://arxiv.org/html/2407.10121v3` | Full HTML sections 1–6 read | section |
| L11 | GitHub search `MSD floorplan`, `P-PLAN layout generation`, `Site2Flat`, modular high-rise, community layout | Site2Flat found; no official P-PLAN/modular/community repo found | bounded negative coverage |
| L12 | `https://github.com/caspervanengelenburg/msd` at `a5d069ee589a7de69464de0ab71a5deaeb84f917` | Official dataset/curation repo; model code marked unreleased | repo |
| L13 | `https://github.com/lufengWong/Site2Flat` at `19a479e2779857682fd6c9d6227551431452c0c8` | Official paper repo; model/training/GH source inspected | repo |

## Evidence table

| ID | Year | Venue | Method | Input → output | Paper | Project | Repo | Verification / caveat |
|---|---|---|---|---|---|---|---|---|
| LARGE-001 | 2024 | ECCV 2024 | MSD benchmark + Modified HouseDiffusion and graph-informed U-Net baselines | Structure + zoning graph → floorplan image/graph for building complexes | [arXiv:2407.10121v3](https://arxiv.org/abs/2407.10121v3) | [Kaggle dataset](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings) | [caspervanengelenburg/msd](https://github.com/caspervanengelenburg/msd) | Paper sections read; dataset code @ `a5d069e`; model code on `unet` and `wip-house-diffusion-msd` branches |
| LARGE-002 | 2025 | *Applied Intelligence* 55:400 | Multi-scale edge-aware GNN + P-PLAN dataset | R-PLAN/P-PLAN graphs → large-scale/public-building layouts | [DOI](https://doi.org/10.1007/s10489-025-06311-w) | Publisher page | not found | Metadata + abstract; P-PLAN has 4,535 annotated layouts; data available from corresponding author for academic use because some are commercial facilities |
| LARGE-003 | 2024 | *Automation in Construction* 159:105264 | Graph-constrained GAN for modular high-rise residential design | Modular high-rise requirements → floorplans | [DOI](https://doi.org/10.1016/j.autcon.2023.105264) | not found | not found | Metadata; no official repo found |
| LARGE-004 | 2024 | *Automation in Construction* 166:105668 | TranSD-GAN + stacking transfer learning | Site → building/flat layouts | [DOI](https://doi.org/10.1016/j.autcon.2024.105668) | Repo README | [lufengWong/Site2Flat](https://github.com/lufengWong/Site2Flat) | Metadata + source @ `19a479e`; MIT; data/checkpoints/requirements not provided |
| LARGE-005 | 2024 online; 2025 issue | *Knowledge and Information Systems* 67:2453–2480 | Deep reinforcement learning for community layout | Community layout requirements → architectural community layouts | [DOI](https://doi.org/10.1007/s10115-024-02291-4) | not found | not found | Metadata; no official repo found |

## Code scrutiny

### MSD official repository

- README identifies the ECCV 2024 paper and Kaggle dataset.
- `graphs.py:19-86` implements access-graph extraction from room polygons, doors,
  and entrance doors, including passage/door/entrance edge types.
- `plot.py:88-115` renders floorplan graphs with room shapes and connectivity.
- Main-branch README lines 54-68 say model code “will be released soon”; the
  U-Net and Modified HouseDiffusion folders are unchecked TODOs. Do not report
  the main branch as a full benchmark implementation.
- `git ls-remote` found `unet` at `4b6e3721…` and
  `wip-house-diffusion-msd` at `e504099c…`. The U-Net branch contains training,
  SAM preprocessing, evaluation, requirements, and weights links. The
  HouseDiffusion branch contains preprocessing, training, inference, and
  evaluation. The README's `yt` branch name does not exist; the actual U-Net
  branch is `unet`.

### Site2Flat official repository

- README links the exact paper and says neural-network and Grasshopper programs
  are provided.
- `b_TranSD_GAN/Model/Model_Unet_all_condition_tran_Dplus.py:115-181` defines the
  conditioned U-Net generator and spatial transformer path.
- `b_TranSD_GAN/pix2pix_SD_building_train_Dplus.py:49-113` defines the image/label
  dataset and loader; lines 116-166 implement discriminator training.
- `c_TransferLearning/` contains a separate transfer-learning training path.
- `d_GH_generate_BIM/Attention_Rhino8_Need.md` says the Grasshopper programs need
  Rhino8.
- No requirements file, weights, or training data are present in the checked
  repository; reproduction is therefore `partial`.

## Negative coverage

- OpenAlex broad queries were rate-limited and are recorded as partial, not as
  zero-result searches.
- Exact-phrase host searches returned no results; this is negative coverage for
  those phrases only.
- No official repository was found for P-PLAN, modular high-rise GAN, or community
  DRL in the checked GitHub searches.
- No claim of exhaustive commercial-building coverage is made.
