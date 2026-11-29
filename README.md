<h1 align="center">Awesome Floorplan Generation</h1>

<p align="center">
  A curated collection of research on floorplan generation, reconstruction, 3D buildings, and mesh generation.<br>
  Papers, project pages, datasets, and source repositories are organized by task and method.
</p>

<p align="center">
  <a href="https://doi.org/10.1016/j.autcon.2025.106506"><img src="https://img.shields.io/badge/Featured%20paper-Automation%20in%20Construction-F58220?style=flat" alt="Featured paper"></a>
  <a href="https://github.com/sindresorhus/awesome"><img src="https://img.shields.io/badge/Awesome-List-527f8d?style=flat&logo=awesomelists" alt="Awesome list"></a>
  <a href="https://github.com/adeerkhan/Awesome-Floorplan-Generation/pulls"><img src="https://img.shields.io/badge/PRs-welcome-6a8993?style=flat" alt="Pull requests welcome"></a>
</p>

<p align="center">
  <a href="#methods-a-hierarchical-taxonomy"><strong>Methods</strong></a> &nbsp;·&nbsp;
  <a href="#datasets"><strong>Datasets</strong></a> &nbsp;·&nbsp;
  <a href="#tasks-and-applications"><strong>Applications</strong></a> &nbsp;·&nbsp;
  <a href="#surveys-and-reviews"><strong>Surveys</strong></a>
</p>

<details>
<summary><strong>Full table of contents</strong></summary>

