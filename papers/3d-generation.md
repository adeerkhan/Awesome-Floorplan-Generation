# 3D floorplans, houses, buildings, and meshes

This collection separates three output contracts that are often conflated:
**editable architectural geometry**, **renderable neural/scene representations**,
and **object-level scene synthesis**. A paper is floorplan-central only when an
architectural plan or room layout is a principal input or output; adjacent
object-scene and mesh-native work is labeled as such.

Checked 2026-11-28. Repository claims are static source inspections at the listed
commits, not reproductions.

## Output contracts at a glance

| Contract | Representative entries |
|---|---|
| Editable mesh / point cloud | 3D-003, 3D-007, 3D-013, 3D-015, 3D-016, 3D-018 |
| Implicit / neural field | 3D-006, 3D-012 |
| Simulator scene data | 3D-005, 3D-011 |
| Executable procedural code | 3D-014, 3D-017 |
| Object-scene graph / layout | 3D-004, 3D-009, 3D-010 |

| ID | Year | Venue | Method | Input → output | Paper | Project | Repo | Verification / main caveat |
|---|---|---|---|---|---|---|---|---|
| 3D-001 | 1998 | ACM VRST | Semi-automated reconstruction and extrusion | 2D architectural plans → 3D VR building | [DOI](https://doi.org/10.1145/293701.293704) | [CUHK record](https://research.cuhk.edu.hk/en/publications/reconstruction-of-3d-virtual-buildings-from-2d-architectural-floo-2) | not found | Metadata + abstract; full text blocked |
| 3D-002 | 2010 | *ACM TOG* 29(6); also SIGGRAPH Asia | Bayesian program synthesis + stochastic optimization | Requirements → program → floorplans → complete 3D building | [Journal DOI](https://doi.org/10.1145/1882261.1866203) | [Project](https://vladlen.info/publications/computer-generated-residential-building-layouts/) | not found | Paper §§1,6–8 read; no official repo found |
| 3D-003 | 2021 | CVPR | Plan2Scene: vectorization, CAD placement, texture propagation | Floorplan + sparse photos → textured 3D residence | [DOI](https://doi.org/10.1109/CVPR46437.2021.01059) | [Project](https://3dlg-hcvc.github.io/plan2scene) | [3dlg-hcvc/plan2scene](https://github.com/3dlg-hcvc/plan2scene) | README + source @ `9e4294a`; released path depends on prepared annotations/CAD scenes |
| 3D-004 | 2021 | ICCV | Graph-to-3D: GCN + VAE over object graphs | Semantic scene graph → objects + oriented boxes → scene | [DOI](https://doi.org/10.1109/ICCV48922.2021.01604) | [Project](https://he-dhamo.github.io/Graphto3D) | [he-dhamo/graphto3d](https://github.com/he-dhamo/graphto3d) | README + source @ `1db83c7`; object-scene method, not building-shell generation |
| 3D-005 | 2022 | NeurIPS | ProcTHOR: procedural room/layout/environment generation | Room specification + seed → floorplan + AI2-THOR house | [DOI](https://doi.org/10.52202/068431-0433) | [Project](https://procthor.allenai.org/) | [allenai/procTHOR](https://github.com/allenai/procTHOR) | README + source @ `53d5bd4`; strong procedural baseline, no mesh/BIM export claim |
| 3D-006 | 2023 | ICCV | CC3D: layout-conditioned 3D GAN | Semantic layout + noise → implicit 3D scene | [DOI](https://doi.org/10.1109/ICCV51070.2023.00659) | [Project](https://sherwinbahmani.github.io/cc3d) | [sherwinbahmani/cc3d](https://github.com/sherwinbahmani/cc3d) | README + source @ `928376b`; renders neural field, no editable mesh exporter verified |
| 3D-007 | 2023 | ICCV | Text2Room: image/depth/inpainting + mesh fusion | Text or image + camera trajectory → textured room mesh | [DOI](https://doi.org/10.1109/ICCV51070.2023.00727) | [Project](https://lukashoel.github.io/text-to-room) | [lukasHoel/text2room](https://github.com/lukasHoel/text2room) | README + source @ `bcf9027`; no explicit floorplan input |
| 3D-008 | 2024 | ECCV | AnyHome: LLM plan + procedural/retrieval + texture pipeline | Text → house floorplan + structured textured 3D scene | [DOI](https://doi.org/10.1007/978-3-031-72933-1_4) | [Project](https://ivl.cs.brown.edu/research/anyhome) | [FreddieRao/anyhome_github](https://github.com/FreddieRao/anyhome_github) | README + source @ `6bd964b`; partial release, full SDS/texturing pipeline not verified |
| 3D-009 | 2024 | CVPR | DiffuScene: object-attribute diffusion + retrieval | Noise/partial scene/object set → retrieved CAD scene | [DOI](https://doi.org/10.1109/CVPR52733.2024.01938) | [Project](https://tangjiapeng.github.io/projects/DiffuScene/) | [tangjiapeng/DiffuScene](https://github.com/tangjiapeng/DiffuScene) | README + source @ `d78a289`; room mask is optional conditioning, geometry is retrieved |
| 3D-010 | 2024 | ECCV | EchoScene: graph-conditioned layout/shape diffusion | Scene graph → object layout + SDF shapes → scene | [DOI](https://doi.org/10.1007/978-3-031-72664-4_10) | [Project](https://sites.google.com/view/echoscene) | [ymxlzgy/echoscene](https://github.com/ymxlzgy/echoscene) | README + source @ `fdc78e8`; object-scene graph, external texturing |
| 3D-011 | 2024 | CVPR | Holodeck: LLM floorplan + retrieval + solver + procedural assets | Text → floorplan/walls/openings → AI2-THOR/Unity scene | [DOI](https://doi.org/10.1109/CVPR52733.2024.01536) | [Project](https://yueyang1996.github.io/holodeck/) | [allenai/Holodeck](https://github.com/allenai/Holodeck) | README + source @ `362b8ed`; simulator scene output, not watertight mesh/BIM |
| 3D-012 | 2024 | CVPR | CityDreamer: compositional unbounded city generation | Noise/layout mask → city layout + neural fields | [DOI](https://doi.org/10.1109/CVPR52733.2024.00923) | [Project](https://haozhexie.com/project/city-dreamer) | [hzxie/CityDreamer](https://github.com/hzxie/CityDreamer) | README + source @ `b3acc0a`; urban context, not floorplan-to-building |
| 3D-013 | 2024 | CVPR | MeshGPT: mesh vocabulary + autoregressive triangle tokens | Category/partial mesh → compact triangle mesh | [DOI](https://doi.org/10.1109/CVPR52733.2024.01855) | [Project](https://nihalsid.github.io/mesh-gpt) | [audi/MeshGPT](https://github.com/audi/MeshGPT) | README + source @ `d7796dc`; not text-conditioned; non-commercial license |
| 3D-014 | 2024 | ICML | SceneCraft: LLM agent writes Blender Python | Text → scene graph + executable Blender code | [PMLR](https://proceedings.mlr.press/v235/hu24g.html) | [Paper](https://proceedings.mlr.press/v235/hu24g.html) | not found | Paper §§2–3 read; no official repo linked; general object scene |
| 3D-015 | 2024 | *Automation in Construction* 166 | Vitruvio: sketch-conditioned CVA/occupancy network | Perspective sketch → building-mass mesh | [DOI](https://doi.org/10.1016/j.autcon.2024.105498) | [Project](https://cdinstitute.github.io/Vitruvio) | [CDInstitute/Vitruvio](https://github.com/CDInstitute/Vitruvio) | Paper §§3,4,7 + source @ `48043d6`; no interior floorplan; generic generator exports OFF |
| 3D-016 | 2025 | ICCV | HouseCrafter: floorplan-conditioned multi-view RGB-D + TSDF | 2D floorplan → textured 3D house | [DOI](https://doi.org/10.1109/ICCV51701.2025.02641) | [CVF](https://openaccess.thecvf.com/content/ICCV2025/html/Chen_HouseCrafter_Lifting_Floorplans_to_3D_Scenes_with_2D_Diffusion_Models_ICCV_2025_paper.html); [fallback](https://hieu1999210.github.io/housecrafter) | [neu-vi/houseCrafter](https://github.com/neu-vi/houseCrafter) | README + source @ `fda9a0d`; advertised project URL is broken; checkpoints external |
| 3D-017 | 2025 | 3DV | 3D-GPT: multi-agent procedural modeling | Text → procedural calls/code → 3D scene/assets | [DOI](https://doi.org/10.1109/3DV66043.2025.00119) | [Project](https://chuny1.github.io/3DGPT/3dgpt.html) | [Chuny1/3DGPT](https://github.com/Chuny1/3DGPT) | README + source @ `590bf71`; partial release, not floorplan-specific |
| 3D-018 | 2025 | 3DV | Ctrl-Room: text-to-layout + panorama + reconstruction | Text → layout/scene code → panorama → editable room mesh | [DOI](https://doi.org/10.1109/3DV66043.2025.00069) | [Project](https://fangchuan.github.io/ctrl-room.github.io/) | [fangchuan/Ctrl-Room](https://github.com/fangchuan/Ctrl-Room) | README + source @ `60b2b93`; layout is generated, not supplied as an architectural plan; training TODO |

## Code-scrutiny highlights

- **ProcTHOR (`53d5bd4`)** contains actual floorplan-generation source:
  `procthor/generation/floorplan_generation.py:41-129` samples rooms and grows
  rectangles; `generation.py:115-120` derives walls from cell boundaries. This is
  stronger evidence than a README claim, but it remains a static inspection.
- **AnyHome (`6bd964b`)** contains text → GPT bubble graph → HouseGAN++ → OBJ
  floorplan code and a layout module, while its README release checklist marks
  only the floorplan module complete. Treat the repository as partial.
- **MeshGPT (`d7796dc`)** seeds a partial mesh, autoregressively samples triangle
  tokens, decodes vertices/faces, and exports OBJ
  (`inference/infer_meshgpt.py:22-80`). It is mesh-native, not a text/floorplan
  model.
- **HouseCrafter (`fda9a0d`)** has two-stage RGB-D generation and Open3D fusion
  scripts that export PLY. Checkpoints and sample data are external; the
  advertised project URL returned 404.
- **3D-GPT (`590bf71`)** has parser/agent code that fills Infinigen parameter
  dictionaries, but the task-dispatch agent and modified Infinigen release are
  not verified. The README lists them as upcoming.
- **Ctrl-Room (`60b2b93`)** exposes a text-to-layout → panorama → reconstruction
  shell pipeline and documents PLY/OBJ outputs, but training instructions remain
  TODO.
- **Vitruvio (`48043d6`)** exports OFF through a generic occupancy-network
  generator; the inspected repository is not the full paper training/data
  pipeline.
- **CC3D (`928376b`)** and **CityDreamer (`b3acc0a`)** are rendering-oriented
  neural-field pipelines. No editable mesh exporter was verified.

## Source status

All 18 entries have a published journal or proceedings venue. Preprint and
proceedings versions were merged into one study per work; the cited arXiv version
is recorded in the detailed evidence ledger. No retraction or expression-of-concern
notice was identified in the checked metadata on 2026-11-28.

## What this collection does not settle

- A common benchmark for architectural floorplan → editable, textured,
  watertight 3D building.
- Structural, accessibility, environmental, or jurisdictional compliance of
  generated geometry.
- End-to-end multi-story pipelines with openings, stairs, furniture, materials,
  and reliable mesh/BIM export.
- Whether partial repositories can reproduce the paper's metrics.
- A stable output contract across mesh, implicit field, simulator JSON, and
  Blender code.

## Detailed evidence

The full search log, 15-repository code ledger, and source-by-source read depths
are in
[`outputs/.drafts/floorplan-generation-survey-research-3d-generation.md`](../outputs/.drafts/floorplan-generation-survey-research-3d-generation.md).
