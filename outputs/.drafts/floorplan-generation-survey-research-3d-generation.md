# T3 research evidence: 3D floorplan, house, building, and mesh generation

- **Retrieval date:** 2026-11-28
- **Question:** Which primary works generate 3D floorplans, houses, buildings, or meshes from plans, graphs, sketches, or text?
- **Scope:** Procedural and neural methods; floorplan-to-3D; scene-graph-to-3D; text/sketch-to-room/building/mesh; mesh-native generation where explicitly requested. This is a literature review, not a codebase audit or engineering sign-off.
- **Decisions informed:** (1) taxonomy of inputs and outputs, (2) which works are genuinely floorplan-central, (3) reproducibility/code availability, and (4) gaps for a follow-on survey.
- **Non-goals:** ranking model quality, selecting an implementation, checking building-code compliance, or reproducing paper metrics.
- **Effort:** thorough, bounded by the requested 12–18 primary sources. Eighteen unique studies are included.

## Coverage summary

- **18 unique primary studies** after deduplication.
- **15 official repositories** shallow-cloned with `git clone --depth 1 --single-branch` under `/tmp/opencode/t3-*`; README and implementation source were statically inspected. No repository was executed, no checkpoints or datasets were downloaded, and no paper metric was reproduced.
- **No official repository found/linked** for So et al. (1998), Merrell et al. (2010), or SceneCraft (2024). AnyHome and 3D-GPT have official repositories but explicitly partial releases.
- Metadata was checked through **OpenAlex, Crossref, and arXiv**. Semantic Scholar was attempted but returned HTTP 429 on every keyless request. No Google Scholar page was scraped.
- All included works have a published venue. Preprint and proceedings versions were merged into one study per work.

### Question tags used in the evidence table

- **Q1 — direct floorplan/layout-to-3D:** architectural plan or semantic floorplan is a principal conditioning input.
- **Q2 — graph-to-3D:** semantic scene graph or object-attribute set is the principal control representation.
- **Q3 — text/sketch-to-3D:** natural language or a sketch is the principal input.
- **Q4 — procedural building/house generation:** rules, stochastic optimization, or sampled specifications generate layouts and 3D environments.
- **Q5 — mesh-native generation:** the model directly emits mesh geometry/tokens; included because MeshGPT was explicitly requested.

## Evidence table