- [Methods: A Hierarchical Taxonomy](#methods-a-hierarchical-taxonomy)
  - [Procedural Generation](#procedural-generation)
    - [Rule-based Generation](#rule-based-generation)
    - [Optimization-based Generation](#optimization-based-generation)
    - [LLM-based Generation](#llm-based-generation)
  - [Neural-2D Generation](#neural-2d-generation)
    - [Rasterized Representation](#rasterized-representation)
    - [Vectorized Representation](#vectorized-representation)
  - [Neural-3D Generation](#neural-3d-generation)
    - [Floorplan-to-3D](#floorplan-to-3d)
    - [Scene Graph and Object Layout](#scene-graph-and-object-layout)
    - [Mesh-native Generation](#mesh-native-generation)
    - [Language-to-3D](#language-to-3d)
  - [Reconstruction and Conversion](#reconstruction-and-conversion)
    - [Raster-to-Vector and Floorplan Understanding](#raster-to-vector-and-floorplan-understanding)
    - [Scan-to-Plan and Scan-to-BIM](#scan-to-plan-and-scan-to-bim)
    - [Partial-plan Completion](#partial-plan-completion)
    - [2D-to-3D Reconstruction](#2d-to-3d-reconstruction)
- [Datasets](#datasets)
  - [2D Floorplan Datasets](#2d-floorplan-datasets)
  - [3D and Building Datasets](#3d-and-building-datasets)
- [Evaluation and Benchmarks](#evaluation-and-benchmarks)
- [Tasks and Applications](#tasks-and-applications)
  - [Editing and Completion](#editing-and-completion)
  - [Performance-driven Design](#performance-driven-design)
  - [Human-AI Collaboration](#human-ai-collaboration)
  - [Commercial and Large-scale Layouts](#commercial-and-large-scale-layouts)
- [Surveys and Reviews](#surveys-and-reviews)
- [Repository Scrutiny](#repository-scrutiny)
- [Contributing](#contributing)

</details>

## Methods: A Hierarchical Taxonomy

Floorplan work crosses two dimensions: **what is produced** and **how it is
produced**. A diffusion model can generate a raster image, a vector graph, or a
3D layout; this index keeps those distinctions visible.

Paper metadata was checked through arXiv, OpenAlex, Semantic Scholar, and
Crossref. Project and repository links were opened. Source-inspected entries are
marked in the Method column; a repository link without that mark is a verified
link, not a full reproduction claim. Blank cells mean no primary link was found
in the checked boundary.

### Procedural Generation

#### Rule-based Generation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 1976 | Environment and Planning B | Exhaustive rectangular topology and dimensioning | [Synthesis and Optimization of Small Rectangular Floor Plans](https://doi.org/10.1068/b030037) |  |  |
| 1980 | Environment and Planning B | Shape grammars | [Introduction to Shape and Shape Grammars](https://doi.org/10.1068/b070343) |  |  |
| 2010 | International Journal of Computer Games Technology | Squarified treemaps for semantic floorplans | [Automatic Real-Time Generation of Floor Plans Based on Squarified Treemaps Algorithm](https://doi.org/10.1155/2010/624817) | [OA paper](https://downloads.hindawi.com/journals/ijcgt/2010/624817.pdf) |  |
| 2015 | ACM Transactions on Graphics | CGA++ procedural architecture grammar | [Advanced Procedural Modeling of Architecture](https://doi.org/10.1145/2766956) |  |  |
| 2022 | Buildings | Rule enumeration for office-building typologies | [Algorithmic Generation of Building Typology for Office Building Design](https://doi.org/10.3390/buildings12070884) | [Publisher](https://www.mdpi.com/2075-5309/12/7/884) |  |
| 2026 | Computers & Graphics | Graph-rule housing layout generation; full text blocked | [Automated Generation of Housing Layouts Using Graph-Rules](https://doi.org/10.1016/j.cag.2025.104506) | [Publisher](https://www.sciencedirect.com/science/article/pii/S0097849325003474) |  |
| 2026 | arXiv | DPLAN graph prototype for door and non-adjacency constraints | [DPLAN: Minimal Connectivity to Floorplan Generation](https://arxiv.org/abs/2606.21159v1) |  |  |

#### Optimization-based Generation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 1976 | Environment and Planning B | Linear and nonlinear optimization of rectangular plans | [Synthesis and Optimization of Small Rectangular Floor Plans](https://doi.org/10.1068/b030037) |  |  |
| 2010 | ACM Transactions on Graphics | Bayesian program synthesis plus Metropolis stochastic optimization | [Computer-Generated Residential Building Layouts](https://doi.org/10.1145/1882261.1866203) | [Project](https://vladlen.info/publications/computer-generated-residential-building-layouts/) |  |
| 2020 | Automation in Construction | Network-flow formulation and repeated linear optimization | [Automated Generation of Dimensioned Rectangular Floorplans](https://doi.org/10.1016/j.autcon.2020.103149) |  |  |
| 2024 | Knowledge and Information Systems | Deep reinforcement learning for community layouts; online 2024, issue 2025 | [Deep Reinforcement Learning for Community Architectural Layout Generation](https://doi.org/10.1007/s10115-024-02291-4) |  |  |
| 2025 | Applied Intelligence | Multi-scale edge-aware GNN and P-PLAN benchmark | [Complex Layout Generation for Large-Scale Floor Plans via Deep Edge-Aware GNNs](https://doi.org/10.1007/s10489-025-06311-w) | [Publisher](https://link.springer.com/article/10.1007/s10489-025-06311-w) |  |

#### LLM-based Generation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2023 | NeurIPS | LayoutGPT: retrieval-augmented LLM layout planning; source checked, furniture/image scope | [LayoutGPT: Compositional Visual Planning and Generation with Large Language Models](https://arxiv.org/abs/2305.15393v2) | [Project](https://layoutgpt.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=weixi-feng/LayoutGPT)](https://github.com/weixi-feng/LayoutGPT) |
| 2023 | ACL | Tell2Design: T5 over instruction-conditioned room-box sequences; source checked | [Tell2Design: A Dataset for Language-Guided Floor Plan Generation](https://doi.org/10.18653/v1/2023.acl-long.820) | [ACL](https://aclanthology.org/2023.acl-long.820/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=LengSicong/Tell2Design)](https://github.com/LengSicong/Tell2Design) |
| 2024 | arXiv | ChatHouseDiffusion: LLM-to-JSON plus masked diffusion and local editing; source checked | [ChatHouseDiffusion: Prompt-Guided Generation and Editing of Floor Plans](https://arxiv.org/abs/2410.11908v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ChatHouseDiffusion/chathousediffusion)](https://github.com/ChatHouseDiffusion/chathousediffusion) |
| 2024 | ECCV Workshops | I-Design: multi-agent furniture/scene layout; source checked, adjacent scope | [I-Design: Personalized LLM Interior Designer](https://arxiv.org/abs/2404.02838v1) | [Project](https://atcelen.github.io/I-Design/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=atcelen/IDesign)](https://github.com/atcelen/IDesign) |
| 2025 | IROS | LLplace: LoRA LLM for 3D furniture layout; repository is README-only | [LLplace: The 3D Indoor Scene Layout Generation and Editing via Large Language Model](https://doi.org/10.1109/iros60139.2025.11246995) | [Author](https://lujunru.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=YxuanAr/IROS2025-LLplace)](https://github.com/YxuanAr/IROS2025-LLplace) |
| 2024 | arXiv | DStruct2Design: Llama3/LoRA over JSON floorplan structures; source checked | [DStruct2Design: Data and Benchmarks for Data Structure Driven Generative Floor Plan Design](https://arxiv.org/abs/2407.15723v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=plstory/DS2D)](https://github.com/plstory/DS2D) |
| 2025 | eCAADe | FPDS: autoregressive next-room prediction; no official repository found | [FloorPlan-DeepSeek: A Multimodal Approach to Floorplan Generation Using Vector-Based Next Room Prediction](https://arxiv.org/abs/2506.21562v2) |  |  |
| 2026 | CVPR | HouseMind: room-instance tokenization for understanding, generation, and editing; code forthcoming | [Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans](https://arxiv.org/abs/2603.11640v1) | [Project](https://housemind.github.io/) |  |
| 2026 | AAAI | HouseTune: LLM chain-of-thought initialization plus diffusion refinement | [HouseTune: Two-Stage Floorplan Generation with LLM Assistance](https://doi.org/10.1609/aaai.v40i16.38417) |  |  |
| 2026 | arXiv | RenoLayout: renovation plus furniture layout with CPT-SFT-RL; no repository found | [RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design](https://arxiv.org/abs/2610.21366v1) |  |  |
| 2026 | arXiv | FML: structured floorplan markup language and autoregressive transformer | [Unified Vector Floorplan Generation via Markup Representation](https://arxiv.org/abs/2604.04859v1) | [Project](https://mapooon.github.io/FMLPage) |  |
| 2026 | arXiv | TLC-Plan: two-level VQ-VAE codebook and autoregressive vector generation; repository not audited | [TLC-Plan: A Two-Level Codebook Based Network for End-to-End Vector Floorplan Generation](https://arxiv.org/abs/2602.07100v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=rosolose/TLC-PLAN)](https://github.com/rosolose/TLC-PLAN) |
| 2026 | arXiv | HomeWorld: whole-home LLM floorplans plus furnished 3D scenes; repository not audited | [HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes](https://arxiv.org/abs/2606.06390v1) | [Project](https://kairos-homeworld.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Kairos-HomeWorld/HomeWorld)](https://github.com/Kairos-HomeWorld/HomeWorld) |

### Neural-2D Generation

#### Rasterized Representation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2017 | ICDAR | LSTM over sequenced architect actions | [Floor Plan Generation and Auto Completion Based on Recurrent Neural Networks](https://doi.org/10.1109/ICDAR.2017.272) |  |  |
| 2019 | ACM Transactions on Graphics | Two-stage CNN plus rule-based vector refinement; introduces RPLAN | [Data-Driven Interior Plan Generation for Residential Buildings](https://doi.org/10.1145/3355089.3356556) | [DeepLayout](http://staff.ustc.edu.cn/~fuxm/projects/DeepLayout/index.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=sepidsh/Housegan-data-reader)](https://github.com/sepidsh/Housegan-data-reader) |
| 2020 | ECCV | House-GAN: relational GAN over room masks; source checked | [House-GAN: Relational Generative Adversarial Networks for Graph-Constrained House Layout Generation](https://arxiv.org/abs/2003.06988v1) | [Project](https://ennauata.github.io/housegan/page.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ennauata/housegan)](https://github.com/ennauata/housegan) |
| 2020 | ACM Transactions on Graphics | Graph2Plan: retrieval, GNN/CNN, box refinement; source checked, MATLAB post-processing | [Graph2Plan: Learning Floorplan Generation from Layout Graphs](https://arxiv.org/abs/2004.13204v1) | [Project](https://vcc.tech/research/2020/Graph2Plan) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=HanHan55/Graph2plan)](https://github.com/HanHan55/Graph2plan) |
| 2021 | CVPR | House-GAN++: iterative mask-conditioned refinement; source checked, default entrypoint mismatch | [House-GAN++: Generative Adversarial Layout Refinement Networks](https://arxiv.org/abs/2103.02574v1) | [Project](https://ennauata.github.io/houseganpp/page.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ennauata/houseganpp)](https://github.com/ennauata/houseganpp) |
| 2023 | CVPR | GTGAN: graph Transformer GAN for masks, boxes, and roofs | [Graph Transformer GANs for Graph-Constrained House Generation](https://arxiv.org/abs/2303.08225v1) | [Zenodo](https://zenodo.org/records/8337009) |  |
| 2024 | Journal of Building Engineering | FloorDiffusion: conditional raster generation with parameter-efficient fine-tuning and inpainting | [FloorDiffusion: Diffusion Model-Based Conditional Floorplan Image Generation Method](https://doi.org/10.1016/j.jobe.2024.110320) |  |  |
| 2026 | ESANN | Boundary-constrained diffusion with a diversity score | [Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity](https://arxiv.org/abs/2602.01949v1) |  |  |

#### Vectorized Representation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2021 | ICCV | Autoregressive Transformer over constraint graphs | [Generative Layout Modeling Using Constraint Graphs](https://doi.org/10.1109/ICCV48922.2021.00662) |  |  |
| 2022 | Automation in Construction | FloorplanGAN: vector generator with differentiable raster discriminator; source checked, evaluation incomplete | [FloorplanGAN: Vector Residential Floorplan Adversarial Generation](https://doi.org/10.1016/j.autcon.2022.104470) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=luozn15/FloorplanGAN)](https://github.com/luozn15/FloorplanGAN) |
| 2022 | ACM Transactions on Graphics | WallPlan: window prediction plus progressive wall-graph generation; source checked, data-limited | [WallPlan: Synthesizing Floorplans by Learning to Generate Wall Graphs](https://doi.org/10.1145/3528223.3530135) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=cgjiahui/WallPlan)](https://github.com/cgjiahui/WallPlan) |
| 2022 | ECCV | Graph-constrained autoregressive draft plus panoptic refinement | [End-to-End Graph-Constrained Vectorized Floorplan Generation with Panoptic Refinement](https://arxiv.org/abs/2207.13268v1) |  |  |
| 2023 | CVPR | HouseDiffusion: discrete and continuous coordinate denoising; source checked, stale README paths | [HouseDiffusion: Vector Floorplan Generation via a Diffusion Model with Discrete and Continuous Denoising](https://arxiv.org/abs/2211.13287v1) | [Project](https://aminshabani.github.io/housediffusion) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=aminshabani/house_diffusion)](https://github.com/aminshabani/house_diffusion) |
| 2024 | ACM Multimedia | Cons2Plan: conditional vector diffusion from graphs and boundaries | [Cons2Plan: Vector Floorplan Generation from Various Conditions](https://doi.org/10.1145/3664647.3680681) |  |  |
| 2025 | AAAI | GSDiff: geometry-enhanced structural graph generation | [GSDiff: Synthesizing Vector Floorplans via Geometry-Enhanced Structural Graph Generation](https://doi.org/10.1609/aaai.v39i16.33904) |  |  |
| 2025 | arXiv | FloorplanMAE: masked autoencoder completion from partial plans | [FloorplanMAE: A Self-Supervised Framework for Complete Floorplan Generation from Partial Inputs](https://arxiv.org/abs/2506.08363v2) |  |  |
| 2025 | arXiv | Unit Region Encoding: shared geometry-aware representation | [Unit Region Encoding: A Unified and Compact Geometry-Aware Representation for Floorplan Applications](https://arxiv.org/abs/2501.11097v1) |  |  |

### Neural-3D Generation

#### Floorplan-to-3D

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2021 | CVPR | Plan2Scene: vectorization, CAD placement, and texture propagation; source checked | [Plan2Scene: Converting Floorplans to 3D Scenes](https://doi.org/10.1109/CVPR46437.2021.01059) | [Project](https://3dlg-hcvc.github.io/plan2scene) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=3dlg-hcvc/plan2scene)](https://github.com/3dlg-hcvc/plan2scene) |
| 2023 | ICCV | CC3D: layout-conditioned 3D GAN and implicit field; source checked | [CC3D: Layout-Conditioned Generation of Compositional 3D Scenes](https://doi.org/10.1109/ICCV51070.2023.00659) | [Project](https://sherwinbahmani.github.io/cc3d) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=sherwinbahmani/cc3d)](https://github.com/sherwinbahmani/cc3d) |
| 2024 | Automation in Construction | Vitruvio: sketch-conditioned building-mass CVA; source checked, no interior plan | [Vitruvio: Conditional Variational Autoencoder to Generate Building Meshes via Single Perspective Sketches](https://doi.org/10.1016/j.autcon.2024.105498) | [Project](https://cdinstitute.github.io/Vitruvio) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=CDInstitute/Vitruvio)](https://github.com/CDInstitute/Vitruvio) |
| 2025 | ICCV | HouseCrafter: floorplan-conditioned multi-view RGB-D and TSDF fusion; source checked, external checkpoints | [HouseCrafter: Lifting Floorplans to 3D Scenes with 2D Diffusion Models](https://doi.org/10.1109/ICCV51701.2025.02641) | [CVF](https://openaccess.thecvf.com/content/ICCV2025/html/Chen_HouseCrafter_Lifting_Floorplans_to_3D_Scenes_with_2D_Diffusion_Models_ICCV_2025_paper.html); [fallback](https://hieu1999210.github.io/housecrafter) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=neu-vi/houseCrafter)](https://github.com/neu-vi/houseCrafter) |

#### Scene Graph and Object Layout

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2021 | ICCV | Graph-to-3D: GCN and VAE over object scene graphs; source checked, adjacent scope | [Graph-to-3D: End-to-End Generation and Manipulation of 3D Scenes Using Semantic Graphs](https://doi.org/10.1109/ICCV48922.2021.01604) | [Project](https://he-dhamo.github.io/Graphto3D) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=he-dhamo/graphto3d)](https://github.com/he-dhamo/graphto3d) |
| 2022 | NeurIPS | ProcTHOR: procedural floorplan and interactive house generation; source checked | [ProcTHOR: Large-Scale Embodied AI Using Procedural Generation](https://arxiv.org/abs/2206.06994v1) | [Project](https://procthor.allenai.org/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=allenai/procTHOR)](https://github.com/allenai/procTHOR) |
| 2024 | CVPR | DiffuScene: object-attribute diffusion plus CAD retrieval; source checked | [DiffuScene: Denoising Diffusion Models for Generative Indoor Scene Synthesis](https://doi.org/10.1109/CVPR52733.2024.01938) | [Project](https://tangjiapeng.github.io/projects/DiffuScene/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=tangjiapeng/DiffuScene)](https://github.com/tangjiapeng/DiffuScene) |
| 2024 | ECCV | EchoScene: graph-conditioned layout and shape diffusion; source checked | [EchoScene: Indoor Scene Generation via Information Echo over Scene Graph Diffusion](https://arxiv.org/abs/2405.00915v2) | [Project](https://sites.google.com/view/echoscene) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ymxlzgy/echoscene)](https://github.com/ymxlzgy/echoscene) |
| 2024 | CVPR | CityDreamer: unbounded city layout and neural fields; source checked, urban context | [CityDreamer: Compositional Generative Model of Unbounded 3D Cities](https://arxiv.org/abs/2309.00610v3) | [Project](https://haozhexie.com/project/city-dreamer) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=hzxie/CityDreamer)](https://github.com/hzxie/CityDreamer) |

#### Mesh-native Generation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2023 | ICCV | Text2Room: image/depth/inpainting and mesh fusion; source checked, no explicit floorplan | [Text2Room: Extracting Textured 3D Meshes from 2D Text-to-Image Models](https://arxiv.org/abs/2303.11989v2) | [Project](https://lukashoel.github.io/text-to-room) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=lukasHoel/text2room)](https://github.com/lukasHoel/text2room) |
| 2024 | CVPR | MeshGPT: autoregressive triangle-token generation; source checked, not text-conditioned | [MeshGPT: Generating Triangle Meshes with Decoder-Only Transformers](https://arxiv.org/abs/2311.15475v1) | [Project](https://nihalsid.github.io/mesh-gpt) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=audi/MeshGPT)](https://github.com/audi/MeshGPT) |
| 2025 | 3DV | Ctrl-Room: text-to-layout, panorama, and mesh reconstruction; source checked, training TODO | [Ctrl-Room: Controllable Text-to-3D Room Meshes Generation with Layout Constraints](https://arxiv.org/abs/2310.03602v5) | [Project](https://fangchuan.github.io/ctrl-room.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=fangchuan/Ctrl-Room)](https://github.com/fangchuan/Ctrl-Room) |

#### Language-to-3D

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2024 | ECCV | AnyHome: LLM floorplan plus structured textured house; source checked, partial release | [AnyHome: Open-Vocabulary Generation of Structured and Textured 3D Homes](https://arxiv.org/abs/2312.06644v3) | [Project](https://ivl.cs.brown.edu/research/anyhome) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=FreddieRao/anyhome_github)](https://github.com/FreddieRao/anyhome_github) |
| 2024 | CVPR | Holodeck: LLM floorplan, asset retrieval, solver, and procedural scene; source checked | [Holodeck: Language Guided Generation of 3D Embodied AI Environments](https://arxiv.org/abs/2312.09067v2) | [Project](https://yueyang1996.github.io/holodeck/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=allenai/Holodeck)](https://github.com/allenai/Holodeck) |
| 2024 | ICML | SceneCraft: LLM agent writes Blender Python; no official repository linked | [SceneCraft: An LLM Agent for Synthesizing 3D Scenes as Blender Code](https://arxiv.org/abs/2403.01248v1) | [PMLR](https://proceedings.mlr.press/v235/hu24g.html) |  |
| 2025 | 3DV | 3D-GPT: multi-agent procedural modeling; source checked, partial release | [3D-GPT: Procedural 3D Modeling with Large Language Models](https://arxiv.org/abs/2310.12945v2) | [Project](https://chuny1.github.io/3DGPT/3dgpt.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Chuny1/3DGPT)](https://github.com/Chuny1/3DGPT) |

### Reconstruction and Conversion

#### Raster-to-Vector and Floorplan Understanding

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2017 | ICCV | Raster-to-Vector: typed junction prediction plus integer-programming primitive selection; source checked | [Raster-to-Vector: Revisiting Floorplan Transformation](https://doi.org/10.1109/ICCV.2017.241) | [Project](https://art-programmer.github.io/floorplan-transformation.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=art-programmer/FloorplanTransformation)](https://github.com/art-programmer/FloorplanTransformation) |
| 2019 | SCIA | CubiCasa5K: multi-task floorplan parser and SVG dataset; source checked | [CubiCasa5K: A Dataset and an Improved Multi-Task Model for Floorplan Image Analysis](https://arxiv.org/abs/1904.01920v1) | [Dataset](https://zenodo.org/record/2613548) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=CubiCasa/CubiCasa5k)](https://github.com/CubiCasa/CubiCasa5k) |
| 2019 | ICCV | Deep Floor Plan Recognition: shared encoder and boundary-guided room attention; source checked | [Deep Floor Plan Recognition Using a Multi-Task Network with Room-Boundary-Guided Attention](https://doi.org/10.1109/ICCV.2019.00919) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=zlzeng/DeepFloorplan)](https://github.com/zlzeng/DeepFloorplan) |
| 2021 | ICCV | FloorPlanCAD: vector CAD symbol dataset and panoptic baseline; site checked | [FloorPlanCAD: A Dataset for Floor Plan Image Analysis](https://arxiv.org/abs/2105.07147v2) | [Dataset](https://floorplancad.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=floorplancad/floorplancad.github.io)](https://github.com/floorplancad/floorplancad.github.io) |
| 2021 | CVPR | Residential floor plan recognition, metric vectorization, and 3D reconstruction; no official repo found | [Residential Floor Plan Recognition and Reconstruction](https://doi.org/10.1109/CVPR46437.2021.01644) |  |  |
| 2022 | CVPR | HEAT: corner detection plus holistic edge-attention Transformer; source checked | [HEAT: Holistic Edge Attention Transformer for Structured Reconstruction](https://doi.org/10.1109/CVPR52688.2022.00384) | [Project](https://heat-structured-reconstruction.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=woodfrog/heat)](https://github.com/woodfrog/heat) |
| 2023 | CVPR | RoomFormer: two-level room/corner queries and polygon matching; source checked | [Connecting the Dots: Floorplan Reconstruction Using Two-Level Queries](https://doi.org/10.1109/CVPR52729.2023.00088) | [Project](https://ywyue.github.io/RoomFormer/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ywyue/RoomFormer)](https://github.com/ywyue/RoomFormer) |
| 2023 | arXiv | GLSP: junction heatmap plus attention GNN for typed line segments; no official repo found | [Parsing Line Segments in Floor Plan Images with Graph Neural Networks](https://arxiv.org/abs/2303.03851v1) | [Author](https://chenmingxiang110.github.io/publication/paper_2303_03851) |  |
| 2024 | Computer Graphics Forum | Raster-to-Graph: autoregressive structural graph prediction; source checked | [Raster-to-Graph: Floorplan Recognition via Autoregressive Graph Prediction with an Attention Transformer](https://doi.org/10.1111/cgf.15007) | [Author](https://wutomwu.github.io/particulars.html?id=5) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=SizheHu/Raster-to-Graph)](https://github.com/SizheHu/Raster-to-Graph) |
| 2024 | ASTI / DTIIC-PACT | SketchPLAN: sketch segmentation, vectorization, and Revit conversion; abstract only | [SketchPLAN: Recognition and Vectorization of Floorplan Sketches](https://doi.org/10.1007/978-3-031-59329-1_6) | [Publisher](https://link.springer.com/chapter/10.1007/978-3-031-59329-1_6) |  |

#### Scan-to-Plan and Scan-to-BIM

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2018 | ECCV | FloorNet: PointNet, top-down FCN, RGB CNN, and integer programming; source checked | [FloorNet: A Unified Framework for Floorplan Reconstruction from 3D Scans](https://doi.org/10.1007/978-3-030-01231-1_13) | [Project](https://art-programmer.github.io/floornet.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=art-programmer/FloorNet)](https://github.com/art-programmer/FloorNet) |
| 2019 | ICCV | Floor-SP: room proposals plus coordinate descent and shortest-path optimization; source checked | [Floor-SP: Inverse CAD for Floorplans by Sequential Room-Wise Shortest Path](https://doi.org/10.1109/ICCV.2019.00275) | [Project](https://jcchen.me/floor-sp/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=woodfrog/floor-sp)](https://github.com/woodfrog/floor-sp) |
| 2020 | arXiv | Scan2Plan: deep voting plus shortest-path room perimeters | [Scan2Plan: Efficient Floorplan Generation from 3D Scans of Indoor Scenes](https://arxiv.org/abs/2003.07356v1) |  |  |
| 2020 | Applied Sciences | Point-cloud CAD: plane segmentation, IFC walls, and SVG export; source checked | [Automatic 2D Floorplan CAD Generation from 3D Point Clouds](https://doi.org/10.3390/app10082817) | [Repo](https://github.com/joyjo/to-generate-2D-floorplan-CAD-from-3D-point-clouds) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=joyjo/to-generate-2D-floorplan-CAD-from-3D-point-clouds)](https://github.com/joyjo/to-generate-2D-floorplan-CAD-from-3D-point-clouds) |
| 2021 | ISPRS Journal of Photogrammetry and Remote Sensing | Space partitioning and energy minimization from raw sensor data | [Floorplan Generation from 3D Point Clouds: A Space Partitioning Approach](https://doi.org/10.1016/j.isprsjprs.2021.02.012) | [HAL](https://hal.inria.fr/hal-03387916) |  |
| 2022 | Automation in Construction | 3D deep learning plus morphological BIM generation | [BIM Generation from 3D Point Clouds by Combining 3D Deep Learning and Improved Morphological Approach](https://doi.org/10.1016/j.autcon.2022.104422) |  |  |
| 2023 | NeurIPS | SLIBO-Net: dual Transformer plus cell-complex regularization; linked project is dead | [SLIBO-Net: Floorplan Reconstruction from 3D Point Clouds](https://doi.org/10.52202/075280-2118) | [NTHU](https://cgv.cs.nthu.edu.tw/projects/none5) |  |
| 2023 | arXiv | PointNet++ semantics plus RANSAC for clutter-resistant scan-to-plan | [A Hybrid Semantic-Geometric Approach for Clutter-Resistant Floorplan Generation from Building Point Clouds](https://arxiv.org/abs/2305.15420v1) |  |  |
| 2024 | ECCV | PolyRoom: segmentation-initialized room queries and contour sampling; source checked | [PolyRoom: Polygon-Based Room Shape Generation](https://arxiv.org/abs/2407.10439v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=3dv-casia/PolyRoom)](https://github.com/3dv-casia/PolyRoom) |
| 2024 | ECCV | FRI-Net: room-wise implicit occupancy and shape assembly; source checked | [FRI-Net: Floorplan Reconstruction via Room-Wise Implicit Representation](https://arxiv.org/abs/2407.10687v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Daisy-1227/FRI-Net)](https://github.com/Daisy-1227/FRI-Net) |
| 2024 | arXiv | Structure-preserving planar simplification of indoor point clouds | [Structure-Preserving Planar Simplification for Indoor Environments](https://arxiv.org/abs/2408.06814v2) |  |  |
| 2024 | Journal of Building Engineering | Iterative RANSAC line segmentation for indoor floorplan reconstruction | [Floor Plan Reconstruction from Indoor 3D Point Clouds Using Iterative RANSAC Line Segmentation](https://doi.org/10.1016/j.jobe.2024.109238) |  |  |

#### Partial-plan Completion

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2023 | BMVC | Cascading room/door decoders plus House-GAN++ refinement; code coming soon | [Floorplan Restoration by Structure Hallucinating Transformer Cascades](https://arxiv.org/abs/2206.00645v4) | [Project](https://sepidsh.github.io/floorplan_restore) |  |
| 2023 | ICCV Workshops | Graph-conditioned diffusion from sparse room polygons; no official repo found | [Floor Plan Reconstruction from Sparse Views Combining Graph Neural Network and Diffusion](https://doi.org/10.1109/ICCVW60793.2023.00173) | [Record](https://researchportal.ip-paris.fr/en/publications/floor-plan-reconstruction-from-sparse-views-combining-graph-neura/) |  |
| 2025 | CAADRIA | FloorplanMAE: masked autoencoder completion from partial plans; no official repo found | [FloorplanMAE: A Self-Supervised Framework for Complete Floorplan Generation from Partial Inputs](https://arxiv.org/abs/2506.08363v2) |  |  |

#### 2D-to-3D Reconstruction

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 1998 | ACM VRST | Semi-automated extrusion and modeling from architectural plans; full text blocked | [Reconstruction of 3D Virtual Buildings from 2D Architectural Floor Plans](https://doi.org/10.1145/293701.293704) | [CUHK](https://research.cuhk.edu.hk/en/publications/reconstruction-of-3d-virtual-buildings-from-2d-architectural-floo-2) |  |
| 2018 | ECCV | FloorNet: unified framework for floorplan reconstruction from 3D scans; source checked | [FloorNet: A Unified Framework for Floorplan Reconstruction from 3D Scans](https://doi.org/10.1007/978-3-030-01231-1_13) | [Project](https://art-programmer.github.io/floornet.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=art-programmer/FloorNet)](https://github.com/art-programmer/FloorNet) |
| 2023 | MVA | Automatic reconstruction of semantic 3D models from 2D floor plans | [Automatic Reconstruction of Semantic 3D Models from 2D Floor Plans](https://doi.org/10.23919/MVA57639.2023.10215746) |  |  |

## Datasets

### 2D Floorplan Datasets

| Year | Type | Source | Dataset | Paper | Project |
|------|------|--------|---------|-------|---------|
| 2016 | Real, licensed | Real estate | LIFULL HOME'S high-resolution floorplan images | [Dataset record](https://doi.org/10.32130/idr.6.2) | [NII dataset](https://www.nii.ac.jp/dsc/idr/en/lifull/) |
| 2019 | Real | Residential | RPLAN | [Data-Driven Interior Plan Generation](https://doi.org/10.1145/3355089.3356556) | [DeepLayout](http://staff.ustc.edu.cn/~fuxm/projects/DeepLayout/index.html) |
| 2019 | Real, annotated | Residential | CubiCasa5K | [CubiCasa5K](https://arxiv.org/abs/1904.01920v1) | [Zenodo](https://zenodo.org/record/2613548) |
| 2021 | Vector CAD | Residential and commercial | FloorPlanCAD | [FloorPlanCAD](https://arxiv.org/abs/2105.07147v2) | [Dataset](https://floorplancad.github.io/) |
| 2022 | Synthetic | Residential houses | ProcTHOR-10k | [ProcTHOR](https://arxiv.org/abs/2206.06994v1) | [Project](https://procthor.allenai.org/) |
| 2023 | Language + plan | Residential | Tell2Design | [Tell2Design](https://doi.org/10.18653/v1/2023.acl-long.820) | [ACL](https://aclanthology.org/2023.acl-long.820/) |
| 2024 | Real, complex | Multi-apartment | Modified Swiss Dwellings, MSD | [MSD](https://arxiv.org/abs/2407.10121v3) | [Kaggle](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings) |
| 2024 | Derived, constraints | Residential | DStruct2Design | [DStruct2Design](https://arxiv.org/abs/2407.15723v1) | [Repo](https://github.com/plstory/DS2D) |
| 2025 | Real, public buildings | Commercial and public | P-PLAN | [Complex Layout Generation](https://doi.org/10.1007/s10489-025-06311-w) | [Publisher](https://link.springer.com/article/10.1007/s10489-025-06311-w) |
| 2025 | Real, South Asian | Residential units | ResPlan | [ResPlan](https://arxiv.org/abs/2508.14006v2) | [Kaggle](https://www.kaggle.com/datasets/resplan/resplan) |
| 2025 | Multimodal, energy | Residential | MRED-14 | [MRED-14](https://doi.org/10.1145/3746027.3754949) | [ACM](https://dl.acm.org/doi/10.1145/3746027.3754949) |
| 2025 | Photo-to-plan benchmark | Apartments | Blueprint-Bench | [Blueprint-Bench](https://arxiv.org/abs/2509.25229v1) | [Leaderboard](https://andonlabs.com/evals/blueprint-bench) |

### 3D and Building Datasets

| Year | Type | Source | Dataset | Paper | Project |
|------|------|--------|---------|-------|---------|
| 2020 | Synthetic, photorealistic | Indoor buildings | Structured3D | [Structured3D](https://arxiv.org/abs/1908.00222) | [Project](https://structured3d-dataset.org/) |
| 2020 | Synthetic, furniture | 3D assets | 3D-FUTURE | [3D-FUTURE](https://arxiv.org/abs/2009.09633) | [Project](https://tianchi.aliyun.com/specials/promotion/alibaba-3d-future) |
| 2021 | Synthetic, furnished | Indoor rooms | 3D-FRONT | [3D-FRONT](https://arxiv.org/abs/2011.09127) | [Project](https://tianchi.aliyun.com/specials/promotion/alibaba-3d-scene-dataset) |
| 2022 | Synthetic, interactive | Houses | ProcTHOR | [ProcTHOR](https://arxiv.org/abs/2206.06994v1) | [Project](https://procthor.allenai.org/) |
| 2024 | Real, complex | Multi-apartment | MSD | [MSD](https://arxiv.org/abs/2407.10121v3) | [Kaggle](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings) |

## Evaluation and Benchmarks

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2024 | arXiv | DStruct2Design: numerical self/prompt consistency and graph metrics; source checked | [DStruct2Design](https://arxiv.org/abs/2407.15723v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=plstory/DS2D)](https://github.com/plstory/DS2D) |
| 2025 | ACM Multimedia | MRED-14: multimodal residential energy dataset and generator | [MRED-14](https://doi.org/10.1145/3746027.3754949) | [ACM](https://dl.acm.org/doi/10.1145/3746027.3754949) |  |
| 2025 | Buildings | RFP-A: room count, graph, quadrant, and per-room IoU evaluation | [Comprehensive Dedicated Metrics for Floor Plan Generation](https://doi.org/10.3390/buildings15101674) | [Publisher](https://www.mdpi.com/2075-5309/15/10/1674) |  |
| 2025 | arXiv | Blueprint-Bench: photo-to-plan benchmark for LLMs, image models, agents, and humans; generation repo checked, scoring absent | [Blueprint-Bench](https://arxiv.org/abs/2509.25229v1) | [Leaderboard](https://andonlabs.com/evals/blueprint-bench) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=AndonLabs/Blueprint-Bench-generation)](https://github.com/AndonLabs/Blueprint-Bench-generation) |
| 2025 | ICCCBE | Replication of two point-cloud-to-floorplan methods on residential datasets | [Residential Floor Plan Reconstruction Benchmark](https://doi.org/10.1007/978-3-031-87364-5_34) | [DepositOnce](https://doi.org/10.14279/depositonce-23913) |  |
| 2026 | arXiv | RPLAN-SSI: space-syntax integration and distributional alignment | [Rethinking Floorplan Generation with Space Syntax](https://arxiv.org/abs/2602.22507v4) |  |  |

## Tasks and Applications

### Editing and Completion

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2020 | ACM Transactions on Graphics | Graph2Plan: editable layout graphs and human-in-the-loop regeneration; source checked | [Graph2Plan](https://arxiv.org/abs/2004.13204v1) | [Project](https://vcc.tech/research/2020/Graph2Plan) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=HanHan55/Graph2plan)](https://github.com/HanHan55/Graph2plan) |
| 2024 | arXiv | ChatHouseDiffusion: prompt-guided generation and localized editing; source checked | [ChatHouseDiffusion](https://arxiv.org/abs/2410.11908v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ChatHouseDiffusion/chathousediffusion)](https://github.com/ChatHouseDiffusion/chathousediffusion) |
| 2025 | arXiv | FloorplanMAE: complete a plan from partial input | [FloorplanMAE](https://arxiv.org/abs/2506.08363v2) |  |  |
| 2026 | CVPR | HouseMind: add/delete editing through room-instance tokens; code forthcoming | [HouseMind](https://arxiv.org/abs/2603.11640v1) | [Project](https://housemind.github.io/) |  |
| 2026 | arXiv | RenoLayout: preserve structural elements while renovating and placing furniture | [RenoLayout](https://arxiv.org/abs/2610.21366v1) |  |  |

### Performance-driven Design

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2022 | Sustainability | Pix2Pix SD-GAN trained on Solar Decathlon plans and checked with DesignBuilder | [A Deep Learning Approach toward Energy-Effective Residential Building Floor Plan Generation](https://doi.org/10.3390/su14138074) | [Publisher](https://www.mdpi.com/2071-1050/14/13/8074) |  |
| 2025 | ACM Multimedia | MRED-14: energy values among fourteen conditioning modalities | [MRED-14](https://doi.org/10.1145/3746027.3754949) | [ACM](https://dl.acm.org/doi/10.1145/3746027.3754949) |  |
| 2025 | npj Clean Energy | Review of automated floorplan generation with energy-efficiency optimization | [A Review of Artificial Intelligence Methodologies in Computational Automated Generation of High Performance Floorplans](https://doi.org/10.1038/s44406-025-00002-8) | [Article](https://www.nature.com/articles/s44406-025-00002-8) |  |

### Human-AI Collaboration

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2020 | ACM Transactions on Graphics | Graph2Plan: sparse constraints, graph editing, and regeneration | [Graph2Plan](https://arxiv.org/abs/2004.13204v1) | [Project](https://vcc.tech/research/2020/Graph2Plan) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=HanHan55/Graph2plan)](https://github.com/HanHan55/Graph2plan) |
| 2022 | AAAI | Uncertainty-based active expert correction for floorplan symbol detection | [Designing a Human-in-the-Loop System for Object Detection in Floor Plans](https://doi.org/10.1609/aaai.v36i11.21522) | [AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/21522) |  |
| 2023 | ACL | Tell2Design: human and artificial instructions with alignment evaluation | [Tell2Design](https://doi.org/10.18653/v1/2023.acl-long.820) | [ACL](https://aclanthology.org/2023.acl-long.820/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=LengSicong/Tell2Design)](https://github.com/LengSicong/Tell2Design) |
| 2024 | ECCV Workshops | I-Design: multi-agent proposal, correction, and pairwise user study | [I-Design](https://arxiv.org/abs/2404.02838v1) | [Project](https://atcelen.github.io/I-Design/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=atcelen/IDesign)](https://github.com/atcelen/IDesign) |

### Commercial and Large-scale Layouts

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2022 | Buildings | Office-building typology enumeration | [Algorithmic Generation of Building Typology for Office Building Design](https://doi.org/10.3390/buildings12070884) | [Publisher](https://www.mdpi.com/2075-5309/12/7/884) |  |
| 2024 | ECCV | MSD: building-complex benchmark and two baselines; dataset code checked, model code on development branches | [MSD: A Benchmark Dataset for Floor Plan Generation of Building Complexes](https://arxiv.org/abs/2407.10121v3) | [Kaggle](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=caspervanengelenburg/msd)](https://github.com/caspervanengelenburg/msd) |
| 2024 | Automation in Construction | Graph-constrained GAN for modular high-rise residential design | [Intelligent Floor Plan Design of Modular High-Rise Residential Building](https://doi.org/10.1016/j.autcon.2023.105264) |  |  |
| 2024 | Automation in Construction | Site2Flat: TranSD-GAN and transfer learning; source checked, missing data/weights/requirements | [Automated Layout Generation from Sites to Flats Using GAN and Transfer Learning](https://doi.org/10.1016/j.autcon.2024.105668) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=lufengWong/Site2Flat)](https://github.com/lufengWong/Site2Flat) |
| 2024 | Knowledge and Information Systems | Deep reinforcement learning for community layouts | [Deep Reinforcement Learning for Community Architectural Layout Generation](https://doi.org/10.1007/s10115-024-02291-4) |  |  |
| 2025 | Applied Intelligence | P-PLAN: public-space floorplans and edge-aware GNNs | [Complex Layout Generation for Large-Scale Floor Plans](https://doi.org/10.1007/s10489-025-06311-w) | [Publisher](https://link.springer.com/article/10.1007/s10489-025-06311-w) |  |

## Surveys and Reviews

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2022 | Automation in Construction | Review of floorplan-generation paradigms and applications; full text blocked here | [Automated Floorplan Generation in Architectural Design: A Review of Methods and Applications](https://doi.org/10.1016/j.autcon.2022.104385) | [OA record](https://escholarship.org/uc/item/42d0s4v3) |  |
| 2024 | SN Computer Science | Review of procedural and deep generative house-floorplan methods; full text closed | [From Algorithms to Architecture: Computational Methods for House Floorplan Generation](https://doi.org/10.1007/s42979-024-02907-0) |  |  |
| 2025 | Automation in Construction | **Featured paper:** review of generative AI for architectural design automation; metadata and references verified, full text blocked | [Generative AI Approaches for Architectural Design Automation](https://doi.org/10.1016/j.autcon.2025.106506) | [Author publications](https://adeerkhan.github.io/) |  |
| 2025 | Computational Visual Media | Review of floorplan, scene, building, and site layout generation; full HTML read | [Computer-Aided Layout Generation for Building Design: A Review](https://doi.org/10.26599/cvm.2025.9450484) | [arXiv](https://arxiv.org/abs/2504.09694v1) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=jcliu0428/awesome-building-layout-generation)](https://github.com/jcliu0428/awesome-building-layout-generation) |
| 2025 | npj Clean Energy | Review of AI methods for high-performance floorplans; full HTML read | [A Review of Artificial Intelligence Methodologies in Computational Automated Generation of High Performance Floorplans](https://doi.org/10.1038/s44406-025-00002-8) | [Article](https://www.nature.com/articles/s44406-025-00002-8) |  |
| 2025 | Journal of Asian Architecture and Building Engineering | Review of data-driven and knowledge-driven spatial layouts; online 2025, print 2026 | [Generative Design for Architectural Spatial Layouts: A Review of Technical Approaches](https://doi.org/10.1080/13467581.2025.2512235) |  |  |

## Repository Scrutiny

A repository link is not a reproduction claim. The following checks were made
against pinned commits on 2026-11-28/29. “Source checked” means README and named
implementation files were read; no model was trained or paper metric reproduced
unless explicitly stated.

- **House-GAN++:** the improved mask-conditioned generator exists, but the
  default train/test scripts import a different generator. Paper-faithful
  refinement needs manual wiring.
- **Graph2Plan:** the GNN/CNN and interactive graph code exist, but final
  alignment starts a MATLAB engine; the full pipeline is not Python-only.
- **FloorplanGAN:** vector generation and raster discrimination are present;
  pretrained testing and metric evaluation are marked “Coming soon.”
- **WallPlan:** wall-graph generation is present, but the full dataset and trained
  models are withheld for copyright reasons.
- **HouseDiffusion:** transformer, graph masks, and dual continuous/discrete
  heads are present; README paths are stale and the authors warn the code is not
  cleaned.
- **AnyHome:** floorplan and layout code exist, but the README marks only the
  floorplan module complete; SDS, trajectory, and texture modules are not a
  verified full release.
- **3D-GPT:** parser and Infinigen parameter code exist, but the task-dispatch
  agent and modified Infinigen release are not verified.
- **HouseCrafter:** RGB-D generation and Open3D fusion scripts exist; checkpoints
  are external and the advertised project URL returned 404.
- **MSD:** the default branch contains dataset curation and plotting. U-Net code
  is on `unet` at `4b6e3721`; Modified HouseDiffusion is on
  `wip-house-diffusion-msd` at `e504099c`. The main README's `yt` branch pointer
  is stale.
- **Site2Flat:** generator, discriminator, transfer-learning, and Grasshopper
  source exist, but no requirements file, weights, or training data are included.
- **LLplace:** the repository contains only a README.
- **HouseMind:** project and paper links open, but code is labeled forthcoming.
- **FPDS:** no official repository was found.
- **Blueprint-Bench:** generation scripts exist; scoring and leaderboard code are
  not in the checked repository.
- **Raster-to-Vector:** the Torch7 implementation and integer-programming stage
  exist, but the README says the PyTorch port was not evaluated and raw training
  images are withheld.
- **DeepFloorplan:** source exists, but it targets Python 2.7/TensorFlow 1.10 and
  produces raster segmentation rather than editable vectors.
- **FloorNet and Floor-SP:** source exists, but both depend on legacy environments,
  external data/checkpoints, and integer-programming or shortest-path solvers.
- **HEAT:** source exists; evaluation discards crossing edges and unclosed loops,
  and the repository carries a GPL/non-commercial note.
- **RoomFormer, PolyRoom, and FRI-Net:** source exists, but reproduction needs
  external processed data/checkpoints, compiled operations, or MMDetection
  changes.
- **Raster-to-Graph:** source exists, but only axis-aligned walls are recognized;
  LIFULL images and annotations require separate approval/request.
- **Point-cloud CAD:** source implements IFC/SVG export, but hard-codes wall height
  at 2.0 m and thickness at 0.5 m; doors, windows, and stairs remain future work.
- **SLIBO-Net:** the paper says code is available, but the linked project returned
  404 at check time.
- **Floorplan Restoration, FloorplanMAE, and Sparse Views:** no official source
  repository was located.
- **GRAPS and RRU:** exact-name searches did not resolve either acronym to a
  verifiable primary floorplan paper; no citation was invented.
- **Featured review paper:** DOI, authors, venue, year, and references are
  verified. Publisher full text was blocked; no paper-specific repository was
  identified. Related author repositories are not treated as code for the review.

## Contributing

Suggestions for new resources, methodology improvements, and broken-link
corrections are welcome. Open an
[issue](https://github.com/adeerkhan/Awesome-Floorplan-Generation/issues) or submit
a [pull request](https://github.com/adeerkhan/Awesome-Floorplan-Generation/pulls).

Please provide the paper title, year, venue, task, representation, and primary
paper/project/code links. Do not infer a repository from a paper title, and do not
infer that a repository implements the paper from a README badge. Record the
commit or release you checked.

Research integrity: paper discovery used arXiv, OpenAlex, Semantic Scholar,
Crossref, and ordinary web search. Google Scholar was not scraped. Blank project
or repository cells mean no primary link was identified in the checked boundary,
not that none exists. This collection is research-only and is not an engineering
sign-off.
