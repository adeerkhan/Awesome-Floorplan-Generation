<h1 align="center">Awesome Floorplan Generation</h1>

<p align="center">
  A curated collection of research on floorplan generation, reconstruction, 3D buildings, accessibility, compliance, performance, and mesh generation.<br>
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
  - [Accessibility and Compliance](#accessibility-and-compliance)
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
Crossref. Project and repository links were checked; unreachable or blocked
links are noted. Source-inspected entries are marked in the Method column; a
repository link without that mark is a verified link, not a full reproduction
claim. Access limits—including abstract-only, metadata-only, preprint,
binary-only, weights-pending, repository-drift, and partial-release states—are
retained in the rows. Blank cells mean no usable primary link was retained in
the checked boundary; stale advertised links are described in Method. Each work
has one primary home; cross-section repeats are explicitly identified and are
not additional studies.

The retained literature is moving from unconstrained image synthesis toward
editable vector/graph/BIM representations, with boundaries, room programs,
graphs, language, energy, and accessibility supplied as explicit conditions.
LLM and agent systems increasingly emit JSON, code, or hypergraphs and call
deterministic solvers, evaluators, BIM tools, or verifiable rewards rather than
treating generated geometry as proof of validity. At the same time, “end-to-end,”
“vector,” “compliance,” and “3D” cover materially different primitives and
verification scopes: evaluation protocols remain incomparable, many performance
claims rely on surrogates or author-reported results, and disabled-user
validation is largely absent. Public artifacts are improving but still commonly
omit weights, exact paper-era code, proprietary-tool dependencies, datasets, or
complete model stages, so the collection supports evidence discovery and
reproducibility triage—not engineering sign-off or a cross-paper SOTA ranking.

### Procedural Generation

#### Rule-based Generation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 1976 | Environment and Planning B | Exhaustive rectangular topology and dimensioning | [Synthesis and Optimization of Small Rectangular Floor Plans](https://doi.org/10.1068/b030037) |  |  |
| 1980 | Environment and Planning B | Shape grammars | [Introduction to Shape and Shape Grammars](https://doi.org/10.1068/b070343) |  |  |
| 2010 | International Journal of Computer Games Technology | Squarified treemaps for semantic floorplans | [Automatic Real-Time Generation of Floor Plans Based on Squarified Treemaps Algorithm](https://doi.org/10.1155/2010/624817) | [OA paper](https://downloads.hindawi.com/journals/ijcgt/2010/624817.pdf) |  |
| 2015 | ACM Transactions on Graphics | CGA++ procedural architecture grammar | [Advanced Procedural Modeling of Architecture](https://doi.org/10.1145/2766956) |  |  |
| 2022 | Buildings | Rule enumeration for office-building typologies | [Algorithmic Generation of Building Typology for Office Building Design](https://doi.org/10.3390/buildings12070884) | [Publisher](https://www.mdpi.com/2075-5309/12/7/884) |  |
| 2024 | CVPR | Procedural room-adjacency graphs, constraint API, and simulated annealing for multi-room/multi-floor floorplans and furnished 3D; source checked, current branch evolved | [Infinigen Indoors: Photorealistic Indoor Scenes using Procedural Generation](https://doi.org/10.1109/CVPR52733.2024.02058) | [Project](https://infinigen.org) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=princeton-vl/infinigen)](https://github.com/princeton-vl/infinigen) |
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
| 2026 online (2027 issue) | Automation in Construction | Differentiable soft-split binary subdivision graphs + access hypergraphs for inverse design; binary-only plugin, Rhino 8/Windows/account required | [Inverse design of architectural floorplans with gradient-based optimization of binary subdivision graphs](https://doi.org/10.1016/j.autcon.2026.107322) | [Project](https://spatial-systems.io/inverse-design) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Spatial-Lab-Systems/SpatialGH_InverseDesign)](https://github.com/Spatial-Lab-Systems/SpatialGH_InverseDesign) |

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
| 2024 | CAADRIA | LLM-to-plan decoder with five interactive editing operations; advertised repository returned 404 | [ChatDesign: Bootstrapping Generative Floor Plan Design With Pre-trained Large Language Models](https://doi.org/10.52842/conf.caadria.2024.1.099) |  |  |
| 2025 | EMNLP | CARD cross-modal role agents with iterative generation/editing and RAG code auditing; no official repository found | [CARD: Cross-modal Agent Framework for Generative and Editable Residential Design](https://doi.org/10.18653/v1/2025.emnlp-main.473) | [ACL](https://aclanthology.org/2025.emnlp-main.473/) |  |
| 2025 | ACL | VQ-VAE tokenizer and autoregressive LLM with architect-preference RLHF; official repository returned 404, compliance/interpretability unresolved | [FloorPlan-LLaMa: Aligning Architects’ Feedback and Domain Knowledge in Architectural Floor Plan Generation](https://doi.org/10.18653/v1/2025.acl-long.331) | [ACL](https://aclanthology.org/2025.acl-long.331/) |  |
| 2025 | Automation in Construction | LLM-based customized floorplan framework; metadata/index keywords only, full text blocked | [LLM-based framework for automated and customized floor plan design](https://doi.org/10.1016/j.autcon.2025.106512) |  |  |
| 2025 | Computing in Civil Engineering 2024 | LLM code agent combining regulations, case hints, and chain-of-thought for configurable modular BIM; abstract only | [Towards More Stable and Flexible Configuration: Code Agent for Floorplan Generation in Modular Buildings](https://doi.org/10.1061/9780784486122.009) |  |  |
| 2025 | Chinese Control Conference | Knowledge-grounded LLM generation from RPLAN graphs and room/adjacency metrics; abstract only | [Knowledge-Enhanced Generative Method for Preliminary Residential Layout Design Using Large Language Models](https://doi.org/10.23919/ccc64809.2025.11178835) |  |  |
| 2025 | NeurIPS | Fine-tuned LLM text-to-C# Revit BIM code for modular buildings; source checked, proof-of-concept integration | [Text-to-Code Generation for Modular Building Layouts in Building Information Modeling](https://doi.org/10.52202/085713-2273) | [NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2025/hash/61a3e68eb9059ccacdde0bb84870b80e-Abstract-Conference.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=CI3LAB/Text2MBL)](https://github.com/CI3LAB/Text2MBL) |
| 2025 | arXiv | MedBuild AI: three-agent hospital programme, floorplan, and modular 3D generation; preprint, demo unreachable at check | [MedBuild AI: An Agent-Based Hybrid Intelligence Framework for Reshaping Agency in Healthcare Infrastructure Planning through Generative Design for Medical Architecture](https://arxiv.org/abs/2511.11587v3) | [Demo (unreachable)](https://intro-dot-medbuildai.uc.r.appspot.com/) |  |
| 2026 (preprint 2025) | International Conference on Transportation and Development | GPT-4o requirements-to-JSON plus Revit Python generation and clearance adjustment; supplementary scripts absent from arXiv source | [Text-to-Layout: A Generative Workflow for Drafting Architectural Floor Plans Using LLMs](https://doi.org/10.1061/9780784487013.017) | [arXiv](https://arxiv.org/abs/2509.00543v1) |  |
| 2026 (online 2025) | Information Fusion | Language-interactive iterative vector generation via conditional diffusion; metadata/index keywords only, full text blocked | [ChatAssistDesign: A language-interactive framework for iterative vector floorplan generation via conditional diffusion](https://doi.org/10.1016/j.inffus.2025.104091) |  |  |
| 2026 (preprint 2025) | Automation in Construction | Multi-agent multimodal human-AI sketch-to-3D-BIM pipeline; metadata/index keywords only, full text blocked | [Multi-agent human-AI collaborative framework for converting hand-drawn floor plans to 3D BIM](https://doi.org/10.1016/j.autcon.2026.106984) | [Preprint](https://doi.org/10.2139/ssrn.5731489) |  |
| 2026 (online 2025; preprint 2024) | Journal of Computing in Civil Engineering | Four-agent text-to-native BIM via Vectorworks APIs and Solibri checking; source checked, early-stage components only and not comprehensive code compliance | [Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework](https://doi.org/10.1061/JCCEE5.CPENG-6386) | [Publisher](https://ascelibrary.org/doi/10.1061/JCCEE5.CPENG-6386) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=dcy0577/Text2BIM)](https://github.com/dcy0577/Text2BIM) |
| 2026 | Findings of ACL | SFT + GRPO/RLVR JSON plans with geometric rewards; source checked; accessibility/egress/daylight/structure/local codes excluded | [Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards](https://doi.org/10.18653/v1/2026.findings-acl.1326) | [ACL](https://aclanthology.org/2026.findings-acl.1326/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ludolara/floor-plan-rlvr)](https://github.com/ludolara/floor-plan-rlvr) |
| 2026 | arXiv | HypergraphFormer: Qwen3-LoRA access-graph→BSP-hypergraph generation with deterministic edits; preprint, source checked, autonomous LLM tool-calling not implemented | [HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation](https://arxiv.org/abs/2605.18932v2) | [Models](https://huggingface.co/NikitaKlimenko/HypergraphFormer) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=hsalehipour/HypergraphFormer)](https://github.com/hsalehipour/HypergraphFormer) |
| 2026 | Discover Artificial Intelligence | Evaluation-gated multiagent SVG plans with legal RAG and deterministic dimensional checks; source checked, setbacks/FAR/egress/stairs/parking/ventilation not checked and experiment/Z3 scripts absent | [An evaluation guided multiagent framework for generating floor plans that comply with municipal building regulations](https://doi.org/10.1007/s44163-026-02481-9) | [Publisher](https://link.springer.com/article/10.1007/s44163-026-02481-9) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=mihiraryaa/LayoutGen)](https://github.com/mihiraryaa/LayoutGen) |
| 2026 | KTCP | Seven LLM agents plus mixed-integer programming and infeasibility backtracking; abstract only | [Automatic Residential Floorplan Generation Combining LLM Multi-Agent Pipeline and Mixed-Integer Programming](https://doi.org/10.5626/ktcp.2026.32.9.405) | [DBpia](http://www.dbpia.co.kr/Journal/ArticleDetail/NODE12989385) |  |
| 2026 online (2027 issue) | Automation in Construction | BIMgent multimodal GUI-agent floorplan/text-to-BIM in Vectorworks; source checked from workshop precursor, journal full text/final benchmark not verified | [Generating Building Information Models via computer-use agents](https://doi.org/10.1016/j.autcon.2026.107302) | [Project](https://tumcms.github.io/BIMgent.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ZihanDDD/BIMgent)](https://github.com/ZihanDDD/BIMgent) |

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
| 2024 | IEEE Access | HouseGanDi hybrid GAN + reduced-step diffusion for raster RPLAN generation; metadata/abstract only | [HouseGanDi: A Hybrid Approach to Strike a Balance of Sampling Time and Diversity in Floorplan Generation](https://doi.org/10.1109/ACCESS.2024.3451406) |  |  |
| 2024 | Automation in Construction | Two-stage conditional DDPM for room layouts followed by walls/windows/doors; metadata/abstract only | [Residential floor plans: Multi-conditional automatic generation using diffusion models](https://doi.org/10.1016/j.autcon.2024.105374) | [Demo](http://project.shuailulab.com/residential-floor-plan.html) |  |
| 2025 | Journal of Building Engineering | Resource-efficient multi-module GAN stack for 1024×1024 plans with resource/carbon and contextual evaluation; abstract only, full-text routes blocked | [Low-resource GAN-stack for high-resolution floor plan generation with enhanced evaluation and contextual validation](https://doi.org/10.1016/j.jobe.2025.114211) | [Institutional record](https://pure.au.dk/portal/en/publications/09310455-7c70-4eff-8cf4-ee214587bc68) |  |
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
| 2024 | SIGGRAPH Asia Posters | Transformer diffusion over exterior-wall coordinates and room corners; two-page poster, metadata/abstract only | [Boundary Conditioned Floor Layout Generation with Diffusion Model](https://doi.org/10.1145/3681756.3697884) |  |  |
| 2025 | AAAI | GSDiff: geometry-enhanced structural graph generation | [GSDiff: Synthesizing Vector Floorplans via Geometry-Enhanced Structural Graph Generation](https://doi.org/10.1609/aaai.v39i16.33904) |  |  |
| 2025 | IEEE TVCG | Vector-only conditional diffusion with NodeDiff, AdjacencyDiff, and PartitioningDiff; source checked, external data/weights and alignment post-stage | [Eliminating Rasterization: Direct Vector Floor Plan Generation With DiffPlanner](https://doi.org/10.1109/TVCG.2025.3559682) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=shidong-wang/DiffPlanner)](https://github.com/shidong-wang/DiffPlanner) |
| 2025 | ACM Multimedia | Patch division + ViT labeling for direct vector floorplans without geometric post-processing; code planned but not released | [FloorplanSBS: Synthesizing Vector Floorplans by Patch-Based Floorplan Segmentation](https://doi.org/10.1145/3746027.3754556) | [Author PDF](https://wutomwu.github.io/publications/2025-FloorplanSBS/paper.pdf) |  |
| 2025 | eCAADe | VGAE edge prediction + room-class GNN conditioned on exterior walls and entrance | [Automatic Floor Plan Generation System Using Graph Neural Networks with Building Exterior Constraints and Room Attribute Information](https://doi.org/10.52842/conf.ecaade.2025.1.201) | [Preprint](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_272.pdf) |  |
| 2025 | arXiv | FloorplanMAE: masked autoencoder completion from partial plans | [FloorplanMAE: A Self-Supervised Framework for Complete Floorplan Generation from Partial Inputs](https://arxiv.org/abs/2506.08363v2) |  |  |
| 2025 | arXiv | Unit Region Encoding: shared geometry-aware representation | [Unit Region Encoding: A Unified and Compact Geometry-Aware Representation for Floorplan Applications](https://arxiv.org/abs/2501.11097v1) |  |  |
| 2026 | CVPR | CG-Floor centroid heatmap + VQ codebook + diffusion Transformer for large-scale irregular plans; source checked, weights pending | [CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html) | [Project](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=franklhj/CG-Floor)](https://github.com/franklhj/CG-Floor) |
| 2026 | Computer Graphics Forum | Autoregressive box initialization + alternating learned semantics/geometry refinement | [Floorplan Generation by Alternating Geometry and Semantics Optimization](https://doi.org/10.1111/cgf.70370) | [Author PDF](https://wutomwu.github.io/publications/2026-FloorplanGSO/paper.pdf) |  |
| 2026 | IEEE TVCG | Single-model vector diffusion with multi-condition masking and GATransformer; source checked, external data/weights and post-processing | [Directly From Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation](https://doi.org/10.1109/TVCG.2026.3665422) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=shidong-wang/CE2EPlan)](https://github.com/shidong-wang/CE2EPlan) |
| 2026 | Pacific Graphics | Joint Gaussian node diffusion + categorical edge diffusion for corner-wall graphs; Eurographics record verified despite Crossref 404 | [GeoTopoDiff: Hybrid Diffusion for Geometry-Topology Coupled Vector Floorplan Generation](https://doi.org/10.2312/pg.20261061) | [Publisher record](https://diglib.eg.org/handle/10.2312/pg20261061) |  |
| 2026 | IEEE Access | Single-stage Graph Beta Diffusion with Manhattan alignment and a compact model; abstract only, earlier 2025 poster merged | [Single-Stage Graph-Based Floorplan Generation](https://doi.org/10.1109/ACCESS.2026.3712766) |  |  |

### Neural-3D Generation

#### Floorplan-to-3D

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2021 | CVPR | Plan2Scene: vectorization, CAD placement, and texture propagation; source checked | [Plan2Scene: Converting Floorplans to 3D Scenes](https://doi.org/10.1109/CVPR46437.2021.01059) | [Project](https://3dlg-hcvc.github.io/plan2scene) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=3dlg-hcvc/plan2scene)](https://github.com/3dlg-hcvc/plan2scene) |
| 2023 | ICCV | CC3D: layout-conditioned 3D GAN and implicit field; source checked | [CC3D: Layout-Conditioned Generation of Compositional 3D Scenes](https://doi.org/10.1109/ICCV51070.2023.00659) | [Project](https://sherwinbahmani.github.io/cc3d) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=sherwinbahmani/cc3d)](https://github.com/sherwinbahmani/cc3d) |
| 2024 | Automation in Construction | Vitruvio: sketch-conditioned building-mass CVA; source checked, no interior plan | [Vitruvio: Conditional Variational Autoencoder to Generate Building Meshes via Single Perspective Sketches](https://doi.org/10.1016/j.autcon.2024.105498) | [Project](https://cdinstitute.github.io/Vitruvio) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=CDInstitute/Vitruvio)](https://github.com/CDInstitute/Vitruvio) |
| 2024 | ICML | LLM coarse layout + layout-guided compositional 3D Gaussians; public repository is a project site, code/weights application-gated | [GALA3D: Towards Text-to-3D Complex Scene Generation via Layout-guided Generative Gaussian Splatting](https://proceedings.mlr.press/v235/zhou24p.html) | [Project](https://gala3d.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=VDIGPKU/GALA3D)](https://github.com/VDIGPKU/GALA3D) |
| 2024 | arXiv | MaGRITTe: partial image + top-view + text to panorama, layout-conditioned depth, and NeRF; preprint, no official repository found | [MaGRITTe: Manipulative and Generative 3D Realization from Image, Topview and Text](https://arxiv.org/abs/2404.00345v2) | [Project](https://hara012.github.io/MaGRITTe-project) |  |
| 2025 | ICCV | HouseCrafter: floorplan-conditioned multi-view RGB-D and TSDF fusion; source checked, external checkpoints | [HouseCrafter: Lifting Floorplans to 3D Scenes with 2D Diffusion Models](https://doi.org/10.1109/ICCV51701.2025.02641) | [CVF](https://openaccess.thecvf.com/content/ICCV2025/html/Chen_HouseCrafter_Lifting_Floorplans_to_3D_Scenes_with_2D_Diffusion_Models_ICCV_2025_paper.html); [fallback](https://hieu1999210.github.io/housecrafter) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=neu-vi/houseCrafter)](https://github.com/neu-vi/houseCrafter) |
| 2026 | arXiv | PlanCraft: sketch/graph-to-DDPM plan, verified vectorization, agent-built walls/openings, and collision-aware furnishing; preprint, no official repository found | [PlanCraft: Sketch, Refine, and Furnish for Architect-Inspired Progressive 3D Residential Scene Generation](https://arxiv.org/abs/2607.23491v3) |  |  |
| 2026 | CVPR | MANSION LLM plus constrained-growth multi-floor building/floorplan generation with vertical-core alignment; code source checked, embodied-simulation scope | [MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks](https://arxiv.org/abs/2603.11554v1) | [Project](https://agibotgeneral.github.io/mansion-site/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=AgibotGeneral/MANSION)](https://github.com/AgibotGeneral/MANSION) |

#### Scene Graph and Object Layout

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2021 | ICCV | Graph-to-3D: GCN and VAE over object scene graphs; source checked, adjacent scope | [Graph-to-3D: End-to-End Generation and Manipulation of 3D Scenes Using Semantic Graphs](https://doi.org/10.1109/ICCV48922.2021.01604) | [Project](https://he-dhamo.github.io/Graphto3D) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=he-dhamo/graphto3d)](https://github.com/he-dhamo/graphto3d) |
| 2022 | NeurIPS | ProcTHOR: procedural floorplan and interactive house generation; source checked | [ProcTHOR: Large-Scale Embodied AI Using Procedural Generation](https://arxiv.org/abs/2206.06994v1) | [Project](https://procthor.allenai.org/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=allenai/procTHOR)](https://github.com/allenai/procTHOR) |
| 2024 | CVPR | DiffuScene: object-attribute diffusion plus CAD retrieval; source checked | [DiffuScene: Denoising Diffusion Models for Generative Indoor Scene Synthesis](https://doi.org/10.1109/CVPR52733.2024.01938) | [Project](https://tangjiapeng.github.io/projects/DiffuScene/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=tangjiapeng/DiffuScene)](https://github.com/tangjiapeng/DiffuScene) |
| 2024 | ECCV | EchoScene: graph-conditioned layout and shape diffusion; source checked | [EchoScene: Indoor Scene Generation via Information Echo over Scene Graph Diffusion](https://arxiv.org/abs/2405.00915v2) | [Project](https://sites.google.com/view/echoscene) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ymxlzgy/echoscene)](https://github.com/ymxlzgy/echoscene) |
| 2024 | CVPR | CityDreamer: unbounded city layout and neural fields; source checked, urban context | [CityDreamer: Compositional Generative Model of Unbounded 3D Cities](https://arxiv.org/abs/2309.00610v3) | [Project](https://haozhexie.com/project/city-dreamer) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=hzxie/CityDreamer)](https://github.com/hzxie/CityDreamer) |
| 2025 | arXiv | Layout2Scene: 3D-box/text-conditioned geometry and appearance diffusion with TSDF/Blender refinement; preprint, source checked, external weights and GPU stack | [Layout2Scene: 3D Semantic Layout Guided Scene Generation via Geometry and Appearance Diffusion Priors](https://arxiv.org/abs/2501.02519v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Minglin-Chen/Layout2Scene)](https://github.com/Minglin-Chen/Layout2Scene) |
| 2025 | CVPR | VLM tree search over hierarchical room/object layouts followed by Blender asset assembly; source checked, repository drift and external APIs/assets | [Global-Local Tree Search in VLMs for 3D Indoor Scene Generation](https://doi.org/10.1109/CVPR52734.2025.00839) | [CVF](https://openaccess.thecvf.com/content/CVPR2025/html/Deng_Global-Local_Tree_Search_in_VLMs_for_3D_Indoor_Scene_Generation_CVPR_2025_paper.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=dw-dengwei/TreeSearchGen)](https://github.com/dw-dengwei/TreeSearchGen) |

#### Mesh-native Generation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2023 | ICCV | Text2Room: image/depth/inpainting and mesh fusion; source checked, no explicit floorplan | [Text2Room: Extracting Textured 3D Meshes from 2D Text-to-Image Models](https://arxiv.org/abs/2303.11989v2) | [Project](https://lukashoel.github.io/text-to-room) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=lukasHoel/text2room)](https://github.com/lukasHoel/text2room) |
| 2024 | CVPR | MeshGPT: autoregressive triangle-token generation; source checked, not text-conditioned | [MeshGPT: Generating Triangle Meshes with Decoder-Only Transformers](https://arxiv.org/abs/2311.15475v1) | [Project](https://nihalsid.github.io/mesh-gpt) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=audi/MeshGPT)](https://github.com/audi/MeshGPT) |
| 2025 | 3DV | Ctrl-Room: text-to-layout, panorama, and mesh reconstruction; source checked, training TODO | [Ctrl-Room: Controllable Text-to-3D Room Meshes Generation with Layout Constraints](https://arxiv.org/abs/2310.03602v5) | [Project](https://fangchuan.github.io/ctrl-room.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=fangchuan/Ctrl-Room)](https://github.com/fangchuan/Ctrl-Room) |
| 2025 | ICCV | MeshPad sketch-conditioned triangle-sequence addition/deletion and interactive OBJ editing; source checked, generic mesh with no direct floorplan condition verified, external checkpoints/submodules and non-commercial license | [MeshPad: Interactive Sketch-Conditioned Artist-Reminiscent Mesh Generation and Editing](https://doi.org/10.1109/ICCV51701.2025.01506) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=DerKleineLi/meshpad-release)](https://github.com/DerKleineLi/meshpad-release) |
| 2025 | ICML | FreeMesh coordinate-merging/BPE mesh tokenizers; partial source checked, generic mesh with no direct floorplan condition verified, model training/inference absent | [FreeMesh: Boosting Mesh Generation with Coordinates Merging](https://proceedings.mlr.press/v267/liu25bz.html) | [arXiv](https://arxiv.org/abs/2505.13573) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=freemesh2025/FreeMesh)](https://github.com/freemesh2025/FreeMesh) |
| 2026 | Computer Graphics Forum | CADrawer graph-encoded 3D sketches to autoregressive CAD programs with execution feedback; source checked, generic CAD with no direct floorplan condition verified, research-script defects and hard-coded paths | [CADrawer: Autoregressive CAD Generation from 3D Sketches](https://doi.org/10.1111/cgf.70352) | [Author PDF](https://liyb2002.github.io/yuanboli_files/EG26_CADrawer.pdf) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Liyb2002/CADrawer_2025)](https://github.com/Liyb2002/CADrawer_2025) |

#### Language-to-3D

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2024 | ECCV | AnyHome: LLM floorplan plus structured textured house; source checked, partial release | [AnyHome: Open-Vocabulary Generation of Structured and Textured 3D Homes](https://arxiv.org/abs/2312.06644v3) | [Project](https://ivl.cs.brown.edu/research/anyhome) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=FreddieRao/anyhome_github)](https://github.com/FreddieRao/anyhome_github) |
| 2024 | CVPR | Holodeck: LLM floorplan, asset retrieval, solver, and procedural scene; source checked | [Holodeck: Language Guided Generation of 3D Embodied AI Environments](https://arxiv.org/abs/2312.09067v2) | [Project](https://yueyang1996.github.io/holodeck/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=allenai/Holodeck)](https://github.com/allenai/Holodeck) |
| 2024 | ICML | SceneCraft: LLM agent writes Blender Python; no official repository linked | [SceneCraft: An LLM Agent for Synthesizing 3D Scenes as Blender Code](https://arxiv.org/abs/2403.01248v1) | [PMLR](https://proceedings.mlr.press/v235/hu24g.html) |  |
| 2025 | 3DV | 3D-GPT: multi-agent procedural modeling; source checked, partial release | [3D-GPT: Procedural 3D Modeling with Large Language Models](https://arxiv.org/abs/2310.12945v2) | [Project](https://chuny1.github.io/3DGPT/3dgpt.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Chuny1/3DGPT)](https://github.com/Chuny1/3DGPT) |
| 2026 | CVPR | WorldGen LLM procedural blockout + navmesh/image-conditioned 3D decomposition; adjacent outdoor/game-world scope, research-only and no public code | [WorldGen: From Text to Traversable and Interactive 3D Worlds](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html) | [Project](https://www.meta.com/blog/worldgen-3d-world-generation-reality-labs-generative-ai-research/) |  |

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
| 2024 (revised 2026) | arXiv | Multi-unit semantic segmentation + polygon refinement with Blender visualization; preprint, partial source checked, release lacks the 3D stage | [Recognizing and Reconstructing a Multi-Unit Floor Plan](https://arxiv.org/abs/2408.01526v2) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=LukasKratochvila/multi-unit-floorplan)](https://github.com/LukasKratochvila/multi-unit-floorplan) |
| 2024 | ASTI / DTIIC-PACT | SketchPLAN: sketch segmentation, vectorization, and Revit conversion; abstract only | [SketchPLAN: Recognition and Vectorization of Floorplan Sketches](https://doi.org/10.1007/978-3-031-59329-1_6) | [Publisher](https://link.springer.com/chapter/10.1007/978-3-031-59329-1_6) |  |
| 2026 | arXiv | FloorplanVLM Qwen2.5-VL raster-to-JSON with SFT + GRPO geometric alignment; preprint, official code/data/benchmark URLs not verified | [FloorplanVLM: A Vision-Language Model for Floorplan Vectorization](https://arxiv.org/abs/2602.06507v1) |  |  |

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
| 2025 | NeurIPS | SpatialLM point-cloud encoder + LLM structured scene scripts with wall/door/window/object serialization and plan/IFC compatibility; source checked | [SpatialLM: Training Large Language Models for Structured Indoor Modeling](https://doi.org/10.52202/085713-1504) | [Project](https://manycore-research.github.io/SpatialLM/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=manycore-research/SpatialLM)](https://github.com/manycore-research/SpatialLM) |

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
| 2024 | Applied Sciences | Sketch vectorization and wall-centerline extraction to BIM walls/floors/roofs with material/energy-cost analysis; sections read, no official repository found | [Developing a Framework for Data-Driven Generation of Building Information Modeling from Sketches: Enhancing Efficiency in Space Configuration and Building Performance Analysis](https://doi.org/10.3390/app14073013) | [Publisher PDF](https://mdpi-res.com/d_attachment/applsci/applsci-14-03013/article_deploy/applsci-14-03013.pdf) |  |
| 2024 | ISPRS Annals | LoD2BIM semi-manual floorplan/LoD2-to-IFC Blender workflow; no official repository located | [LoD2BIM: A New Workflow for reconstructing and converting LoD2 Model to Information-rich IFC Model for Existing Building](https://doi.org/10.5194/isprs-annals-x-4-w5-2024-325-2024) | [Publisher](https://isprs-annals.copernicus.org/articles/X-4-W5-2024/325/2024/) |  |
| 2025 online (FICTA 2024) | SIST | Binary contour hierarchy, door candidates, and statistical filtering to GeoJSON/Unity building reconstruction; accepted PDF sections read | [3D Reconstruction of Building Models Based on 2D Floor Plans Using Statistical Analysis](https://doi.org/10.1007/978-981-96-0143-1_3) | [Repository record](https://repository.londonmet.ac.uk/9296/) |  |
| 2025 | Buildings | Raster house-type recognition with CPN-Floor, scale recognition, vector reconstruction, and WebGL 3D; sections read, no official repository found | [Raster Image-Based House-Type Recognition and Three-Dimensional Reconstruction Technology](https://doi.org/10.3390/buildings15071178) | [Publisher PDF](https://mdpi-res.com/d_attachment/buildings/buildings-15-01178/article_deploy/buildings-15-01178.pdf) |  |
| 2026 | SASBE 2026 (accepted) | Semantic raster masks to directional walls, adaptive thickness, adjacency reasoning, openings, and editable IFC; accepted PDF sections read | [A Semantic-Aware Pipeline for Automated IFC Generation from Labeled Raster Floorplans](https://doi.org/10.17863/CAM.133604) | [Cambridge OA](https://www.repository.cam.ac.uk/handle/1810/407462) |  |
| 2026 | arXiv | Pano2BIM geometry-constrained VLM agent for floorplan + single 360° image to IFC4 LOD200; preprint, preliminary one-room evidence and no public code | [Pano2BIM: A Geometry-Constrained Vision-Language Agent for As-Built BIM Generation from a Floor Plan and a Single 360° Image](https://arxiv.org/abs/2611.00097v1) |  |  |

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
| 2025 | Real, multimodal; downloads unverified | Wikimedia-derived in-the-wild buildings | WAFFLE (18,556 plans) | [WAFFLE](https://doi.org/10.1109/WACV61041.2025.00152) | [Project](https://tau-vailab.github.io/WAFFLE/); [Repo](https://github.com/TAU-VAILab/WAFFLE) |
| 2026 | Derived, graph-rich; preprint | Residential, single-floor | ModRes (8,431 plans; upstream rights not re-audited) | [ModRes](https://arxiv.org/abs/2610.17178v1) | [Repo](https://github.com/emmashelley/ModRes) |

### 3D and Building Datasets

| Year | Type | Source | Dataset | Paper | Project |
|------|------|--------|---------|-------|---------|
| 2020 | Synthetic, photorealistic | Indoor buildings | Structured3D | [Structured3D](https://arxiv.org/abs/1908.00222) | [Project](https://structured3d-dataset.org/) |
| 2020 | Synthetic, furniture | 3D assets | 3D-FUTURE | [3D-FUTURE](https://arxiv.org/abs/2009.09633) | [Project](https://tianchi.aliyun.com/specials/promotion/alibaba-3d-future) |
| 2021 | Synthetic, furnished | Indoor rooms | 3D-FRONT | [3D-FRONT](https://arxiv.org/abs/2011.09127) | [Project](https://tianchi.aliyun.com/specials/promotion/alibaba-3d-scene-dataset) |
| 2022 | Synthetic, interactive | Houses | ProcTHOR | [ProcTHOR](https://arxiv.org/abs/2206.06994v1) | [Project](https://procthor.allenai.org/) |
| 2024 | Real, complex | Multi-apartment | MSD | [MSD](https://arxiv.org/abs/2407.10121v3) | [Kaggle](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings) |
| 2026 | Synthetic, multi-floor; CC BY 4.0 | Embodied-AI buildings | MansionWorld (1,000 buildings, 2–10 floors) | [MANSION](https://arxiv.org/abs/2603.11554v1) | [Dataset](https://huggingface.co/datasets/superbigsaw/MansionWorld) |

Intentional cross-section duplicate: MansionWorld is the dataset contribution of
MANSION, whose method row is in Floorplan-to-3D. It is not a new unique work.

## Evaluation and Benchmarks

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2024 | arXiv | DStruct2Design: numerical self/prompt consistency and graph metrics; source checked | [DStruct2Design](https://arxiv.org/abs/2407.15723v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=plstory/DS2D)](https://github.com/plstory/DS2D) |
| 2025 | ACM Multimedia | MRED-14: multimodal residential energy dataset and generator | [MRED-14](https://doi.org/10.1145/3746027.3754949) | [ACM](https://dl.acm.org/doi/10.1145/3746027.3754949) |  |
| 2025 | Buildings | RFP-A: room count, graph, quadrant, and per-room IoU evaluation | [Comprehensive Dedicated Metrics for Floor Plan Generation](https://doi.org/10.3390/buildings15101674) | [Publisher](https://www.mdpi.com/2075-5309/15/10/1674) |  |
| 2025 | arXiv | Blueprint-Bench: photo-to-plan benchmark for LLMs, image models, agents, and humans; generation repo checked, scoring absent | [Blueprint-Bench](https://arxiv.org/abs/2509.25229v1) | [Leaderboard](https://andonlabs.com/evals/blueprint-bench) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=AndonLabs/Blueprint-Bench-generation)](https://github.com/AndonLabs/Blueprint-Bench-generation) |
| 2025 | ICCCBE | Replication of two point-cloud-to-floorplan methods on residential datasets | [Residential Floor Plan Reconstruction Benchmark](https://doi.org/10.1007/978-3-031-87364-5_34) | [DepositOnce](https://doi.org/10.14279/depositonce-23913) |  |
| 2025 (online 2024) | International Journal of Architectural Computing | Hybrid quantitative/qualitative evaluation of generated floorplans on MSD; abstract only, full text blocked | [Floor plan generation: The interplay among data, machine, and designer](https://doi.org/10.1177/14780771241290649) |  |  |
| 2026 | arXiv | RPLAN-SSI: space-syntax integration and distributional alignment | [Rethinking Floorplan Generation with Space Syntax](https://arxiv.org/abs/2602.22507v4) |  |  |
| 2026 | arXiv | AECV-Bench: 120-plan object counting plus 192 drawing-QA pairs; preprint, source checked, repository registry evolved beyond v1 | [AECV-Bench: Benchmarking Multimodal Models on Architectural and Engineering Drawings Understanding](https://arxiv.org/abs/2601.04819v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=AECFoundry/AECV-Bench)](https://github.com/AECFoundry/AECV-Bench) |
| 2026 | arXiv | floorcheck calibrated per-sample acceptance ladder against built baselines; preprint, source checked, private solver/RPLAN withheld and tests not run | [Where Generated Floor Plans Stop: Calibrated Sample-Level Checks Against a Built Baseline](https://arxiv.org/abs/2611.00063v2) | [Zenodo](https://doi.org/10.5281/zenodo.23129970) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=yiliangs/floorcheck)](https://github.com/yiliangs/floorcheck) |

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
| 2026 (preprint 2025) | CVPR Findings | GreenPlanner energy/function feasibility data, EnergyPlus-trained evaluator, and feedback-guided flow generation; code/data pending | [GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework](https://doi.org/10.1109/CVPRF71909.2026.00825) | [arXiv](https://arxiv.org/abs/2512.00406v1) |  |
| 2026 online (CDAC 2024) | AI for Architecture (CDAC 2024) | LoRA diffusion generation + pix2pixHD daylight surrogate evaluated with sDA; full HTML read, no official code/data/weights | [Performance Prediction of AI-Generated Architectural Layout Design: Using Daylight Performance of Residential Floorplans as an Example](https://doi.org/10.1007/978-981-95-0974-4_4) | [Publisher](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_4) |  |

### Accessibility and Compliance

Accessibility and compliance evidence is not equivalent to code approval. These
entries distinguish constrained generation, standards frameworks, and
navigation aids; jurisdiction, checked provisions, and disabled-user validation
remain explicit limits. RLVR and LayoutGen remain in LLM-based Generation; their
primary rows identify the accessibility or compliance provisions they omit or
do not check.

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2025 | Journal of Computing in Civil Engineering | Transformer constrained diffusion for vector plans with geometric/topological and accessibility constraints; abstract only, jurisdiction/rules unverified | [An Attention-Based Constrained Diffusion Model for Accessible Floor Plan Generation](https://doi.org/10.1061/JCCEE5.CPENG-6456) |  |  |
| 2025 | CSCE Annual Conference 2024, Volume 3 | BIM/generative-design framework integrating Universal Design, Accessible Design, and barrier-free guidance for age-in-place houses; abstract only | [A Framework to Integrate Universal Design Standards and Generative Design for Designing Age-in-Place Houses at the Conceptual Stage](https://doi.org/10.1007/978-3-031-97697-1_6) | [Publisher](https://link.springer.com/chapter/10.1007/978-3-031-97697-1_6) |  |
| 2025 | IEEE BigData | Floorplan2Guide: LLM-derived navigation graphs and BLV instructions with ArUco checkpoints; contextual to generation, no BLV participant study or dynamic obstacle avoidance | [Floorplan2Guide: LLM-Guided Floorplan Parsing for BLV Indoor Navigation](https://doi.org/10.1109/BigData66926.2025.11401868) | [arXiv](https://arxiv.org/abs/2512.12177v1) |  |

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
| 2024 | Journal of Building Engineering | STREAMER EDC vs SDaC: evolutionary placement + optimization for many-room vector/IFC layouts; PDF sections read, data on request | [Automated building layout generation: Implementation and comparison of STREAMER Early Design Configurator and SDaC Layout Designer](https://doi.org/10.1016/j.jobe.2024.110163) | [KIT PDF](https://publikationen.bibliothek.kit.edu/1000172447/156108465) |  |
| 2025 | Applied Intelligence | P-PLAN: public-space floorplans and edge-aware GNNs | [Complex Layout Generation for Large-Scale Floor Plans](https://doi.org/10.1007/s10489-025-06311-w) | [Publisher](https://link.springer.com/article/10.1007/s10489-025-06311-w) |  |
| 2025 | ICCBEI | GCN over voxel graphs for multi-story office spatial-use classes in a fixed volume; PDF sections read, office-only and no code/data | [Multi-Story Floor Plan Generation from Building Volumetric Design Using Graph Neural Network](https://doi.org/10.29007/7sdt) | [Publisher](https://easychair.org/publications/paper/C78B) |  |
| 2026 | Engineering Archive (engrXiv preprint) | MinoSketch site-specific multi-story houses with geodata, Bayesian room programs, hierarchical Expert Iteration, and IFC export; proprietary code/models | [Site-Specific Architectural Design of Multi-Story Residential Buildings with Hierarchical Expert Iteration](https://doi.org/10.31224/8444) | [Minonexus](https://minonexus.com) |  |
| 2026 | Buildings | Boundary/area-conditioned diffusion for university research-building plans with layered DXF output; PDF sections read, no public code/data/weights and near-distribution test set | [Exploration of Early-Stage Floor Plan Design for University Research Buildings Based on a Conditional Diffusion Model](https://doi.org/10.3390/buildings16122348) | [Publisher PDF](https://mdpi-res.com/d_attachment/buildings/buildings-16-02348/article_deploy/buildings-16-02348.pdf) |  |

## Surveys and Reviews

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2022 | Automation in Construction | Review of floorplan-generation paradigms and applications; full text blocked here | [Automated Floorplan Generation in Architectural Design: A Review of Methods and Applications](https://doi.org/10.1016/j.autcon.2022.104385) | [OA record](https://escholarship.org/uc/item/42d0s4v3) |  |
| 2024 | SN Computer Science | Review of procedural and deep generative house-floorplan methods; full text closed | [From Algorithms to Architecture: Computational Methods for House Floorplan Generation](https://doi.org/10.1007/s42979-024-02907-0) |  |  |
| 2024 | Journal of Building Engineering | Review trajectory from generative design to deep generative models and optimization; accepted PDF, abstract/floorplan-application sections read | [Trajectory of building and structural design automation from generative design towards the integration of deep generative models and optimization: A review](https://doi.org/10.1016/j.jobe.2024.110972) | [Cambridge OA](https://www.repository.cam.ac.uk/handle/1810/374945) |  |
| 2025 | Automation in Construction | **Featured paper:** review of generative AI for architectural design automation; metadata and references verified, full text blocked | [Generative AI Approaches for Architectural Design Automation](https://doi.org/10.1016/j.autcon.2025.106506) | [Author publications](https://adeerkhan.github.io/) |  |
| 2025 | Computational Visual Media | Review of floorplan, scene, building, and site layout generation; full HTML read | [Computer-Aided Layout Generation for Building Design: A Review](https://doi.org/10.26599/cvm.2025.9450484) | [arXiv](https://arxiv.org/abs/2504.09694v1) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=jcliu0428/awesome-building-layout-generation)](https://github.com/jcliu0428/awesome-building-layout-generation) |
| 2025 | npj Clean Energy | Review of AI methods for high-performance floorplans; full HTML read | [A Review of Artificial Intelligence Methodologies in Computational Automated Generation of High Performance Floorplans](https://doi.org/10.1038/s44406-025-00002-8) | [Article](https://www.nature.com/articles/s44406-025-00002-8) |  |
| 2025 | Journal of Asian Architecture and Building Engineering | Review of data-driven and knowledge-driven spatial layouts; online 2025, print 2026 | [Generative Design for Architectural Spatial Layouts: A Review of Technical Approaches](https://doi.org/10.1080/13467581.2025.2512235) |  |  |
| 2025 (online 2024) | Frontiers of Architectural Research | Six-step review of GANs, diffusion, 3D and foundation models, including plan generation; arXiv sections checked | [Generative AI models for different steps in architectural design: A literature review](https://doi.org/10.1016/j.foar.2024.10.001) | [arXiv](https://arxiv.org/abs/2404.01335v2) |  |
| 2025 | Automation in Construction | PRISMA review of models, tasks, data and evaluation across 161 architectural-design papers; abstract/sections checked | [Generative AI in architectural design: Application, data, and evaluation methods](https://doi.org/10.1016/j.autcon.2025.106174) | [Publisher](https://www.sciencedirect.com/science/article/abs/pii/S0926580525002146) |  |
| 2025 | Automation in Construction | Data-centric ML taxonomy across image, spatial, topology and 3D representations; abstract/tables checked | [Machine learning for generative architectural design: Advancements, opportunities, and challenges](https://doi.org/10.1016/j.autcon.2025.106129) | [Publisher](https://www.sciencedirect.com/science/article/pii/S0926580525001694) |  |
| 2025 (online 2024) | Progress in Engineering Science | State-of-the-art review of 179 studies across site, interior/floorplan and exterior design; abstract/sections checked | [Generative artificial intelligence (AI) in built environment design and planning – A state-of-the-art review](https://doi.org/10.1016/j.pes.2024.100040) | [Publisher](https://www.sciencedirect.com/science/article/pii/S2950425224000409) |  |
| 2025 | Buildings | PRISMA review of 153 performance-driven building-design studies, including floorplan scale and reproducibility; PDF extracted, abstract/corpus/floorplan-scale sections read | [Performance-Driven Generative Design in Buildings: A Systematic Review](https://doi.org/10.3390/buildings15244556) | [Article](https://www.mdpi.com/2075-5309/15/24/4556) |  |
| 2025 | Architecture | PRISMA review of 42 studies assessing output editability and CAD/BIM workflow readiness; PDF extracted, abstract/method/workflow-readiness sections read | [Shaping Architecture with Generative Artificial Intelligence: Deep Learning Models in Architectural Design Workflow](https://doi.org/10.3390/architecture5040094) | [Article](https://www.mdpi.com/2673-8945/5/4/94) |  |
| 2026 | Buildings | Scoping review of 58 studies on LLMs, diffusion, spatial layout, BIM coupling and human-AI workflows; PDF extracted, abstract/method/synthesis sections read | [Generative AI in Architectural Conceptual Design: A Structured Scoping Review of LLMs, Text-to-Image Diffusion Models, Spatial Layout Generation, BIM-AI Coupling, and Human-AI Workflows](https://doi.org/10.3390/buildings16142882) | [Article](https://www.mdpi.com/2075-5309/16/14/2882) |  |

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
- **DiffPlanner (`f5ea9160`) and CE2EPlan (`774e6709`):** vector
  conditioning/diffusion source is present, but both releases require external
  data/weights and run alignment or other post-processing.
- **CG-Floor (`78fc5b36`):** training, inference, preprocessing, and 3D scripts
  are present; pretrained checkpoints were still pending and no license file was
  found.
- **Inverse design (`dd16d370`):** the official plugin archive contains
  binaries/dependencies rather than C# source; it requires Rhino 8 on Windows and
  Spatial account activation.
- **SpatialLM (`8913c44d`):** model loading and structured
  wall/door/window/object serialization are implemented; external
  CUDA/Pointcept/Sonata dependencies and mixed component licenses remain.
- **Text2BIM (`b71b83d0`):** agent, code-generation, IFC, and Solibri-checking
  paths are implemented; it requires Windows, Vectorworks, and Solibri licenses
  and covers early-stage components only.
- **RLVR (`cf985784`):** verifiable rewards and vLLM JSON generation are
  implemented; RPLAN is request-only, no root license was visible, and
  accessibility/egress/daylight/structure/local-code rewards are absent.
- **LayoutGen (`ff4d01c9`):** the evaluation gate and deterministic
  dimensional/legal-rule checks are implemented; quantitative experiment scripts
  and the Z3 baseline are absent, and mock mode exists.
- **HypergraphFormer (`91634282`):** Qwen/LoRA generation and deterministic
  edit primitives are implemented; the checked CLI is not an autonomous LLM
  tool-calling policy, external C#/Mono/vLLM dependencies remain, and the code
  license is unresolved.
- **Text2MBL (`f0f68247`):** the Revit C# module/unit/room hierarchy and
  text/code tooling are present; this is a proof-of-concept requiring Revit, with
  no compliance checker.
- **BIMgent (`efe978f6`):** floorplan interpretation, hierarchical planning,
  and GUI-action execution are implemented; external model weights/APIs and
  Vectorworks are required, and the final journal benchmark was not verified.
- **MANSION (`f5126948`):** multi-floor topology, vertical-core handling, wall
  generation, and dataset artifacts are present; AI2-THOR, external assets, API
  credentials, and a patch archive remain dependencies.
- **Infinigen Indoors (`53033dd5`):** graph/constraint/simulated-annealing
  floorplan source is present, but the current branch has evolved substantially
  since CVPR 2024; versioned branches are recommended.
- **Multi-unit floorplan (`1d95680d`):** TensorFlow segmentation and polygon
  post-processing are present; no Blender, mesh exporter, or 3D reconstruction
  module was found.
- **GALA3D (`d629e824`):** the public repository is a project site;
  code/weights require an application and carry an academic-only restriction.
- **Layout2Scene (`bd7da6ed`):** geometry, appearance, TSDF extraction,
  Blender refinement, and benchmark scripts are present; reproduction needs
  Blender, submodules, CUDA, and 8.64 GB of external weights.
- **TreeSearchGen (`ee963008`):** the layout/Blender/GLB pipeline exists, but
  the repository has drifted to a 2026 extension, contains an author-machine
  path, needs external APIs/assets, and has a wrong arXiv link in its README.
- **MeshPad (`c27ca976`):** addition/deletion training and the interactive
  editor are implemented; three checkpoints and submodules are external, and the
  license is non-commercial.
- **CADrawer (`d6438fa5`):** autoregressive search, CAD execution, and STL
  conversion exist; hard-coded paths, a ten-item generation cap, and identical
  train/validation graph lists limit reproduction.
- **FreeMesh (`52353edd`):** tokenizer, serialization, metric, and
  post-processing code exists, but autoregressive model training/inference does
  not; the second same-name repository is only a placeholder.
- **WAFFLE (`8373f394`):** collection code is present, but advertised
  SharePoint dataset/checkpoint downloads returned empty bodies; completeness
  and downloadability remain unverified.
- **ModRes (`f1c5dc3a`):** MIT-declared utilities and a sample accessibility
  graph were inspected; the recursive tree was truncated and upstream ResPlan
  redistribution terms were not re-audited.
- **floorcheck (`b2c7a884`):** the MIT checker and Zenodo archive were verified;
  RPLAN-derived documents and the proprietary solver are withheld, and the
  reported tests were not run here.
- **AECV-Bench (`e6f93644`):** benchmark runners and sampled labels match the
  paper; external provider APIs are required and the current model registry has
  evolved beyond the v1 paper.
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
or repository cells mean no usable primary link was retained in the checked
boundary; stale advertised links are described in Method. This collection is
research-only and is not an engineering sign-off.