| ID | Question / relation | Year | Venue / status | Method | Input → output | Paper | Project | Repo | Code-check status | Depth | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| E01 | Q1 / supports | 1998 | ACM VRST 1998 / published | Semi-automated architectural-drawing reconstruction; extrusion and modeling of building complexes. | 2D architectural floor plans → semi-automated 3D VR building model; a PDF search snippet indicates manual object placement. | [DOI 10.1145/293701.293704](https://doi.org/10.1145/293701.293704) | [CUHK record](https://research.cuhk.edu.hk/en/publications/reconstruction-of-3d-virtual-buildings-from-2d-architectural-floo-2) | None found | No official repo found; implementation unverified. | Abstract + snippet + metadata; full text blocked | ACM page/PDF returned 403. Manual-object-placement detail is snippet-level, not full-text verified. Historical floorplan-to-model precursor, not a learned generator. |
| E02 | Q4 / supports; Q1 / contextual | 2010 | ACM TOG 29(6), also SIGGRAPH Asia 2010 / published | Bayesian network samples an architectural program from high-level requirements; stochastic optimization produces multi-story floorplans; style templates generate 3D structure. | Bedroom/bath/area requirements → room/adjacency program → floorplans → complete 3D building with interior and decorative style. | [DOI 10.1145/1882261.1866203](https://doi.org/10.1145/1882261.1866203) | [Author PDF](https://paulmerrell.org/floorplan-final.pdf); [author publications](http://vladlen.info/publications/) | None found | No official repo found; paper-only implementation claims. | PDF sections 1, 6–8; metadata | Author PDF hashed `61c8ad7a…f3eb2`, 11 pages. Furniture was manually placed in shown examples; no code-compliance or site optimization. |
| E03 | Q1 / supports | 2021 | CVPR 2021 / published | Floorplan vectorization and 3D lifting, CAD/object placement, photo-conditioned texture synthesis, GNN texture propagation. | Floorplan image + sparse unaligned photos → textured 3D residence mesh/scene. | [DOI](https://doi.org/10.1109/CVPR46437.2021.01059); [arXiv:2106.05375v1](https://arxiv.org/abs/2106.05375v1) | [Project](https://3dlg-hcvc.github.io/plan2scene) | [3dlg-hcvc/plan2scene](https://github.com/3dlg-hcvc/plan2scene) | README + source inspected @ `9e4294a`; static only. | Abstract + §§3,5; code source | Released pipeline emphasizes texture generation/propagation and consumes R2V annotations or pre-populated CAD scenes; not a one-click raw-image-to-house system. |
| E04 | Q2 / supports | 2021 | ICCV 2021 / published | GCN + variational autoencoder over object/edge categories, shapes, boxes, and scene layout; supports graph edits. | Semantic scene graph → object shapes + oriented 3D boxes → complete 3D scene; graph manipulation supported. | [DOI](https://doi.org/10.1109/ICCV48922.2021.01604); [arXiv:2108.08841v1](https://arxiv.org/abs/2108.08841v1) | [Project](https://he-dhamo.github.io/Graphto3D) | [he-dhamo/graphto3d](https://github.com/he-dhamo/graphto3d) | README + source inspected @ `1db83c7`; static only. | Abstract + method/results; code source | Object-level scene synthesis, not architectural shell or floorplan generation. README documents dataset patches and old PyTorch/Open3D dependencies. |
| E05 | Q4 / supports | 2022 | NeurIPS 2022 / published | Procedural multi-stage sampling: room spec → boundary cutting/recursive layout → connectivity → walls/doors → assets/materials/lighting. | Sampled room specification and seed → diverse interactive house floorplan and AI2-THOR 3D environment. | [DOI](https://doi.org/10.52202/068431-0433); [arXiv:2206.06994v1](https://arxiv.org/abs/2206.06994v1) | [Project](https://procthor.allenai.org) | [allenai/procTHOR](https://github.com/allenai/procTHOR) | README + source inspected @ `53d5bd4`; static only. | §3 and appendix TOC; code source | Strong floorplan/procedural baseline; no text-to-plan input and no mesh/BIM export claim. |
| E06 | Q1 / supports | 2023 | ICCV 2023 / published | Conditional StyleGAN-like 3D GAN; 2D semantic layout → 2D feature field → extruded 3D feature volume → density/RGB neural field. | 2D semantic floorplan/layout + noise → compositional 3D scene representation and novel-view renderings. | [DOI](https://doi.org/10.1109/ICCV51070.2023.00659); [arXiv:2303.12074v2](https://arxiv.org/abs/2303.12074v2) | [Project](https://sherwinbahmani.github.io/cc3d) | [sherwinbahmani/cc3d](https://github.com/sherwinbahmani/cc3d) | README + source inspected @ `928376b`; static only. | Abstract + §3; code source | Floorplan-central, but output is an implicit neural field; inspected generation script renders images/video rather than exporting an editable mesh. EG3D-derived license. |
| E07 | Q3 / supports | 2023 | ICCV 2023 / published | Pre-trained 2D text-to-image + monocular depth + text-conditioned inpainting; iterative viewpoint selection, alignment, and mesh fusion. | Text prompt, or start image + camera trajectories → room-scale textured 3D mesh. | [DOI](https://doi.org/10.1109/ICCV51070.2023.00727); [arXiv:2303.11989v2](https://arxiv.org/abs/2303.11989v2) | [Project](https://lukashoel.github.io/text-to-room) | [lukasHoel/text2room](https://github.com/lukasHoel/text2room) | README + source inspected @ `bcf9027`; static only. | Abstract + method pipeline; code source | Room geometry emerges from image/depth fusion; no explicit floorplan input or semantic room graph. Outputs PLY meshes and NeRF transforms. |
| E08 | Q3 / supports | 2024 | ECCV 2024 / published | LLM prompts produce amodal structured representations; floorplan/room/object geometry, SDS placement refinement, egocentric texture inpainting. | Free-form text → house floorplan + structured room/object geometry → textured house-scale 3D scene. | [DOI](https://doi.org/10.1007/978-3-031-72933-1_4); [arXiv:2312.06644v3](https://arxiv.org/abs/2312.06644v3) | [Brown IVL](https://ivl.cs.brown.edu/research/anyhome) | [FreddieRao/anyhome_github](https://github.com/FreddieRao/anyhome_github) | README + source inspected @ `6bd964b`; partial release. | Abstract + method/conclusion; code source | README marks only floorplan generation complete; layout code exists, but SDS, trajectory, texture, and editability modules are unchecked. Do not treat repo as full paper reproduction. |
| E09 | Q2 / supports | 2024 | CVPR 2024 / published | Denoising diffusion over unordered object attributes; optional room-mask/text/partial-scene conditioning; shape-feature retrieval. | Noise, partial scene, object set, or partial text configuration; optional room mask → class/location/size/angle/shape features → retrieved CAD objects in a 3D room. | [DOI](https://doi.org/10.1109/CVPR52733.2024.01938); [arXiv:2303.14207v2](https://arxiv.org/abs/2303.14207v2) | [Project](https://tangjiapeng.github.io/projects/DiffuScene) | [tangjiapeng/DiffuScene](https://github.com/tangjiapeng/DiffuScene) | README + source inspected @ `d78a289`; static only. | Abstract + §3; code source | Room mask is a conditioning option, not an architectural plan generator. Text model expects short partial-scene descriptions; final geometry is retrieved, not generated mesh-by-mesh. |
| E10 | Q2 / supports | 2024 | ECCV 2024 / published | Dual-branch diffusion for layout and shape; per-node denoising with graph-convolution information echo; editable scene graphs. | Scene graph → object bounding-box layout + shape codes/SDFs → 3D scene; graph edits supported. | [DOI](https://doi.org/10.1007/978-3-031-72664-4_10); [arXiv:2405.00915v2](https://arxiv.org/abs/2405.00915v2) | [Project](https://sites.google.com/view/echoscene) | [ymxlzgy/echoscene](https://github.com/ymxlzgy/echoscene) | README + source inspected @ `fdc78e8`; static only. | Abstract + §§4,6; code source | Object-scene graph method; no architectural floorplan/shell generation. Texturing is external (paper points to SceneTex). |
| E11 | Q3 + Q4 / supports | 2024 | CVPR 2024 / published | GPT-4 generates room polygons/floorplan and object constraints; CLIP/SentenceTransformer retrieval from Objaverse; DFS/MILP layout solving; procedural walls/doors/windows. | Text prompt → floorplan, walls, openings, materials, and retrieved objects → interactive AI2-THOR/Unity scene. | [DOI](https://doi.org/10.1109/CVPR52733.2024.01536); [arXiv:2312.09067v2](https://arxiv.org/abs/2312.09067v2) | [Project](https://yueyang1996.github.io/holodeck) | [allenai/Holodeck](https://github.com/allenai/Holodeck) | README + source inspected @ `362b8ed`; static only. | Abstract + method; code source | Floorplan is central and text-controllable, but output is simulator scene JSON/Unity environment, not a watertight mesh or BIM. README now pins GPT-4o and external AI2-THOR assets. |
| E12 | Q4 / contextual | 2024 | CVPR 2024 / published | Compositional city generation: unbounded layout VQ-VAE/sampler plus separate background and building-instance neural fields. | Training imagery/OSM priors; inference noise or layout mask → unbounded city layout volume + building/background neural fields → rendered 3D city. | [DOI](https://doi.org/10.1109/CVPR52733.2024.00923); [arXiv:2309.00610v3](https://arxiv.org/abs/2309.00610v3) | [Project](https://haozhexie.com/project/city-dreamer) | [hzxie/CityDreamer](https://github.com/hzxie/CityDreamer) | README + source inspected @ `b3acc0a`; static only. | Abstract + §3.1; code source | Relevant to building generation but not floorplan-to-building. Inspected inference loads three models and renders video; no editable mesh export verified. NTU S-Lab license. |
| E13 | Q5 / supports | 2024 | CVPR 2024 / published | Graph-convolution mesh vocabulary + vector quantization; decoder-only transformer autoregressively emits triangle-token sequences. | Category/unconditional sampling or partial mesh → compact triangle mesh; demonstrated on chairs/tables and scene assets. | [DOI](https://doi.org/10.1109/CVPR52733.2024.01855); [arXiv:2311.15475v1](https://arxiv.org/abs/2311.15475v1) | [Project](https://nihalsid.github.io/mesh-gpt) | [audi/MeshGPT](https://github.com/audi/MeshGPT) | README + source inspected @ `d7796dc`; static only. | Abstract + §§3,5; code source | Despite the name, not a text/floorplan model. Inspected inference seeds a partial mesh and uses category-guided filtering. Non-commercial Audi license. |
| E14 | Q3 / supports | 2024 | ICML 2024, PMLR 235 / published | GPT-4V agent builds a scene-graph blueprint, retrieves assets, writes Blender Python, renders, critiques, and learns a reusable function library. | Text description → scene graph + Blender-executable Python → rendered multi-object 3D scene. | [PMLR](https://proceedings.mlr.press/v235/hu24g.html); [arXiv:2403.01248v1](https://arxiv.org/abs/2403.01248v1) | [PMLR paper page](https://proceedings.mlr.press/v235/hu24g.html) | None linked | No official repo found/linked; implementation unverified. | Abstract + §§2,3; metadata | General object-scene agent, not floorplan-specific. Crossref does not resolve the ACM-style `10.5555/...` identifier; PMLR is the authoritative venue record. |
| E15 | Q3 / supports | 2024 | Automation in Construction 166 / published | Conditional VAE/Occupancy Network adapted to building masses; sketch and orientation conditioning; marching-cubes/NDC-style mesh extraction. | Single perspective sketch (+ learned orientation context) → watertight 3D building-mass mesh. | [DOI](https://doi.org/10.1016/j.autcon.2024.105498); [arXiv:2210.13634v2](https://arxiv.org/abs/2210.13634v2) | [Project](https://cdinstitute.github.io/Vitruvio) | [CDInstitute/Vitruvio](https://github.com/CDInstitute/Vitruvio) | README + source inspected @ `48043d6`; static only. | §§3,4,7; code source | Building mass only, no interior floorplan. Training sketches are synthetic; paper notes limited design metrics and weak BIM interoperability. Inspected generic generator exports OFF, while paper describes USD output. |
| E16 | Q1 / supports | 2025 | ICCV 2025 / published | Floorplan-conditioned 2D diffusion generates consistent multi-view RGB-D; TSDF fusion reconstructs the house. | 2D floorplan layout → autoregressive multi-view RGB-D → fused textured 3D house mesh/point cloud. | [DOI](https://doi.org/10.1109/ICCV51701.2025.02641); [arXiv:2406.20077v2](https://arxiv.org/abs/2406.20077v2) | [CVF paper](https://openaccess.thecvf.com/content/ICCV2025/html/Chen_HouseCrafter_Lifting_Floorplans_to_3D_Scenes_with_2D_Diffusion_Models_ICCV_2025_paper.html); [author fallback](https://hieu1999210.github.io/housecrafter) | [neu-vi/houseCrafter](https://github.com/neu-vi/houseCrafter) | README + source inspected @ `fda9a0d`; static only. | Abstract + §3.1; code source | Repo advertises `neu-vi.github.io/houseCrafter`, which returned 404 on three case/slash variants; CVF and author pages work. Checkpoints/data are external and were not downloaded. |
| E17 | Q3 / supports | 2025 | 3DV 2025 / published | Training-free multi-agent LLM pipeline: task dispatch, conceptualization, modeling; procedural function parameters/Python for 3D tools. | Text instruction → enriched scene description + procedural calls/code → 3D scene/assets. | [DOI](https://doi.org/10.1109/3DV66043.2025.00119); [arXiv:2310.12945v2](https://arxiv.org/abs/2310.12945v2) | [Project](https://chuny1.github.io/3DGPT/3dgpt.html) | [Chuny1/3DGPT](https://github.com/Chuny1/3DGPT) | README + source inspected @ `590bf71`; partial release. | Abstract + method/limitations; code source | Released repo contains two agent files and Infinigen parameter inference; README lists modified Infinigen and parser changes as upcoming. Not floorplan-specific. |
| E18 | Q3 + Q1 / supports | 2025 | 3DV 2025 / published | Text-conditioned scene-code diffusion generates 3D layout; ControlNet generates layout-aligned panorama; panoramic NeRF/TSDF yields textured room mesh; mask-guided editing. | Text prompt → 3D object layout/scene code → semantic/RGB panorama → editable textured room mesh. | [DOI](https://doi.org/10.1109/3DV66043.2025.00069); [arXiv:2310.03602v5](https://arxiv.org/abs/2310.03602v5) | [Project](https://fangchuan.github.io/ctrl-room.github.io) | [fangchuan/Ctrl-Room](https://github.com/fangchuan/Ctrl-Room) | README + source inspected @ `60b2b93`; static only. | Abstract + §§3,11; code source | Layout is generated, not supplied as an architectural floorplan. Repo releases inference code/models/dataset but still lists training instructions as TODO. |

## Code-check ledger

All commits below are the exact `HEAD` of shallow clones on 2026-11-28. “Verified” means the cited source lines were read, not that the system was run.

| ID | Commit | README and source inspected | Implementation evidence verified at source | Limits / paper–code caveats |
|---|---|---|---|---|
| E03 | `9e4294a99c758c0902607f95b58c24b9f53a169f` | `README.md:13,59–89`; `code/scripts/plan2scene/texture_prop/gnn_texture_prop.py:15–34,77–100` | README states floorplan + photos → textured mesh; source loads house crops/embeddings and invokes `propagate_textures`. | Inspected source covers texture propagation; earlier lifting/vectorization stages rely on documented data formats and external tools. |
| E04 | `1db83c79036e9baab8a35a238c22f3222c8e43b7` | `README.md:3–8,47–75`; `scripts/evaluate_vaegan.py:11–18,31–41,62–107` | Imports scene-graph VAE/AtlasNet, loads 3RScan graphs, exposes manipulation and 3D export flags. | No architectural floorplan generator; old dependency stack and README data patches affect reproduction. |
| E05 | `53d5bd4c8c96a699e6a615dc390abb670cc9d353` | `README.md:9–22`; `procthor/generation/floorplan_generation.py:41–129`; `procthor/generation/generation.py:115–120` | Samples rooms by area ratio, seeds grid cells, grows rectangles, and derives walls from floorplan cell boundaries. | Static reading only; no claim about runtime performance or all validation rules. |
| E06 | `928376b398eea892fb878e0615ab15e0aad5a9d7` | `README.md:8,24–53`; `generate.py:95–133`; `training/generator.py:36–37,151–180`; `generate.sh:16–27` | Layout labels/noise feed the generator; generation script renders trajectories/video. | No explicit mesh exporter verified; output is a renderable neural field. |
| E07 | `bcf902736deca41d7f27aeee23484aa69d22d8f2` | `README.md:2–6,52–69`; `generate_scene.py:12–54` | Loads text/start image, iterates trajectories, completes mesh, saves PLY and Poisson variants. | Heavy external model/checkpoint requirements; not executed. |
| E08 | `6bd964b9e3ec0e96d2e3f41482098bffb537357c` | `README.md:2–4,31–37`; `main.py:1–14`; `floorplan/floorplan_generator.py:23–41,63–120`; `layout/layout_generator.py:35–86` | Text → GPT bubble graph → HouseGANPP floorplan → OBJ; layout module turns GPT furniture graph/rules into placements. | README release checklist conflicts with apparent layout code: only floorplan module is checked; full SDS/texturing pipeline not verified. |
| E09 | `d78a2890c6b806b61279463b1dbe7701f286a024` | `README.md:5–14,38–55`; `scene_synthesis/networks/diffusion_scene_layout_ddpm.py:22–69,73–80,147–164`; `run/generate_text.sh:14–15` | Source supports room-mask or text conditioning and diffuses class/translation/size/angle/shape features; text script saves retrieved-object meshes. | Geometry retrieval depends on 3D-FUTURE; room mask is optional conditioning, not plan synthesis. |
| E10 | `fdc78e87fa88be6de744674c28fa86d1edd78f66` | `README.md:16,55–83`; `model/SGDiff.py:19–26,87–119`; `model/EchoScene.py:44–107` | Separate EchoScene/EchoLayout classes; graph encoder plus shape and layout diffusion branches; sampling with graph changes/additions. | Texturing is external; no architectural shell generation. |
| E11 | `362b8ed948b867b69a72f1f9491f4caa88419bfc` | `README.md:11,40–68`; `ai2holodeck/generation/holodeck.py:101–123`; `ai2holodeck/generation/rooms.py:23–59,85–146` | Instantiates LLM floor generator and asset/object generators; prompts for raw floorplan, parses polygons, checks validity. | Output is AI2-THOR scene data; external assets and Unity required for viewing. |
| E12 | `b3acc0a5cf568906a5b0c84a5f2ca629024719c6` | `README.md:18–25,41–52,84–100`; `scripts/inference.py:62–92,107–146` | Loads VQ-VAE, layout sampler, background generator, and building-instance generator; samples/decodes layout codes. | Rendering-oriented; no mesh/BIM exporter verified. |
| E13 | `d7796dce0b5d39ac3d9d02484f331504a11b8701` | `README.md:8–17,50–70`; `inference/infer_meshgpt.py:22–80` | Builds transformer/sequencer, seeds partial mesh, samples top-p/beam sequences, decodes vertices/faces, exports OBJ. | Not text-conditioned; classifier-guided filtering and external MeshLab processing are part of inspected inference. |
| E15 | `48043d659857ae95c4d116de5ad4ad68662cd9bb` | `README.md:9,27–38`; `generate.py:39–58,144–159` | Generic Occupancy-Network dataset/model/generator path calls `generate_mesh` and exports OFF. | Paper describes USD and orientation-aware building training; inspected file is a generic generator, not the full training/data pipeline. |
| E16 | `fda9a0dccd6bf3826a4bdedbc0c7bc8a4cfde11e` | `README.md:17–23,87–100`; `generate.sh:1–2`; `rgbd_merging.sh:1–3`; `src/generate_scene.py:50–64`; `recon_utils/fuse_gen_data.py:146–169` | Two-stage scripts generate RGB-D then fuse frames with Open3D and export PLY. | Checkpoints/sample data external; advertised project page is broken. |
| E17 | `590bf71bde9b854582d60913e054cda4d6cb38c2` | `README.md:15–36,40–75`; `LLM/parser.py:79–101,103–146`; `LLM/agents/` | Parser alternates conceptualization/modeling calls and fills Infinigen parameter dictionaries. | Only two agent files are present; task-dispatch agent and modified Infinigen release are not verified. |
| E18 | `60b2b935fb879236792d241a9b21238ccd66fac1` | `README.md:21,86–113`; `scripts/run_text2bedroom_pipeline.sh:8–36` | Shell pipeline runs text-to-layout sampling, panorama sampling, then panorama reconstruction; README lists PLY/OBJ outputs. | Training instructions remain TODO; no training run or reconstruction quality check performed. |

No source inspection was possible for E01, E02, or E14 because no official repository was found/linked. For E02, paper implementation claims are supported only by the paper text.

## Search log

### Scholarly API requests

Read depth for OpenAlex/Crossref records was **metadata**. arXiv API responses supplied **metadata + abstract/version history**. Full-text or method-section reads are identified per source in the evidence table.

#### OpenAlex — 25 requests

Common discovery fields were `id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count`.

1. **200, 5 records:** https://api.openalex.org/works?search=Computer-Generated%20Residential%20Building%20Layouts&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
2. **200, 5 records:** https://api.openalex.org/works?search=AnyHome%20Open-Vocabulary%20Generation%20of%20Structured%20and%20Textured%203D%20Houses&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
3. **200, 5 records:** https://api.openalex.org/works?search=3D-GPT%20Procedural%203D%20Modeling%20with%20Large%20Language%20Models&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
4. **429:** https://api.openalex.org/works?search=SceneCraft%20An%20LLM%20Agent%20for%20Synthesizing%203D%20Scenes%20as%20Blender%20Code&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
5. **200, 5 records:** https://api.openalex.org/works?search=MeshGPT%20Creating%20Mesh%20Models%20with%20Large%20Language%20Models&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
6. **200, 5 records:** https://api.openalex.org/works?search=Graph-to-3D%20End-to-End%20Generation%20and%20Manipulation%20of%203D%20Scenes%20using%20Semantic%20Graphs&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
7. **200, 5 records:** https://api.openalex.org/works?search=Plan2Scene%20Converting%20Floorplans%20to%203D%20Scenes&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
8. **200, 5 records:** https://api.openalex.org/works?search=Ctrl-Room%20Controllable%20Text-to-3D%20Room%20Meshes%20Generation%20with%20Layout%20Constraints&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
9. **429:** https://api.openalex.org/works?search=Text2Room%20Extensible%20Text-to-3D%20Room%20Generation%20Using%20a%202D%20Drawing%20Plan&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
10. **200, 5 records:** https://api.openalex.org/works?search=DiffuScene%20Denoising%20Diffusion%20Models%20for%20Generative%20Indoor%20Scene%20Synthesis&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
11. **200, 5 records:** https://api.openalex.org/works?search=LayoutGPT%20Compositional%20Visual%20Planning%20and%20Generation%20with%20Large%20Language%20Models&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
12. **200, count 254, top 8 screened:** https://api.openalex.org/works?search=SceneCraft%20LLM%20Agent%20Synthesizing%203D%20Scenes%20Blender%20Code&per-page=8&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
13. **200, count 3, top 8 screened:** https://api.openalex.org/works?search=Text2Room%20Extensible%20Text-to-3D%20Room%20Generation%202D%20Drawing%20Plan&per-page=8&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
14. **200, count 575, top 8 screened:** https://api.openalex.org/works?search=Holodeck%20Language%20Guided%20Generation%203D%20Embodied%20AI%20Environments&per-page=8&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
15. **200, count 66, top 8 screened:** https://api.openalex.org/works?search=CC3D%20Layout-Conditioned%20Generation%20of%20Compositional%203D%20Scenes&per-page=8&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
16. **200, count 76, top 8 screened:** https://api.openalex.org/works?search=EchoScene%20Indoor%20Scene%20Generation%20Information%20Echo%20Scene%20Graph%20Diffusion&per-page=8&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
17. **200, count 105, top 8 screened:** https://api.openalex.org/works?search=CityDreamer%20Compositional%20Generative%20Model%20Unbounded%203D%20Cities&per-page=8&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
18. **200, count 516, top 8 screened:** https://api.openalex.org/works?search=ProcTHOR%20Large-Scale%20Embodied%20AI%20Open-World%20Dataset&per-page=8&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
19. **200, count 202, top 8 screened:** https://api.openalex.org/works?search=Sketch%20to%203D%20floorplan%20mesh%20generation&per-page=8&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
20. **200, count 23284, top 8 screened:** https://api.openalex.org/works?search=floor%20plan%20to%203D%20mesh%20generation&per-page=8&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
21. **200, count 12839, top 8 screened:** https://api.openalex.org/works?search=sketch%20based%203D%20building%20generation%20floor%20plan&per-page=8&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
22. **429:** https://api.openalex.org/works?filter=title.search:Text2Room&per-page=10&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
23. **429:** https://api.openalex.org/works?filter=title.search:HouseCrafter&per-page=10&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
24. **429, retry:** https://api.openalex.org/works?filter=title.search:Text2Room&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count
25. **429, retry:** https://api.openalex.org/works?filter=title.search:HouseCrafter&per-page=5&select=id,doi,title,publication_year,publication_date,primary_location,open_access,authorships,cited_by_count

OpenAlex supplied the initial discovery metadata for most works and the HouseCrafter preprint record. Text2Room and final HouseCrafter venue metadata were resolved through Crossref, arXiv, and CVF after OpenAlex rate-limiting.

#### Semantic Scholar — 5 requests, all HTTP 429

Fields: `title,year,abstract,externalIds,openAccessPdf,citationCount,venue,authors`.

1. https://api.semanticscholar.org/graph/v1/paper/search?query=Computer-Generated%20Residential%20Building%20Layouts&limit=5&fields=title,year,abstract,externalIds,openAccessPdf,citationCount,venue,authors
2. https://api.semanticscholar.org/graph/v1/paper/search?query=Plan2Scene%3A%20Converting%20Floorplans%20to%203D%20Scenes&limit=5&fields=title,year,abstract,externalIds,openAccessPdf,citationCount,venue,authors
3. https://api.semanticscholar.org/graph/v1/paper/search?query=SceneCraft%3A%20An%20LLM%20Agent%20for%20Synthesizing%203D%20Scene%20as%20Blender%20Code&limit=5&fields=title,year,abstract,externalIds,openAccessPdf,citationCount,venue,authors
4. https://api.semanticscholar.org/graph/v1/paper/search?query=Text2Room%3A%20Extensible%20Text-to-3D%20Room%20Generation%20Using%20a%202D%20Drawing%20Plan&limit=5&fields=title,year,abstract,externalIds,openAccessPdf,citationCount,venue,authors
5. **Second attempt for Plan2Scene, also 429:** https://api.semanticscholar.org/graph/v1/paper/search?query=Plan2Scene&limit=1&fields=title,year,abstract,externalIds,openAccessPdf,citationCount,venue,authors

Per the keyless rate-limit policy, searching stopped after the second 429 and metadata verification continued with OpenAlex/Crossref/arXiv.

#### arXiv — 1 batched metadata request

**200, 16 entries/version records:** https://export.arxiv.org/api/query?id_list=2106.05375,2108.08841,2303.12074,2312.06644,2303.14207,2405.00915,2312.09067,2206.06994,2309.00610,2310.12945,2310.03602,2311.15475,2210.13634,2406.20077,2403.01248,2303.11989&max_results=16

Versions actually cited: `2106.05375v1`, `2108.08841v1`, `2303.12074v2`, `2312.06644v3`, `2303.14207v2`, `2405.00915v2`, `2312.09067v2`, `2206.06994v1`, `2309.00610v3`, `2310.12945v2`, `2310.03602v5`, `2311.15475v1`, `2210.13634v2`, `2406.20077v2`, `2403.01248v1`, `2303.11989v2`.

#### Crossref — 25 attempts across 21 unique endpoints

User-Agent: `Awesome-Floorplan-Generation-research/1.0 (metadata verification; no contact supplied)`. No `mailto` address was supplied, so the polite pool was not requested.

- **200:** https://api.crossref.org/works/10.1145%2F1882261.1866203
- **200:** https://api.crossref.org/works/10.1145%2F1866158.1866203
- **200:** https://api.crossref.org/works/10.1145%2F293701.293704
- **200:** https://api.crossref.org/works/10.1109%2FCVPR46437.2021.01059
- **200:** https://api.crossref.org/works/10.1109%2FICCV48922.2021.01604
- **200:** https://api.crossref.org/works/10.1109%2FICCV51070.2023.00659
- **200:** https://api.crossref.org/works/10.1007%2F978-3-031-72933-1_4
- **First attempt empty/non-JSON; retry 200:** https://api.crossref.org/works/10.1109%2FCVPR52733.2024.01938
- **200:** https://api.crossref.org/works/10.1007%2F978-3-031-72664-4_10
- **200:** https://api.crossref.org/works/10.1109%2FCVPR52733.2024.01536
- **200:** https://api.crossref.org/works/10.52202%2F068431-0433
- **200:** https://api.crossref.org/works/10.1109%2FCVPR52733.2024.00923
- **200:** https://api.crossref.org/works/10.1109%2F3DV66043.2025.00119
- **First attempt 429; retry 200:** https://api.crossref.org/works/10.1109%2F3DV66043.2025.00069
- **200:** https://api.crossref.org/works/10.1109%2FCVPR52733.2024.01855
- **First attempt 429; retry 200:** https://api.crossref.org/works/10.1016%2Fj.autcon.2024.105498
- **200, 3 candidates:** https://api.crossref.org/works?query.bibliographic=HouseCrafter%20Lifting%20Floorplans%20to%203D%20Scenes%20with%202D%20Diffusion%20Models&rows=3&select=DOI,title,author,issued,container-title,type,page,publisher
- **200, 3 candidates:** https://api.crossref.org/works?query.bibliographic=Text2Room%20Extracting%20Textured%203D%20Meshes%20from%202D%20Text-to-Image%20Models&rows=3&select=DOI,title,author,issued,container-title,type,page,publisher
- **200:** https://api.crossref.org/works/10.1109%2Ficcv51701.2025.02641
- **200:** https://api.crossref.org/works/10.1109%2Ficcv51070.2023.00727
- **404, ACM-style identifier not registered:** https://api.crossref.org/works/10.5555%2F3692070.3692846

Crossref and CVF sometimes report different page ranges for the same CVPR/ICCV paper (for example Plan2Scene, Graph-to-3D, CC3D, Holodeck, Text2Room). Year, title, authors, and venue agree; page ranges were not used as load-bearing evidence.

### Host web and project/code log

Twenty-one host web searches were used for project/code discovery and non-indexed links. No Google Scholar query or scrape was used. Representative exact queries:

- `Plan2Scene Converting Floorplans to 3D Scenes official project code GitHub`
- `AnyHome Open-Vocabulary Generation Structured Textured 3D Homes official project GitHub`
- `3D-GPT Procedural 3D Modeling Large Language Models official project GitHub`
- `SceneCraft LLM Agent Synthesizing 3D Scene Blender Code official project GitHub`
- `MeshGPT Generating Triangle Meshes Decoder-Only Transformers official project GitHub`
- `Text2Room Extensible Text-to-3D Room Generation official project GitHub`
- `Computer-Generated Residential Building Layouts official code project Paul Merrell Schkufza Koltun`
- `Graph-to-3D End-to-End Generation Manipulation 3D Scenes Using Scene Graphs official code project`
- `HouseCrafter Lifting Floorplans to 3D Scenes 2D Diffusion official project code`
- `Ctrl-Room Controllable Text-to-3D Room Meshes official project GitHub`
- `DiffuScene Denoising Diffusion Models Generative Indoor Scene Synthesis official code project`
- `CC3D Layout-Conditioned Generation Compositional 3D Scenes official code project`
- `EchoScene Indoor Scene Generation Information Echo Scene Graph Diffusion official code project`
- `Vitruvio Conditional variational autoencoder building meshes single perspective sketches official project code`
- `Reconstruction of 3D virtual buildings from 2D architectural floor plans So Baciu Sun 1998 paper`
- `ProcTHOR Large-Scale Embodied AI Using Procedural Generation official project code GitHub`
- `CityDreamer Compositional Generative Model Unbounded 3D Cities official project code GitHub`
- `Holodeck Language Guided Generation 3D Embodied AI Environments official project code GitHub`
- `Computer-Generated Residential Building Layouts source code GitHub Merrell`
- `SceneCraft Ziniu Hu code GitHub Blender agent`
- `"Reconstruction of 3D virtual buildings from 2D architectural floor plans" pdf`

Project/code URLs in the evidence table were opened. Project-page read depth was generally **abstract + method summary**; repository read depth was **README + named source sections** in the code-check ledger.

Failures and fallbacks:

- **So et al.:** ACM landing and PDF routes returned 403; the CUHK publication record supplied the abstract and metadata. Full text remains blocked.
- **HouseCrafter:** `https://neu-vi.github.io/houseCrafter`, its slash form, and lowercase form returned 404. The CVF proceedings page and `https://hieu1999210.github.io/housecrafter` were used instead.
- **CGL PDF:** the host PDF fetcher reported unsupported content type. The shared PDF extractor first failed because `pdf-parse` was absent, then because the installed major version did not match the script API. A temporary `pdf-parse@1.1.1` install still hit a reader bug. Fallback `curl` + `pdftotext -layout` succeeded; sections 1, 6–8 were read from the 11-page author PDF.
- **SceneCraft:** PMLR, arXiv, and author pages were opened; none linked an official implementation repository.
- **CGL:** author/publication pages and paper PDF were opened; no official source repository was found.
- **Repositories:** all 15 selected clones succeeded. The HouseCrafter clone exceeded the initial 120-second foreground timeout but completed in the background.

### Deduplication and screening

- CGL appeared as three OpenAlex records: TOG DOI `10.1145/1882261.1866203`, SIGGRAPH Asia DOI `10.1145/1866158.1866203`, and a second proceedings DOI `10.1145/1882262.1866203`. They were merged as **one study**; the TOG record is cited.
- Preprint/proceedings pairs merged: AnyHome, 3D-GPT, Ctrl-Room, HouseCrafter, MeshGPT, SceneCraft, Vitruvio, Plan2Scene, Graph-to-3D, CC3D, Text2Room, DiffuScene, EchoScene, Holodeck, ProcTHOR, and CityDreamer.
- LayoutGPT was screened but excluded: its primary output is 2D visual layout (HTML/SVG-style composition), not a floorplan-central 3D generator.
- Surveys, datasets without a generation method, generic NeRF/text-to-3D object works, and broad 2026 scene-generation hits were not counted toward the 18-source cap.
- This is a bounded evidence set, not a systematic review. The 18 count is **unique studies**, not API records.

## Consensus

1. **Intermediate structure is a recurring control mechanism.** Independent works use architectural programs/floorplans (E02, E03, E06, E16), scene graphs/object sets (E04, E09, E10), or LLM-produced plans/graphs (E08, E11, E14, E18) before producing 3D. This consensus applies to controllable generation; it does not imply that all methods generate architectural shells.
2. **Explicit mesh output comes from identifiable pipelines.** Procedural extrusion/construction (E01–E03), multi-view RGB-D fusion (E07, E16, E18), and mesh-token decoding (E13) all yield explicit geometry. CC3D and CityDreamer instead yield implicit fields/renderings, so “3D generation” is not a single output contract.
3. **Code availability is weaker than paper availability.** Fifteen of eighteen works have official repositories, but full-pipeline reproducibility is not established: AnyHome and 3D-GPT are partial, several systems require large external assets/checkpoints, and three works have no official repo linked.

## Disagreements

- **Floorplan-central vs object-scene-centric:** Plan2Scene, CC3D, and HouseCrafter condition on architectural layout; Graph-to-3D, DiffuScene, and EchoScene primarily model object graphs/layouts. Grouping them without this distinction overstates architectural-floorplan coverage.
- **Output contract:** mesh/PLY/OBJ, implicit neural field, simulator JSON, and Blender script are not interchangeable. Cross-paper quality claims cannot be compared without a common export and evaluation protocol.
- **Text-to-3D meaning:** Text2Room and HouseCrafter lift 2D priors into geometry; AnyHome/Holodeck/SceneCraft/3D-GPT use LLMs plus procedural/retrieval pipelines; MeshGPT is not text-conditioned despite its name.
- **Metadata page ranges:** CVF and Crossref differ on some IEEE page ranges. This did not change year/venue identity; page numbers were therefore omitted from the evidence table.

## Trajectories

1. **Procedural/data-driven building layout → 3D:** So et al. (1998) → CGL (2010) → ProcTHOR (2022). The stable idea is to generate or interpret a plan, then instantiate structure procedurally.
2. **Floorplan-conditioned neural 3D:** Plan2Scene (2021) → CC3D (2023) → HouseCrafter (2025). The field moves from texture-focused reconstruction to implicit neural fields and then multi-view RGB-D diffusion/fusion.
3. **Scene-graph/object-layout generative models:** Graph-to-3D (2021) → DiffuScene (2024) → EchoScene (2024). Control shifts from fixed retrieval layouts toward diffusion over shapes/layouts and graph editing.
4. **LLM/text agents and 2D priors:** Text2Room (2023) → AnyHome/Holodeck/SceneCraft (2024) → 3D-GPT/Ctrl-Room (2025). LLMs increasingly produce plans, constraints, or code, while renderers/fusion pipelines supply 3D.
5. **Adjacent representation pushes:** Vitruvio (2024) brings sketch-conditioned building masses; MeshGPT (2024) brings direct triangle-token generation. Neither is a complete interior-floorplan system.

## What the literature does not settle

- A common benchmark for **architectural floorplan → editable, textured, watertight 3D building** across methods.
- Whether generated layouts satisfy structural, accessibility, environmental, or jurisdictional constraints; the included papers generally target visual/plausibility objectives.
- Reproducible end-to-end pipelines for multi-story houses with openings, stairs, furniture, materials, and mesh/BIM export.
- Sketch-to-interior generation: Vitruvio covers building mass from perspective sketches, not room-level floorplans.
- Consistent evaluation of layout fidelity, geometry quality, text adherence, and editability. Current studies use different datasets and representations.
- Full-code equivalence for AnyHome, 3D-GPT, SceneCraft, CGL, and So et al.
- Recency completeness: the 18-source cap did not fully screen 2026 follow-ups; this evidence set should not be treated as an exhaustive 2026 frontier survey.

## Handback

The follow-on synthesis should decide the taxonomy and comparison criteria: direct plan input vs generated plan vs object graph; explicit mesh vs implicit field vs simulator scene; and full vs partial code release. It should not infer implementation readiness from paper existence alone. A reproduction effort should first select one direct floorplan-to-mesh system (Plan2Scene or HouseCrafter) and one procedural baseline (ProcTHOR or CGL), then define a shared output/evaluation contract.

## Sources

1. So, Baciu, Sun. *Reconstruction of 3D Virtual Buildings from 2D Architectural Floor Plans.* VRST 1998. https://doi.org/10.1145/293701.293704 — metadata + CUHK abstract + PDF search snippet; full text blocked.
2. Merrell, Schkufza, Koltun. *Computer-Generated Residential Building Layouts.* ACM TOG 29(6), 2010. https://doi.org/10.1145/1882261.1866203 — author PDF §§1,6–8 read.
3. Vidanapathirana et al. *Plan2Scene.* CVPR 2021. https://doi.org/10.1109/CVPR46437.2021.01059 — paper sections + repo `9e4294a`.
4. Dhamo et al. *Graph-to-3D.* ICCV 2021. https://doi.org/10.1109/ICCV48922.2021.01604 — paper sections + repo `1db83c7`.
5. Deitke et al. *ProcTHOR.* NeurIPS 2022. https://doi.org/10.52202/068431-0433 — §3 + repo `53d5bd4`.
6. Bahmani et al. *CC3D.* ICCV 2023. https://doi.org/10.1109/ICCV51070.2023.00659 — §3 + repo `928376b`.
7. Höllein et al. *Text2Room.* ICCV 2023. https://doi.org/10.1109/ICCV51070.2023.00727 — method + repo `bcf9027`.
8. Fu et al. *AnyHome.* ECCV 2024. https://doi.org/10.1007/978-3-031-72933-1_4 — method + partial repo `6bd964b`.
9. Tang et al. *DiffuScene.* CVPR 2024. https://doi.org/10.1109/CVPR52733.2024.01938 — §3 + repo `d78a289`.
10. Zhai et al. *EchoScene.* ECCV 2024. https://doi.org/10.1007/978-3-031-72664-4_10 — §§4,6 + repo `fdc78e8`.
11. Yang et al. *Holodeck.* CVPR 2024. https://doi.org/10.1109/CVPR52733.2024.01536 — method + repo `362b8ed`.
12. Xie et al. *CityDreamer.* CVPR 2024. https://doi.org/10.1109/CVPR52733.2024.00923 — §3.1 + repo `b3acc0a`.
13. Siddiqui et al. *MeshGPT.* CVPR 2024. https://doi.org/10.1109/CVPR52733.2024.01855 — §§3,5 + repo `d7796dc`.
14. Hu et al. *SceneCraft.* ICML 2024. https://proceedings.mlr.press/v235/hu24g.html — §§2,3; no official repo linked.
15. Tono et al. *Vitruvio.* Automation in Construction 166, 2024. https://doi.org/10.1016/j.autcon.2024.105498 — §§3,4,7 + repo `48043d6`.
16. Chen et al. *HouseCrafter.* ICCV 2025. https://doi.org/10.1109/ICCV51701.2025.02641 — §3.1 + repo `fda9a0d`.
17. Sun et al. *3D-GPT.* 3DV 2025. https://doi.org/10.1109/3DV66043.2025.00119 — method + partial repo `590bf71`.
18. Fang et al. *Ctrl-Room.* 3DV 2025. https://doi.org/10.1109/3DV66043.2025.00069 — §§3,11 + repo `60b2b93`.
