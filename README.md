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
    - [Plan/Sketch-to-3D](#plansketch-to-3d)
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
has one primary home; cross-section repeats are not additional studies. `arXiv`
in the Venue column denotes a preprint unless a later publication is listed.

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
| 2022 | NeurIPS | Procedural AI2-THOR house specifications and interactive simulator scenes; source checked, not neural mesh/BIM generation | [ProcTHOR: Large-Scale Embodied AI Using Procedural Generation](https://arxiv.org/abs/2206.06994v1) | [Project](https://procthor.allenai.org/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=allenai/procTHOR)](https://github.com/allenai/procTHOR) |
| 2024 | CVPR | Procedural room-adjacency graphs, constraint API, and simulated annealing for multi-room/multi-floor floorplans and furnished 3D; source checked; current main has drifted—use `indoors-stable`/`indoors-initial` for paper-era reproduction | [Infinigen Indoors: Photorealistic Indoor Scenes using Procedural Generation](https://doi.org/10.1109/CVPR52733.2024.02058) | [Project](https://infinigen.org) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=princeton-vl/infinigen)](https://github.com/princeton-vl/infinigen) |
| 2025 | AI EDAM | G-Drawer uses dual-graph orthogonal drawing/flow networks to construct minimum-bend rectangular, orthogonal, or irregular plans; paper-linked GitHub currently returns 404 | [Automated generation of floor plans with minimum bends](https://doi.org/10.1017/S0890060424000179) | [Publisher](https://www.cambridge.org/core/journals/ai-edam/article/automated-generation-of-floor-plans-with-minimum-bends/214D14B8D2D263DE4B2D5C97103165F0) |  |
| 2026 | Computers & Graphics | Graph-rule housing layout generation; full text blocked | [Automated Generation of Housing Layouts Using Graph-Rules](https://doi.org/10.1016/j.cag.2025.104506) | [Publisher](https://www.sciencedirect.com/science/article/pii/S0097849325003474) |  |
| 2026 | arXiv | DPLAN graph prototype for door and non-adjacency constraints | [DPLAN: Minimal Connectivity to Floorplan Generation](https://arxiv.org/abs/2606.21159v1) |  |  |

Cross-section note: “Synthesis and Optimization of Small Rectangular Floor Plans”
is one work listed under both Rule-based and Optimization-based Generation. The
community-layout reinforcement-learning paper and P-PLAN are also cross-listed
under Commercial and Large-scale Layouts; these repeats are not additional studies.

#### Optimization-based Generation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 1976 | Environment and Planning B | Linear and nonlinear optimization of rectangular plans | [Synthesis and Optimization of Small Rectangular Floor Plans](https://doi.org/10.1068/b030037) |  |  |
| 2010 | ACM Transactions on Graphics | Bayesian program synthesis plus Metropolis stochastic optimization | [Computer-Generated Residential Building Layouts](https://doi.org/10.1145/1882261.1866203) | [Project](https://vladlen.info/publications/computer-generated-residential-building-layouts/) |  |
| 2020 | Automation in Construction | Network-flow formulation and repeated linear optimization | [Automated Generation of Dimensioned Rectangular Floorplans](https://doi.org/10.1016/j.autcon.2020.103149) |  |  |
| 2024 | Knowledge and Information Systems | Deep reinforcement learning for community layouts; online 2024, issue 2025 | [Deep Reinforcement Learning for Community Architectural Layout Generation](https://doi.org/10.1007/s10115-024-02291-4) |  |  |
| 2024 | Pacific Graphics | Differentiable Voronoi sites/cells optimize free-form room shapes under area, wall, and connectivity losses; source checked, official Rust code, no training data | [Free-form Floor Plan Design using Differentiable Voronoi Diagram](https://doi.org/10.2312/pg.20241296) | [Project](https://cgenglab.github.io/en/publication/pg24_floorplan) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=nobuyuki83/floor_plan)](https://github.com/nobuyuki83/floor_plan) |
| 2024 | Journal of Computational Design and Engineering | PPO over a laser-wall space-layout MDP in SpaceLayoutGym; source checked, official simulator released, training code withheld | [Reimagining space layout design through deep reinforcement learning](https://doi.org/10.1093/jcde/qwae025) | [Project](https://dbt.arch.ethz.ch/publication/reimagining-space-layout-design-through-deep-reinforcement-learning) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=RezaKakooee/space_layout_gym)](https://github.com/RezaKakooee/space_layout_gym) |
| 2025 | Applied Intelligence | Multi-scale edge-aware GNN and P-PLAN benchmark | [Complex Layout Generation for Large-Scale Floor Plans via Deep Edge-Aware GNNs](https://doi.org/10.1007/s10489-025-06311-w) | [Publisher](https://link.springer.com/article/10.1007/s10489-025-06311-w) |  |
| 2025 | arXiv | Dynamic laser-wall planning with on/off-light transformations; source checked, extends the 2024 SpaceLayoutGym work; training code withheld | [Illuminating Spaces: Deep Reinforcement Learning and Laser-Wall Partitioning for Architectural Layout Generation](https://arxiv.org/abs/2502.04407v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=RezaKakooee/space_layout_gym)](https://github.com/RezaKakooee/space_layout_gym) |
| 2026 | Cluster Computing | Hybrid vector-latent GA optimization to raster DiT synthesis; partial source checked, official companion code is partial, weights/training/data/core GA withheld, CC BY-NC | [Integrating Plan-VAE, genetic algorithm, and diffusion transformers for automated layout optimization and synthesis](https://doi.org/10.1007/s10586-026-06428-8) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=huyenvothibich029-arch/vae-ga-dit-floorplan)](https://github.com/huyenvothibich029-arch/vae-ga-dit-floorplan) |
| 2026 online (2027 issue) | Automation in Construction | Differentiable soft-split optimization of binary-subdivision/access hypergraphs; binary-only Grasshopper plugin, Rhino 8/Windows/Spatial account required, no public source or license | [Inverse design of architectural floorplans with gradient-based optimization of binary subdivision graphs](https://doi.org/10.1016/j.autcon.2026.107322) | [Project](https://spatial-systems.io/inverse-design) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Spatial-Lab-Systems/SpatialGH_InverseDesign)](https://github.com/Spatial-Lab-Systems/SpatialGH_InverseDesign) |

#### LLM-based Generation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2023 | ACL | Tell2Design: T5 over instruction-conditioned room-box sequences; source checked; no root license file, README run path/license link stale, `T5` scripts contain hard-coded author paths, dataset CC BY-NC 4.0 | [Tell2Design: A Dataset for Language-Guided Floor Plan Generation](https://doi.org/10.18653/v1/2023.acl-long.820) | [ACL](https://aclanthology.org/2023.acl-long.820/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=LengSicong/Tell2Design)](https://github.com/LengSicong/Tell2Design) |
| 2024 | arXiv | ChatHouseDiffusion: LLM-to-JSON plus masked diffusion and local editing; source checked | [ChatHouseDiffusion: Prompt-Guided Generation and Editing of Floor Plans](https://arxiv.org/abs/2410.11908v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ChatHouseDiffusion/chathousediffusion)](https://github.com/ChatHouseDiffusion/chathousediffusion) |
| 2024 | arXiv | DStruct2Design: Llama3/LoRA over JSON floorplan structures; source checked | [DStruct2Design: Data and Benchmarks for Data Structure Driven Generative Floor Plan Design](https://arxiv.org/abs/2407.15723v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=plstory/DS2D)](https://github.com/plstory/DS2D) |
| 2025 | eCAADe | FPDS: autoregressive next-room prediction; no official repository found | [FloorPlan-DeepSeek: A Multimodal Approach to Floorplan Generation Using Vector-Based Next Room Prediction](https://arxiv.org/abs/2506.21562v2) |  |  |
| 2026 | CVPR | HouseMind: room-instance tokenization for understanding, generation, and editing; code forthcoming | [Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans](https://arxiv.org/abs/2603.11640v1) | [Project](https://housemind.github.io/) |  |
| 2026 | AAAI | HouseTune: LLM chain-of-thought initialization plus diffusion refinement | [HouseTune: Two-Stage Floorplan Generation with LLM Assistance](https://doi.org/10.1609/aaai.v40i16.38417) |  |  |
| 2026 | arXiv | RenoLayout: renovation plus furniture layout with CPT-SFT-RL; no repository found | [RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design](https://arxiv.org/abs/2610.21366v1) |  |  |
| 2026 | arXiv | FML: structured floorplan markup language and autoregressive transformer | [Unified Vector Floorplan Generation via Markup Representation](https://arxiv.org/abs/2604.04859v1) | [Project](https://mapooon.github.io/FMLPage) |  |
| 2026 | ECCV | HomeWorld: whole-home LLM floorplans plus furnished 3D scenes; source checked at `f27ac177`—floorplan/furniture/object scripts and public checkpoint/data, but no root license/lockfile; Blender/SAM3D/Qwen/API stages remain external | [HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes](https://doi.org/10.1007/978-3-032-37335-9_3); [arXiv](https://arxiv.org/abs/2606.06390v1) | [Project](https://kairos-homeworld.github.io/); [Model](https://huggingface.co/Wenbo-huggingface/HomeWorld-FloorPlan-Gen); [Floorplan data](https://huggingface.co/datasets/Wenbo-huggingface/HomeWorld-Floorplan); [Scene data](https://huggingface.co/datasets/Kairos-HomeWorld/HomeWorld-Data) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Kairos-HomeWorld/HomeWorld)](https://github.com/Kairos-HomeWorld/HomeWorld) |
| 2024 | CAADRIA | LLM-to-plan decoder with five interactive editing operations; advertised repository returned 404 | [ChatDesign: Bootstrapping Generative Floor Plan Design With Pre-trained Large Language Models](https://doi.org/10.52842/conf.caadria.2024.1.099) |  |  |
| 2025 | EMNLP | CARD cross-modal role agents with iterative generation/editing and RAG code auditing; no official repository found | [CARD: Cross-modal Agent Framework for Generative and Editable Residential Design](https://doi.org/10.18653/v1/2025.emnlp-main.473) | [ACL](https://aclanthology.org/2025.emnlp-main.473/) |  |
| 2025 | ACL | VQ-VAE tokenizer and autoregressive LLM with architect-preference RLHF; official repository returned 404, compliance/interpretability unresolved | [FloorPlan-LLaMa: Aligning Architects’ Feedback and Domain Knowledge in Architectural Floor Plan Generation](https://doi.org/10.18653/v1/2025.acl-long.331) | [ACL](https://aclanthology.org/2025.acl-long.331/) |  |
| 2025 | Automation in Construction | LLM-based customized floorplan framework; metadata/index keywords only, full text blocked | [LLM-based framework for automated and customized floor plan design](https://doi.org/10.1016/j.autcon.2025.106512) |  |  |
| 2025 | Computing in Civil Engineering 2024 | LLM code agent combining regulations, case hints, and chain-of-thought for configurable modular BIM; abstract only | [Towards More Stable and Flexible Configuration: Code Agent for Floorplan Generation in Modular Buildings](https://doi.org/10.1061/9780784486122.009) |  |  |
| 2025 | Chinese Control Conference | Knowledge-grounded LLM generation from RPLAN graphs and room/adjacency metrics; abstract only | [Knowledge-Enhanced Generative Method for Preliminary Residential Layout Design Using Large Language Models](https://doi.org/10.23919/ccc64809.2025.11178835) |  |  |
| 2025 | NeurIPS | Fine-tuned LLM text-to-C# Revit BIM code for modular buildings; source checked, proof-of-concept integration | [Text-to-Code Generation for Modular Building Layouts in Building Information Modeling](https://doi.org/10.52202/085713-2273) | [NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2025/hash/61a3e68eb9059ccacdde0bb84870b80e-Abstract-Conference.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=CI3LAB/Text2MBL)](https://github.com/CI3LAB/Text2MBL) |
| 2025 | arXiv | MedBuild AI: three-agent hospital programme, floorplan, and modular 3D generation; preprint, demo unreachable at check | [MedBuild AI: An Agent-Based Hybrid Intelligence Framework for Reshaping Agency in Healthcare Infrastructure Planning through Generative Design for Medical Architecture](https://arxiv.org/abs/2511.11587v3) | [Demo (unreachable)](https://intro-dot-medbuildai.uc.r.appspot.com/) |  |
| 2026 (preprint 2025) | International Conference on Transportation and Development | GPT-4o requirements-to-JSON plus Revit Python generation and clearance adjustment; supplementary scripts absent from arXiv source | [Text-to-Layout: A Generative Workflow for Drafting Architectural Floor Plans Using LLMs](https://doi.org/10.1061/9780784487013.017) | [arXiv](https://arxiv.org/abs/2509.00543v1) |  |
| 2026 (online 2025) | Information Fusion | Language-interactive iterative vector generation via conditional diffusion; publisher-linked official implementation with LLM state/relationship memory and ConDiffPlan; non-commercial GPLv3, external RPLAN/MSD and weights, stale README paths | [ChatAssistDesign: A language-interactive framework for iterative vector floorplan generation via conditional diffusion](https://doi.org/10.1016/j.inffus.2025.104091) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=l1060230026/layout)](https://github.com/l1060230026/layout) |
| 2026 (preprint 2025) | Automation in Construction | Multi-agent multimodal human-AI sketch-to-3D-BIM pipeline; preprint full text read, no official code located, GPT-5 plus RevitPythonShell | [Multi-agent human-AI collaborative framework for converting hand-drawn floor plans to 3D BIM](https://doi.org/10.1016/j.autcon.2026.106984) | [arXiv](https://arxiv.org/abs/2510.20838v1); [Preprint](https://doi.org/10.2139/ssrn.5731489) |  |
| 2026 (online 2025; preprint 2024) | Journal of Computing in Civil Engineering | Four-agent text-to-native BIM via Vectorworks APIs and Solibri checking; source checked, early-stage components only and not comprehensive code compliance | [Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework](https://doi.org/10.1061/JCCEE5.CPENG-6386) | [Publisher](https://ascelibrary.org/doi/10.1061/JCCEE5.CPENG-6386) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=dcy0577/Text2BIM)](https://github.com/dcy0577/Text2BIM) |
| 2026 | Findings of ACL | SFT + GRPO/RLVR JSON plans with geometric rewards; source checked; accessibility/egress/daylight/structure/local codes excluded | [Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards](https://doi.org/10.18653/v1/2026.findings-acl.1326) | [ACL](https://aclanthology.org/2026.findings-acl.1326/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ludolara/floor-plan-rlvr)](https://github.com/ludolara/floor-plan-rlvr) |
| 2026 | arXiv | HypergraphFormer: Qwen3-LoRA access-graph→BSP-hypergraph generation with deterministic edits; preprint, source checked, autonomous LLM tool-calling not implemented | [HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation](https://arxiv.org/abs/2605.18932v2) | [Models](https://huggingface.co/NikitaKlimenko/HypergraphFormer) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=hsalehipour/HypergraphFormer)](https://github.com/hsalehipour/HypergraphFormer) |
| 2026 | Discover Artificial Intelligence | Evaluation-gated multiagent SVG plans with legal RAG and deterministic dimensional checks; source checked, setbacks/FAR/egress/stairs/parking/ventilation not checked and experiment/Z3 scripts absent | [An evaluation guided multiagent framework for generating floor plans that comply with municipal building regulations](https://doi.org/10.1007/s44163-026-02481-9) | [Publisher](https://link.springer.com/article/10.1007/s44163-026-02481-9) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=mihiraryaa/LayoutGen)](https://github.com/mihiraryaa/LayoutGen) |
| 2026 | KTCP | Seven LLM agents plus mixed-integer programming and infeasibility backtracking; abstract only | [Automatic Residential Floorplan Generation Combining LLM Multi-Agent Pipeline and Mixed-Integer Programming](https://doi.org/10.5626/ktcp.2026.32.9.405) | [DBpia](http://www.dbpia.co.kr/Journal/ArticleDetail/NODE12989385) |  |
| 2026 online (2027 issue) | Automation in Construction | BIMgent multimodal GUI-agent floorplan/text-to-BIM in Vectorworks; source checked; GPL-3.0, Windows/Vectorworks/API/weight dependencies; quickstart clone URL stale—use public `ZihanDDD/BIMgent`; journal full text/final benchmark not verified | [Generating Building Information Models via computer-use agents](https://doi.org/10.1016/j.autcon.2026.107302) | [Project](https://tumcms.github.io/BIMgent.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ZihanDDD/BIMgent)](https://github.com/ZihanDDD/BIMgent) |
| 2025 | arXiv | MCP tools plus guarded dynamic IfcOpenShell code generation for native IFC query/create/edit; source checked, paper-era repository is superseded by a code-generation-focused successor | [MCP4IFC: IFC-Based Building Design Using Large Language Models](https://arxiv.org/abs/2511.05533v1) | [Project](https://show2instruct.github.io/mcp4ifc/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Show2Instruct/ifc-bonsai-mcp)](https://github.com/Show2Instruct/ifc-bonsai-mcp) |
| 2025 | CAADRIA | Specialized LLM agents, Chatchain, vector knowledge base, and Revit-to-IFC refactoring for early-stage BIM co-design; no official code located and no regulatory/compliance layer | [Archi-Agents: Approximating the architectural design process with collaborative specialized multi-agent system LLM and building information modeling](https://doi.org/10.52842/conf.caadria.2025.3.141) |  |  |
| 2025 | Automation in Construction | AutoGen-Revit coordinator for non-expert space reasoning, element creation, clash detection, view saving, and procedural logs; final abstract/metadata only, workflow details from the AHFE 2024 precursor, final full text blocked, no official code located | [AI BIM coordinator for non-expert interaction in building design using LLM-driven multi-agent systems](https://doi.org/10.1016/j.autcon.2025.106563) |  |  |

Category note: TLC-Plan is listed in Vectorized Representation. LayoutGPT,
I-Design, and LLplace are listed in Scene Graph and Object Layout as
furniture/object-layout work, not architectural floorplan generation.

### Neural-2D Generation

#### Rasterized Representation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2017 | ICDAR | LSTM over sequenced architect actions | [Floor Plan Generation and Auto Completion Based on Recurrent Neural Networks](https://doi.org/10.1109/ICDAR.2017.272) |  |  |
| 2020 | ECCV | House-GAN: relational GAN over room masks from a bubble diagram, followed by axis-aligned box extraction; hybrid raster-mask/vector-box output; source checked, GPLv3 research-only terms | [House-GAN: Relational Generative Adversarial Networks for Graph-Constrained House Layout Generation](https://arxiv.org/abs/2003.06988v1) | [Project](https://ennauata.github.io/housegan/page.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ennauata/housegan)](https://github.com/ennauata/housegan) |
| 2021 | CVPR | House-GAN++: iterative mask-conditioned refinement; default train/test scripts import the base generator, so paper-faithful `models_improved.py` needs manual wiring; pretrained checkpoint included, RPLAN preprocessing external, GPLv3 research-only terms | [House-GAN++: Generative Adversarial Layout Refinement Networks](https://arxiv.org/abs/2103.02574v1) | [Project](https://ennauata.github.io/houseganpp/page.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ennauata/houseganpp)](https://github.com/ennauata/houseganpp) |
| 2023 | CVPR | GTGAN: graph Transformer GAN for masks, boxes, and roofs | [Graph Transformer GANs for Graph-Constrained House Generation](https://arxiv.org/abs/2303.08225v1) | [Zenodo](https://zenodo.org/records/8337009) |  |
| 2024 | Journal of Building Engineering | FloorDiffusion: conditional raster generation with parameter-efficient fine-tuning and inpainting | [FloorDiffusion: Diffusion Model-Based Conditional Floorplan Image Generation Method](https://doi.org/10.1016/j.jobe.2024.110320) |  |  |
| 2024 | IEEE Access | HouseGanDi hybrid GAN + reduced-step diffusion for raster RPLAN generation; metadata/abstract only | [HouseGanDi: A Hybrid Approach to Strike a Balance of Sampling Time and Diversity in Floorplan Generation](https://doi.org/10.1109/ACCESS.2024.3451406) |  |  |
| 2024 | Automation in Construction | Two-stage conditional DDPM for room layouts followed by walls/windows/doors; metadata/abstract only | [Residential floor plans: Multi-conditional automatic generation using diffusion models](https://doi.org/10.1016/j.autcon.2024.105374) | [Demo](http://project.shuailulab.com/residential-floor-plan.html) |  |
| 2024 | EC3 | Augmented DGMG generates a heterogeneous layout graph, then Hetero-HouseGAN++ renders room masks; source checked, official research code, hard-coded paths and bundled checkpoints | [Interactive AI for Generative Housing Design Based on Graph Neural Networks and Deep Generative Models](https://doi.org/10.35490/EC3.2024.188) | [Publisher](https://ec-3.org/publications/conference/paper/?id=EC32024_188) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=jlhofland/housing-design)](https://github.com/jlhofland/housing-design) |
| 2025 | Journal of Building Engineering | Resource-efficient multi-module GAN stack for 1024×1024 plans with resource/carbon and contextual evaluation; abstract only, full-text routes blocked | [Low-resource GAN-stack for high-resolution floor plan generation with enhanced evaluation and contextual validation](https://doi.org/10.1016/j.jobe.2025.114211) | [Institutional record](https://pure.au.dk/portal/en/publications/09310455-7c70-4eff-8cf4-ee214587bc68) |  |
| 2025 | Automation in Construction | Text2FloorEdit combines RL-Net layout generation and WD-Net window/door/wall generation; source checked, author-associated two-stage raster diffusion code, external weights, attribution provenance needs review | [Automated residential layout generation and editing using natural language and images](https://doi.org/10.1016/j.autcon.2025.106133) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=zengpengyu-student/Residential_Floorplan_Diffusion)](https://github.com/zengpengyu-student/Residential_Floorplan_Diffusion) |
| 2025 | Automation in Construction | Latent Transformer diffusion generates 512×512 multi-occupancy plans from room/global constraints plus an accessibility checker; no official code located, checker scope is not code approval | [Generating accessible multi-occupancy floor plans with fine-grained control using a diffusion model](https://doi.org/10.1016/j.autcon.2025.106332) | [NSF PAR](https://par.nsf.gov/biblio/10686621) |  |
| 2026 | ESANN | Boundary-constrained diffusion with a diversity score | [Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity](https://arxiv.org/abs/2602.01949v1) |  |  |
| 2026 | CVPR | CG-Floor: graph/text-conditioned centroid heatmap plus VQ codebook and latent/pixel diffusion for large-scale irregular raster floorplans; optional 3D conversion; source checked, weights pending | [CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html) | [Project](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=franklhj/CG-Floor)](https://github.com/franklhj/CG-Floor) |
| 2026 | Automation in Construction | TextPLAN uses QLoRA-structured prompts, composable attention, and boundary-aware inpainting for irregular raster plans; partial source checked, official repo currently contains documentation/preprocessing only, not the advertised core model code | [Text-conditioned irregular floorplan generation via composable inpainting diffusion](https://doi.org/10.1016/j.autcon.2026.107037) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=HangZhangZ/TextPLAN)](https://github.com/HangZhangZ/TextPLAN) |
| 2026 | Advanced Engineering Informatics | FreeLayout uses dual-mode SDXL-class diffusion, Dynamic Masking Partial Input, and grounded ControlNet for partial text/graph/sketch guidance; data on request, no code located | [FreeLayout: Free range multi-modal input to free form floorplan generation](https://doi.org/10.1016/j.aei.2026.105110) |  |  |

Cross-section note: TextPLAN appears only in this section. DeepLayout and
Graph2Plan are listed in Vectorized Representation because their final output is
vector geometry; CG-Floor is listed here because its primary output is latent/pixel.

#### Vectorized Representation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2019 | ACM Transactions on Graphics | Two-stage CNN predicts rooms/walls, then rule-based vector refinement produces the final vector plan; removed the wrong Housegan-data-reader link, which is only RPLAN-to-House-GAN++ preprocessing | [Data-Driven Interior Plan Generation for Residential Buildings](https://doi.org/10.1145/3355089.3356556) | [DeepLayout](http://staff.ustc.edu.cn/~fuxm/projects/DeepLayout/index.html) |  |
| 2020 | ACM Transactions on Graphics | Graph2Plan: retrieval plus GNN/CNN produces a raster prior and refined room boxes; MATLAB alignment produces the final vector plan; source checked, no root license | [Graph2Plan: Learning Floorplan Generation from Layout Graphs](https://arxiv.org/abs/2004.13204v1) | [Project](https://vcc.tech/research/2020/Graph2Plan) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=HanHan55/Graph2plan)](https://github.com/HanHan55/Graph2plan) |
| 2021 | ICCV | Autoregressive Transformer over constraint graphs | [Generative Layout Modeling Using Constraint Graphs](https://doi.org/10.1109/ICCV48922.2021.00662) |  |  |
| 2022 | Automation in Construction | FloorplanGAN: vector generator plus differentiable raster discriminator; training source available, pretrained testing and metric evaluation marked Coming soon, requirements freeze contains machine-local paths | [FloorplanGAN: Vector Residential Floorplan Adversarial Generation](https://doi.org/10.1016/j.autcon.2022.104470) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=luozn15/FloorplanGAN)](https://github.com/luozn15/FloorplanGAN) |
| 2022 | ACM Transactions on Graphics | WallPlan: window prediction plus progressive wall-graph generation; full dataset withheld, small test data included, trained weights external, license unresolved | [WallPlan: Synthesizing Floorplans by Learning to Generate Wall Graphs](https://doi.org/10.1145/3528223.3530135) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=cgjiahui/WallPlan)](https://github.com/cgjiahui/WallPlan) |
| 2022 | ECCV | Graph-constrained autoregressive draft plus panoptic refinement | [End-to-End Graph-Constrained Vectorized Floorplan Generation with Panoptic Refinement](https://arxiv.org/abs/2207.13268v1) |  |  |
| 2023 | CVPR | HouseDiffusion: direct vector polygonal-loop diffusion with discrete/continuous denoising; source present but explicitly unclean, data/model external, non-commercial GPL terms | [HouseDiffusion: Vector Floorplan Generation via a Diffusion Model with Discrete and Continuous Denoising](https://arxiv.org/abs/2211.13287v1) | [Project](https://aminshabani.github.io/housediffusion) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=aminshabani/house_diffusion)](https://github.com/aminshabani/house_diffusion) |
| 2024 | ACM Multimedia | Cons2Plan: conditional vector diffusion from graphs and boundaries | [Cons2Plan: Vector Floorplan Generation from Various Conditions](https://doi.org/10.1145/3664647.3680681) |  |  |
| 2024 | SIGGRAPH Asia Posters | Transformer diffusion over exterior-wall coordinates and room corners; two-page poster, metadata/abstract only | [Boundary Conditioned Floor Layout Generation with Diffusion Model](https://doi.org/10.1145/3681756.3697884) |  |  |
| 2024 | CVPR | MaskPLAN completes arbitrary partial room type/location/adjacency/size/region attributes with a graph-structured dynamic masked autoencoder; source checked, official TensorFlow code and external checkpoints | [MaskPLAN: Masked Generative Layout Planning from Partial Input](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=HangZhangZ/MaskPLAN)](https://github.com/HangZhangZ/MaskPLAN) |
| 2024 | arXiv | SE-VGAE learns disentangled latent graph generators with edge-augmented Transformers and style decoders; source checked, official code/data, non-commercial license, preprint | [SE-VGAE: Unsupervised Disentangled Representation Learning for Interpretable Architectural Layout Design Graph Generation](https://arxiv.org/abs/2406.17418v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=JanineCHEN/SE-VGAE)](https://github.com/JanineCHEN/SE-VGAE) |
| 2025 | AAAI | GSDiff: geometry-enhanced structural graph generation | [GSDiff: Synthesizing Vector Floorplans via Geometry-Enhanced Structural Graph Generation](https://doi.org/10.1609/aaai.v39i16.33904) |  |  |
| 2025 | IEEE TVCG | DiffPlanner: three vector diffusion stages; external data/weights and no dependency manifest/license; official pipeline still runs alignment post-processing | [Eliminating Rasterization: Direct Vector Floor Plan Generation with DiffPlanner](https://doi.org/10.1109/TVCG.2025.3559682) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=shidong-wang/DiffPlanner)](https://github.com/shidong-wang/DiffPlanner) |
| 2025 | ACM Multimedia | Patch division + ViT labeling for direct vector floorplans without geometric post-processing; code planned but not released | [FloorplanSBS: Synthesizing Vector Floorplans by Patch-Based Floorplan Segmentation](https://doi.org/10.1145/3746027.3754556) | [Author PDF](https://wutomwu.github.io/publications/2025-FloorplanSBS/paper.pdf) |  |
| 2025 | eCAADe | VGAE edge prediction + room-class GNN conditioned on exterior walls and entrance | [Automatic Floor Plan Generation System Using Graph Neural Networks with Building Exterior Constraints and Room Attribute Information](https://doi.org/10.52842/conf.ecaade.2025.1.201) | [Preprint](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_272.pdf) |  |
| 2025 | arXiv | FloorplanMAE: masked autoencoder completion from partial plans | [FloorplanMAE: A Self-Supervised Framework for Complete Floorplan Generation from Partial Inputs](https://arxiv.org/abs/2506.08363v2) |  |  |
| 2025 | arXiv | Unit Region Encoding: shared geometry-aware representation | [Unit Region Encoding: A Unified and Compact Geometry-Aware Representation for Floorplan Applications](https://arxiv.org/abs/2501.11097v1) |  |  |
| 2026 | Computer Graphics Forum / Eurographics | TLC-Plan: two-level VQ-VAE CodeTree plus autoregressive vector polygon generation; code/checkpoints/data present, but checked entrypoint has constructor/checkpoint mismatches; non-commercial GPLv3 with misattributed license notice | [TLC-Plan: A Two-Level Codebook Based Network for End-to-End Vector Floorplan Generation](https://doi.org/10.1111/cgf.70360) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=rosolose/TLC-PLAN)](https://github.com/rosolose/TLC-PLAN) |
| 2026 | IEEE TVCG | CE2EPlan: single vector-room-tensor diffusion with multi-condition masking; external data/weights and no dependency manifest/license; inference still aligns boxes and adds doors/windows by rules | [Directly From Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation](https://doi.org/10.1109/TVCG.2026.3665422) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=shidong-wang/CE2EPlan)](https://github.com/shidong-wang/CE2EPlan) |
| 2026 | Computer Graphics Forum | Autoregressive box initialization + alternating learned semantics/geometry refinement | [Floorplan Generation by Alternating Geometry and Semantics Optimization](https://doi.org/10.1111/cgf.70370) | [Author PDF](https://wutomwu.github.io/publications/2026-FloorplanGSO/paper.pdf) |  |
| 2026 | Pacific Graphics | Joint Gaussian node diffusion + categorical edge diffusion for corner-wall graphs; Eurographics record verified despite Crossref 404 | [GeoTopoDiff: Hybrid Diffusion for Geometry-Topology Coupled Vector Floorplan Generation](https://doi.org/10.2312/pg.20261061) | [Publisher record](https://diglib.eg.org/handle/10.2312/pg20261061) |  |
| 2026 | IEEE Access | Single-stage Graph Beta Diffusion with Manhattan alignment and a compact model; abstract only, earlier 2025 poster merged | [Single-Stage Graph-Based Floorplan Generation](https://doi.org/10.1109/ACCESS.2026.3712766) |  |  |

### Neural-3D Generation

#### Plan/Sketch-to-3D

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2021 | CVPR | Plan2Scene: vectorization, CAD placement, and texture propagation; source checked | [Plan2Scene: Converting Floorplans to 3D Scenes](https://doi.org/10.1109/CVPR46437.2021.01059) | [Project](https://3dlg-hcvc.github.io/plan2scene) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=3dlg-hcvc/plan2scene)](https://github.com/3dlg-hcvc/plan2scene) |
| 2023 | ICCV | CC3D: layout-conditioned density/color implicit field with optional MRC extraction; source checked, not native textured mesh/BIM; no root license, inherited/mixed terms unresolved | [CC3D: Layout-Conditioned Generation of Compositional 3D Scenes](https://doi.org/10.1109/ICCV51070.2023.00659) | [Project](https://sherwinbahmani.github.io/cc3d) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=sherwinbahmani/cc3d)](https://github.com/sherwinbahmani/cc3d) |
| 2024 | Automation in Construction | Vitruvio: perspective sketch to building-mass mesh; source checked, no interior plan; legacy stack and data/weights request-gated; bundled mesh-fusion component has separate non-commercial terms | [Vitruvio: Conditional Variational Autoencoder to Generate Building Meshes via Single Perspective Sketches](https://doi.org/10.1016/j.autcon.2024.105498) | [Project](https://cdinstitute.github.io/Vitruvio) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=CDInstitute/Vitruvio)](https://github.com/CDInstitute/Vitruvio) |
| 2024 | arXiv | MaGRITTe: partial image + top-view + text to panorama, layout-conditioned depth, and NeRF; preprint, no official repository found | [MaGRITTe: Manipulative and Generative 3D Realization from Image, Topview and Text](https://arxiv.org/abs/2404.00345v2) | [Project](https://hara012.github.io/MaGRITTe-project) |  |
| 2024 | arXiv | Prim2Room: 2D layout and 3D primitive retrieval to room mesh with adaptive viewpoint selection and non-rigid depth registration; no official repository found | [Prim2Room: Layout-Controllable Room Mesh Generation from Primitives](https://arxiv.org/abs/2409.05380v1) |  |  |
| 2025 | ICCV | HouseCrafter: floorplan-conditioned multi-view RGB-D and Open3D TSDF mesh fusion; source checked, external checkpoints and author-machine defaults | [HouseCrafter: Lifting Floorplans to 3D Scenes with 2D Diffusion Models](https://doi.org/10.1109/ICCV51701.2025.02641) | [Project](https://neu-3dvi.github.io/houseCrafter/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=neu-vi/houseCrafter)](https://github.com/neu-vi/houseCrafter) |
| 2025 | ICCV | Top2Pano: top-down/floorplan to occupancy and coarse color/depth panorama with ControlNet refinement; source checked, panorama/implicit occupancy, not editable mesh/IFC; no root license | [Top2Pano: Learning to Generate Indoor Panoramas from Top-Down View](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_Top2Pano_Learning_to_Generate_Indoor_Panoramas_from_Top-Down_View_ICCV_2025_paper.html) | [Project](https://top2pano.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=zhangzitong1312/top2pano)](https://github.com/zhangzitong1312/top2pano) |
| 2025 | SIGSPATIAL UrbanAI | GeoTexBuild: map footprint and height sketch to ControlNet height map, reconstructed geometry, and stylized OBJ; footprint/site-adjacent, no official repository found | [GeoTexBuild: 3D Building Model Generation from Map Footprints](https://doi.org/10.1145/3764926.3771944) |  |  |
| 2026 | arXiv | PlanCraft: sketch/graph-to-DDPM plan, verified vectorization, agent-built walls/openings, and collision-aware furnishing; preprint, no official repository found | [PlanCraft: Sketch, Refine, and Furnish for Architect-Inspired Progressive 3D Residential Scene Generation](https://arxiv.org/abs/2607.23491v3) |  |  |
| 2026 | ECCV | ShellMaker: floorplan PNG or Holodeck scaffold plus style text to constrained walls/openings/roof/materials and GLB; source checked, TRELLIS.2/24GB/APIs/external textures; MIT | [ShellMaker: Language-Guided Exterior Completion under Structural Constraints](https://arxiv.org/abs/2606.31680v1) | [Project](https://ruiqixu37.github.io/ShellMaker_web/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ruiqixu37/ShellMaker)](https://github.com/ruiqixu37/ShellMaker) |
| 2026 | arXiv | Rough facade sketch to ControlNet/LoRA enhancement, TRELLIS textured building mesh, and component retrieval/replacement; no official repository found, BIM integration is future work | [Retrieval-Augmented Sketch-Guided 3D Building Generation](https://arxiv.org/abs/2603.16612v1) |  |  |

Scope note: GeoTexBuild is footprint/site-adjacent; Top2Pano produces
panorama/occupancy, not editable mesh or IFC.

#### Scene Graph and Object Layout

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2021 | ICCV | Graph-to-3D: GCN and VAE over object scene graphs; source checked, adjacent scope | [Graph-to-3D: End-to-End Generation and Manipulation of 3D Scenes Using Semantic Graphs](https://doi.org/10.1109/ICCV48922.2021.01604) | [Project](https://he-dhamo.github.io/Graphto3D) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=he-dhamo/graphto3d)](https://github.com/he-dhamo/graphto3d) |
| 2023 | NeurIPS | LayoutGPT: retrieval-augmented LLM furniture/object layout; source checked, not architectural floorplan generation | [LayoutGPT: Compositional Visual Planning and Generation with Large Language Models](https://arxiv.org/abs/2305.15393v2) | [Project](https://layoutgpt.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=weixi-feng/LayoutGPT)](https://github.com/weixi-feng/LayoutGPT) |
| 2024 | CVPR | DiffuScene: object-attribute diffusion plus CAD retrieval; source checked | [DiffuScene: Denoising Diffusion Models for Generative Indoor Scene Synthesis](https://doi.org/10.1109/CVPR52733.2024.01938) | [Project](https://tangjiapeng.github.io/projects/DiffuScene/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=tangjiapeng/DiffuScene)](https://github.com/tangjiapeng/DiffuScene) |
| 2024 | ECCV | EchoScene: graph-conditioned layout and shape diffusion; source checked | [EchoScene: Indoor Scene Generation via Information Echo over Scene Graph Diffusion](https://arxiv.org/abs/2405.00915v2) | [Project](https://sites.google.com/view/echoscene) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ymxlzgy/echoscene)](https://github.com/ymxlzgy/echoscene) |
| 2024 | CVPR | CityDreamer: unbounded outdoor city layout and neural fields; source checked, outdoor/game-world adjacent only, no interior floorplan/BIM output; non-commercial | [CityDreamer: Compositional Generative Model of Unbounded 3D Cities](https://arxiv.org/abs/2309.00610v3) | [Project](https://haozhexie.com/project/city-dreamer) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=hzxie/CityDreamer)](https://github.com/hzxie/CityDreamer) |
| 2024 | ECCV Workshops | I-Design: multi-agent furniture/scene layout; source checked, not architectural floorplan generation; no license file | [I-Design: Personalized LLM Interior Designer](https://arxiv.org/abs/2404.02838v1) | [Project](https://atcelen.github.io/I-Design/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=atcelen/IDesign)](https://github.com/atcelen/IDesign) |
| 2024 | NeurIPS | SceneCraft: free-form 3D semantic layout and text to proxy maps, semantic/depth diffusion, and Nerfacto NeRF; source checked, external checkpoints/data, not mesh/IFC; distinct from the ICML 2024 Blender-code SceneCraft | [SceneCraft: Layout-Guided 3D Scene Generation](https://arxiv.org/abs/2410.09049v3) | [Project](https://orangesodahub.github.io/SceneCraft/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=OrangeSodahub/SceneCraft)](https://github.com/OrangeSodahub/SceneCraft) |
| 2025 | arXiv | Layout2Scene: 3D-box/text-conditioned geometry and appearance diffusion with TSDF/Blender refinement; preprint, source checked, external weights and GPU stack | [Layout2Scene: 3D Semantic Layout Guided Scene Generation via Geometry and Appearance Diffusion Priors](https://arxiv.org/abs/2501.02519v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Minglin-Chen/Layout2Scene)](https://github.com/Minglin-Chen/Layout2Scene) |
| 2025 | CVPR | TreeSearchGen: VLM tree search over hierarchical room/object layouts followed by Blender/GLB assembly; source checked, current repository is the 2026 extension `2606.06002` with an author-machine path and external APIs/assets | [Global-Local Tree Search in VLMs for 3D Indoor Scene Generation](https://doi.org/10.1109/CVPR52734.2025.00839) | [CVF](https://openaccess.thecvf.com/content/CVPR2025/html/Deng_Global-Local_Tree_Search_in_VLMs_for_3D_Indoor_Scene_Generation_CVPR_2025_paper.html); [arXiv](https://arxiv.org/abs/2503.18476) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=dw-dengwei/TreeSearchGen)](https://github.com/dw-dengwei/TreeSearchGen) |
| 2025 | IROS | LLplace: LoRA LLM for 3D furniture layout; author-owned README-only placeholder, no implementation/data/weights/license; not architectural floorplan generation | [LLplace: Embodied 3D Indoor Layout Synthesis Framework with Large Language Model](https://doi.org/10.1109/IROS60139.2025.11246995); [arXiv](https://arxiv.org/abs/2406.03866v1) | [Author](https://lujunru.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=YxuanAr/IROS2025-LLplace)](https://github.com/YxuanAr/IROS2025-LLplace) |
| 2026 | 3DV | SpatialGen: 3D semantic layout plus image/text to multi-view RGB/depth/normal/semantic maps and feature 3D Gaussians; source checked, code/weights public, full dataset gated, mixed model licenses | [SPATIALGEN: Layout-guided 3D Indoor Scene Generation](https://arxiv.org/abs/2509.14981v4) | [Project](https://manycore-research.github.io/SpatialGen) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=manycore-research/SpatialGen)](https://github.com/manycore-research/SpatialGen) |

Scope note: CityDreamer is retained only as outdoor/game-world-adjacent context,
not as an interior floorplan/BIM method. ProcTHOR's canonical method row is in
Rule-based Generation; its dataset row is an intentional cross-list. The
NeurIPS 2024 layout-guided SceneCraft (`2410.09049`) is distinct from the ICML
2024 Blender-code SceneCraft (`2403.01248`) in Language-to-3D.

#### Mesh-native Generation

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2023 | ICCV | Text2Room: image/depth/inpainting and mesh fusion; source checked, no explicit floorplan | [Text2Room: Extracting Textured 3D Meshes from 2D Text-to-Image Models](https://arxiv.org/abs/2303.11989v2) | [Project](https://lukashoel.github.io/text-to-room) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=lukasHoel/text2room)](https://github.com/lukasHoel/text2room) |
| 2024 | CVPR | MeshGPT: autoregressive triangle-token generation for generic ShapeNet object meshes; source checked, not text-conditioned or floorplan/BIM; non-commercial | [MeshGPT: Generating Triangle Meshes with Decoder-Only Transformers](https://arxiv.org/abs/2311.15475v1) | [Project](https://nihalsid.github.io/mesh-gpt) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=audi/MeshGPT)](https://github.com/audi/MeshGPT) |
| 2025 | 3DV | Ctrl-Room: text-to-layout, panorama, and mesh reconstruction; source/data/weights/inference released, detailed training instructions pending; GPL-3.0 | [Ctrl-Room: Controllable Text-to-3D Room Meshes Generation with Layout Constraints](https://arxiv.org/abs/2310.03602v5) | [Project](https://fangchuan.github.io/ctrl-room.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=fangchuan/Ctrl-Room)](https://github.com/fangchuan/Ctrl-Room) |
| 2025 | ICCV | MeshPad sketch-conditioned triangle-sequence addition/deletion and interactive OBJ editing; source checked, generic mesh with no direct floorplan condition verified, external checkpoints/submodules and non-commercial license | [MeshPad: Interactive Sketch-Conditioned Artist-Reminiscent Mesh Generation and Editing](https://doi.org/10.1109/ICCV51701.2025.01506) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=DerKleineLi/meshpad-release)](https://github.com/DerKleineLi/meshpad-release) |
| 2025 | ICML | FreeMesh coordinate-merging/BPE mesh tokenizers; partial source checked, generic mesh with no direct floorplan condition verified, model training/inference absent | [FreeMesh: Boosting Mesh Generation with Coordinates Merging](https://proceedings.mlr.press/v267/liu25bz.html) | [arXiv](https://arxiv.org/abs/2505.13573) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=freemesh2025/FreeMesh)](https://github.com/freemesh2025/FreeMesh) |
| 2026 | Computer Graphics Forum | CADrawer: 3D sketches to autoregressive CAD programs with execution feedback; source checked, generic CAD/no direct floorplan condition; hard-coded dataset path, ten-item cap, identical train/validation lists, and no root license | [CADrawer: Autoregressive CAD Generation from 3D Sketches](https://doi.org/10.1111/cgf.70352) | [Author PDF](https://liyb2002.github.io/yuanboli_files/EG26_CADrawer.pdf) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Liyb2002/CADrawer_2025)](https://github.com/Liyb2002/CADrawer_2025) |

#### Language-to-3D

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2024 | ICML | GALA3D: text plus LLM coarse layout to compositional 3D Gaussians; public repository is a project site, code/weights application-gated and academic-only | [GALA3D: Towards Text-to-3D Complex Scene Generation via Layout-guided Generative Gaussian Splatting](https://proceedings.mlr.press/v235/zhou24p.html) | [Project](https://gala3d.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=VDIGPKU/GALA3D)](https://github.com/VDIGPKU/GALA3D) |
| 2024 | ECCV | AnyHome: LLM floorplan plus structured textured house; source checked, only floorplan module marked complete, `main.py` calls incomplete room-layout code, and no root license was found | [AnyHome: Open-Vocabulary Generation of Structured and Textured 3D Homes](https://arxiv.org/abs/2312.06644v3) | [Project](https://ivl.cs.brown.edu/research/anyhome) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=FreddieRao/anyhome_github)](https://github.com/FreddieRao/anyhome_github) |
| 2024 | CVPR | Holodeck: LLM floorplan, asset retrieval, solver, and procedural scene; source checked | [Holodeck: Language Guided Generation of 3D Embodied AI Environments](https://arxiv.org/abs/2312.09067v2) | [Project](https://yueyang1996.github.io/holodeck/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=allenai/Holodeck)](https://github.com/allenai/Holodeck) |
| 2024 | ICML | SceneCraft: LLM agent writes Blender Python; no official repository linked | [SceneCraft: An LLM Agent for Synthesizing 3D Scenes as Blender Code](https://arxiv.org/abs/2403.01248v1) | [PMLR](https://proceedings.mlr.press/v235/hu24g.html) |  |
| 2025 | 3DV | 3D-GPT: multi-agent procedural modeling; source checked, partial release—two agents/function documents present, task-dispatch and modified Infinigen absent, no root license | [3D-GPT: Procedural 3D Modeling with Large Language Models](https://arxiv.org/abs/2310.12945v2) | [Project](https://chuny1.github.io/3DGPT/3dgpt.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Chuny1/3DGPT)](https://github.com/Chuny1/3DGPT) |
| 2025 | SIGGRAPH | BuildingBlock: Transformer diffusion over component boxes plus hierarchical procedural construction; source checked, official release is Stage 1 only, original Stage 2 proprietary, code/data non-commercial | [BuildingBlock: A Hybrid Approach for Structured Building Generation](https://doi.org/10.1145/3721238.3730705) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Tencent/BuildingBlock)](https://github.com/Tencent/BuildingBlock) |
| 2026 | CVPR | MANSION: language to multi-floor topology and AI2-THOR scene JSON/renders with vertical-core handling; source checked, embodied-simulation scope, not mesh/IFC | [MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks](https://arxiv.org/abs/2603.11554v1) | [Project](https://agibotgeneral.github.io/mansion-site/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=AgibotGeneral/MANSION)](https://github.com/AgibotGeneral/MANSION) |
| 2026 | CVPR | WorldGen: LLM procedural blockout plus navmesh/image-conditioned 3D decomposition; outdoor/game-world adjacent only, research-only and no public code | [WorldGen: From Text to Traversable and Interactive 3D Worlds](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html) | [Project](https://www.meta.com/blog/worldgen-3d-world-generation-reality-labs-generative-ai-research/) |  |
| 2026 | arXiv | ProxyBuild: text/style and semantic-free shell to mesh-anchored procedural proxies and constrained asset assembly; post-editable structured building, no official repository found | [ProxyBuild: Text-Guided Structured 3D Building Generation with Mesh-Anchored Procedural Proxies](https://arxiv.org/abs/2609.23386v1) |  |  |

Scope note: GALA3D and MANSION are language-to-3D methods; MANSION produces
AI2-THOR scene JSON/renders rather than mesh/IFC. WorldGen is retained only as
outdoor/game-world-adjacent context. MansionWorld is the dataset contribution of
MANSION and is not an additional study.

### Reconstruction and Conversion

#### Raster-to-Vector and Floorplan Understanding

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2017 | ICCV | Raster-to-Vector: typed junction prediction plus integer-programming primitive selection; source checked | [Raster-to-Vector: Revisiting Floorplan Transformation](https://doi.org/10.1109/ICCV.2017.241) | [Project](https://art-programmer.github.io/floorplan-transformation.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=art-programmer/FloorplanTransformation)](https://github.com/art-programmer/FloorplanTransformation) |
| 2019 | SCIA | CubiCasa5K: multi-task floorplan parser and SVG dataset; source checked | [CubiCasa5K: A Dataset and an Improved Multi-Task Model for Floorplan Image Analysis](https://arxiv.org/abs/1904.01920v1) | [Dataset](https://zenodo.org/record/2613548) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=CubiCasa/CubiCasa5k)](https://github.com/CubiCasa/CubiCasa5k) |
| 2019 | ICCV | Deep Floor Plan Recognition: shared encoder and boundary-guided room attention; source checked | [Deep Floor Plan Recognition Using a Multi-Task Network with Room-Boundary-Guided Attention](https://doi.org/10.1109/ICCV.2019.00919) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=zlzeng/DeepFloorplan)](https://github.com/zlzeng/DeepFloorplan) |
| 2021 | ICCV | FloorPlanCAD: vector CAD symbol dataset and panoptic baseline; project shut down in early 2022; GitHub is website-only, not implementation; annotations/site CC BY-NC 4.0, drawing copyright remains with owners | [FloorPlanCAD: A Large-Scale CAD Drawing Dataset for Panoptic Symbol Spotting](https://arxiv.org/abs/2105.07147v2) | [Dataset](https://floorplancad.github.io/) |  |
| 2021 | CVPR | Residential floor plan recognition, metric vectorization, and 3D reconstruction; no official repo found | [Residential Floor Plan Recognition and Reconstruction](https://doi.org/10.1109/CVPR46437.2021.01644) |  |  |
| 2023 | arXiv | GLSP: junction heatmap plus attention GNN for typed line segments; no official repo found | [Parsing Line Segments in Floor Plan Images with Graph Neural Networks](https://arxiv.org/abs/2303.03851v1) | [Author](https://chenmingxiang110.github.io/publication/paper_2303_03851) |  |
| 2024 | Computer Graphics Forum | Raster-to-Graph: autoregressive structural graph prediction; source checked | [Raster-to-Graph: Floorplan Recognition via Autoregressive Graph Prediction with an Attention Transformer](https://doi.org/10.1111/cgf.15007) | [Author](https://wutomwu.github.io/particulars.html?id=5) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=SizheHu/Raster-to-Graph)](https://github.com/SizheHu/Raster-to-Graph) |
| 2024 (revised 2026) | arXiv | Multi-unit semantic segmentation plus polygon refinement; preprint, partial source checked; MURF data withheld and release lacks the Blender/3D stage | [Recognizing and Reconstructing a Multi-Unit Floor Plan](https://arxiv.org/abs/2408.01526v2) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=LukasKratochvila/multi-unit-floorplan)](https://github.com/LukasKratochvila/multi-unit-floorplan) |
| 2024 | ASTI / DTIIC-PACT | SketchPLAN: sketch segmentation, vectorization, and Revit conversion; abstract only | [SketchPLAN: Recognition and Vectorization of Floorplan Sketches](https://doi.org/10.1007/978-3-031-59329-1_6) | [Publisher](https://link.springer.com/chapter/10.1007/978-3-031-59329-1_6) |  |
| 2026 | arXiv | FloorplanVLM Qwen2.5-VL raster-to-JSON with SFT + GRPO geometric alignment; preprint, official code/data/benchmark URLs not verified | [FloorplanVLM: A Vision-Language Model for Floorplan Vectorization](https://arxiv.org/abs/2602.06507v1) |  |  |
| 2026 | Science China Information Sciences | FPP-Former: patch-based semantic masks, differentiable rasterization, and polygon downsampling for arbitrary-resolution whole-floor plates; paper only, no public code/data located | [FPP-Former: a transformer-based end-to-end architecture for semantic and structural reconstruction of large-scale floor plate plans](https://doi.org/10.1007/s11432-024-4834-1) | [Publisher](https://link.springer.com/article/10.1007/s11432-024-4834-1) |  |

#### Scan-to-Plan and Scan-to-BIM

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2018 | ECCV | FloorNet: PointNet, top-down FCN, RGB CNN, and integer programming; source checked | [FloorNet: A Unified Framework for Floorplan Reconstruction from 3D Scans](https://doi.org/10.1007/978-3-030-01231-1_13) | [Project](https://art-programmer.github.io/floornet.html) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=art-programmer/FloorNet)](https://github.com/art-programmer/FloorNet) |
| 2019 | ICCV | Floor-SP: room proposals plus coordinate descent and shortest-path optimization; source checked | [Floor-SP: Inverse CAD for Floorplans by Sequential Room-Wise Shortest Path](https://doi.org/10.1109/ICCV.2019.00275) | [Project](https://jcchen.me/floor-sp/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=woodfrog/floor-sp)](https://github.com/woodfrog/floor-sp) |
| 2020 | arXiv | Scan2Plan: deep voting plus shortest-path room perimeters | [Scan2Plan: Efficient Floorplan Generation from 3D Scans of Indoor Scenes](https://arxiv.org/abs/2003.07356v1) |  |  |
| 2020 | Applied Sciences | Point-cloud CAD: plane segmentation, IFC walls, and SVG export; source checked, no license, wall height/thickness hard-coded, doors/windows/stairs absent | [Automatic 2D Floorplan CAD Generation from 3D Point Clouds](https://doi.org/10.3390/app10082817) | [Repo](https://github.com/joyjo/to-generate-2D-floorplan-CAD-from-3D-point-clouds) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=joyjo/to-generate-2D-floorplan-CAD-from-3D-point-clouds)](https://github.com/joyjo/to-generate-2D-floorplan-CAD-from-3D-point-clouds) |
| 2021 | ISPRS Journal of Photogrammetry and Remote Sensing | Space partitioning and energy minimization from raw sensor data | [Floorplan Generation from 3D Point Clouds: A Space Partitioning Approach](https://doi.org/10.1016/j.isprsjprs.2021.02.012) | [HAL](https://hal.inria.fr/hal-03387916) |  |
| 2022 | CVPR | HEAT: point-cloud-derived density map to corners/edges and planar graph; source checked; evaluation discards crossing edges/unclosed loops, non-commercial/GPL notice | [HEAT: Holistic Edge Attention Transformer for Structured Reconstruction](https://doi.org/10.1109/CVPR52688.2022.00384) | [Project](https://heat-structured-reconstruction.github.io/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=woodfrog/heat)](https://github.com/woodfrog/heat) |
| 2022 | Automation in Construction | 3D deep learning plus morphological BIM generation | [BIM Generation from 3D Point Clouds by Combining 3D Deep Learning and Improved Morphological Approach](https://doi.org/10.1016/j.autcon.2022.104422) |  |  |
| 2023 | CVPR | RoomFormer: point-cloud-derived density map to two-level room/corner queries and polygons; source checked, external processed data/checkpoints and compiled operations | [Connecting the Dots: Floorplan Reconstruction Using Two-Level Queries](https://doi.org/10.1109/CVPR52729.2023.00088) | [Project](https://ywyue.github.io/RoomFormer/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ywyue/RoomFormer)](https://github.com/ywyue/RoomFormer) |
| 2023 | NeurIPS | SLIBO-Net: dual Transformer plus cell-complex regularization; linked project is dead | [SLIBO-Net: Floorplan Reconstruction from 3D Point Clouds](https://doi.org/10.52202/075280-2118) | [NTHU](https://cgv.cs.nthu.edu.tw/projects/none5) |  |
| 2023 | arXiv | PointNet++ semantics plus RANSAC for clutter-resistant scan-to-plan | [A Hybrid Semantic-Geometric Approach for Clutter-Resistant Floorplan Generation from Building Point Clouds](https://arxiv.org/abs/2305.15420v1) |  |  |
| 2024 | ISPRS Annals | LoD2BIM: semi-manual LoD2 geometry/floorplan to information-rich IFC via Blender; no official repository located | [LoD2BIM: A New Workflow for reconstructing and converting LoD2 Model to Information-rich IFC Model for Existing Building](https://doi.org/10.5194/isprs-annals-x-4-w5-2024-325-2024) | [Publisher](https://isprs-annals.copernicus.org/articles/X-4-W5-2024/325/2024/) |  |
| 2024 | ECCV | PolyRoom: segmentation-initialized room queries and contour sampling; source checked, manual MMDetection integration, external checkpoints, and no root license | [PolyRoom: Room-aware Transformer for Floorplan Reconstruction](https://arxiv.org/abs/2407.10439v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=3dv-casia/PolyRoom)](https://github.com/3dv-casia/PolyRoom) |
| 2024 | ECCV | FRI-Net: room-wise implicit occupancy and shape assembly; source checked | [FRI-Net: Floorplan Reconstruction via Room-Wise Implicit Representation](https://arxiv.org/abs/2407.10687v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Daisy-1227/FRI-Net)](https://github.com/Daisy-1227/FRI-Net) |
| 2024 | Journal of Building Engineering | Iterative RANSAC line segmentation for indoor floorplan reconstruction | [Floor Plan Reconstruction from Indoor 3D Point Clouds Using Iterative RANSAC Line Segmentation](https://doi.org/10.1016/j.jobe.2024.109238) |  |  |
| 2025 | NeurIPS | SpatialLM: point-cloud encoder to structured wall/door/window/object scene serialization and layout estimation; source checked, no floorplan/IFC exporter verified | [SpatialLM: Training Large Language Models for Structured Indoor Modeling](https://doi.org/10.52202/085713-1504) | [Project](https://manycore-research.github.io/SpatialLM/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=manycore-research/SpatialLM)](https://github.com/manycore-research/SpatialLM) |
| 2025 | Automation in Construction | Cloud2BIM: density-based slab/wall/opening/zone segmentation with direct IFC4 export; source checked at release `v1.02`, whose README says GPL-3.0/no LICENSE while current master is MIT | [Open-source automatic pipeline for efficient conversion of large-scale point clouds to IFC format](https://doi.org/10.1016/j.autcon.2025.106303) | [arXiv](https://arxiv.org/abs/2503.11498v3) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=VaclavNezerka/Cloud2BIM)](https://github.com/VaclavNezerka/Cloud2BIM) |
| 2025 | NeurIPS | CAGE: edge-centric dual-query denoising Transformer for point-cloud density to vector floorplans; source checked, official code/checkpoints, MIT plus Commons Clause | [CAGE: Continuity-Aware edGE Network Unlocks Robust Floorplan Reconstruction](https://doi.org/10.52202/085713-4412) | [arXiv](https://arxiv.org/abs/2509.15459v2) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ee-Liu/CAGE)](https://github.com/ee-Liu/CAGE) |
| 2025 | IEEE TVCG | PolyGraph: guided wall-point network plus structural-weight subgraph optimization for RGB-D scan to CAD-like plan; source checked, official code, stale commands/no license | [PolyGraph: A Graph-Based Method for Floorplan Reconstruction From 3D Scans](https://doi.org/10.1109/TVCG.2025.3544769) | [Author PDF](https://personal.ntu.edu.sg/yhe/papers/2025-tvcg-polygraph.pdf) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Fern327/PolyGraph)](https://github.com/Fern327/PolyGraph) |
| 2025 | arXiv | FloorSAM: SAM zero-shot room masks plus point-cloud contour regularization; code announced but repository is a placeholder | [FloorSAM: SAM-Guided Floorplan Reconstruction with Semantic-Geometric Fusion](https://arxiv.org/abs/2509.15750v1) | [Repo (placeholder)](https://github.com/Silentbarber/FloorSAM) |  |
| 2026 | EC3 (accepted) | BIMStruct3D: hybrid learning scan-to-BIM with topology refinement, vIoU, and DeKH; partial source checked, official PyStruct3D library covers geometry/metrics/I/O, not the full IFC pipeline; MIT | [BIMStruct3D: A Fully Automated Hybrid Learning Scan-to-BIM Pipeline with Integrated Topology Refinement](https://arxiv.org/abs/2604.24311v2) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=humantecheu/pystruct3d)](https://github.com/humantecheu/pystruct3d) |

Scope note: FloorNet appears only in this section. Structure-Preserving Planar
Simplification is contextual point-cloud preprocessing; no floorplan/BIM output
was verified. LoD2BIM, Cloud2BIM, and BIMStruct3D are scan/model-conversion works,
not 2D-plan reconstruction.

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
| 2023 | MVA | Automatic reconstruction of semantic 3D models from 2D floor plans | [Automatic Reconstruction of Semantic 3D Models from 2D Floor Plans](https://doi.org/10.23919/MVA57639.2023.10215746) |  |  |
| 2024 | Applied Sciences | Sketch vectorization and wall-centerline extraction to BIM walls/floors/roofs with material/energy-cost analysis; sections read, no official repository found | [Developing a Framework for Data-Driven Generation of Building Information Modeling from Sketches: Enhancing Efficiency in Space Configuration and Building Performance Analysis](https://doi.org/10.3390/app14073013) | [Publisher PDF](https://mdpi-res.com/d_attachment/applsci/applsci-14-03013/article_deploy/applsci-14-03013.pdf) |  |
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
| 2024 | Real, complex; CC BY-SA 4.0 | Multi-apartment | Modified Swiss Dwellings, MSD (5,372 plans) | [MSD](https://arxiv.org/abs/2407.10121v3) | [Kaggle](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings) |
| 2024 | Derived, constraints | Residential | DStruct2Design | [DStruct2Design](https://arxiv.org/abs/2407.15723v1) | [Repo](https://github.com/plstory/DS2D) |
| 2025 | Real, public buildings | Commercial and public | P-PLAN | [Complex Layout Generation](https://doi.org/10.1007/s10489-025-06311-w) | [Publisher](https://link.springer.com/article/10.1007/s10489-025-06311-w) |
| 2025 | Real, South Asian | Residential units | ResPlan | [ResPlan](https://arxiv.org/abs/2508.14006v2) | [Kaggle](https://www.kaggle.com/datasets/resplan/resplan) |
| 2025 | Multimodal, energy | Residential | MRED-14 | [MRED-14](https://doi.org/10.1145/3746027.3754949) | [ACM](https://dl.acm.org/doi/10.1145/3746027.3754949) |
| 2025 | Photo-to-plan benchmark; sample-only public release | Apartments | Blueprint-Bench (50 apartments; most data private) | [Blueprint-Bench](https://arxiv.org/abs/2509.25229v1) | [Leaderboard](https://andonlabs.com/evals/blueprint-bench) |
| 2025 | Real, multimodal; downloads unverified | Wikimedia-derived in-the-wild buildings | WAFFLE (18,556 plans; per-file Wikimedia rights) | [WAFFLE](https://doi.org/10.1109/WACV61041.2025.00152) | [Project](https://tau-vailab.github.io/WAFFLE/); [Repo](https://github.com/TAU-VAILab/WAFFLE) |
| 2026 | Derived, graph-rich; full release | Residential, single-floor | ModRes (8,431 plans; 3D height/aperture assumptions) | [ModRes](https://arxiv.org/abs/2610.17178v1) | [Repo](https://github.com/emmashelley/ModRes) |
| 2026 | Derived, vector benchmark | Residential | ResPlan-FP (16,998 plans; frozen fingerprinted splits) | [When Should a Network Emit Geometry, and When Should It Detect It? Readout, Reconciliation, and Representation in Floorplan Vectorization](https://arxiv.org/abs/2608.25608v1) | [Dataset](https://huggingface.co/datasets/Tristan12138/resplan-fp); [Repo](https://github.com/Cyprinus12138/fpvec-lab) |
| 2026 | Real CAD, high-resolution | Whole-building floor plates | FPP-Set (327 drawings; 1,567 units; 592 cores) | [FPP-Former: a transformer-based end-to-end architecture for semantic and structural reconstruction of large-scale floor plate plans](https://doi.org/10.1007/s11432-024-4834-1) | [Publisher](https://link.springer.com/article/10.1007/s11432-024-4834-1) |

Intentional cross-section repeats: FPP-Set is the dataset contribution of
FPP-Former, and ResPlan-FP is the dataset contribution of fpvec-lab; neither is an
additional study. DStruct2Design, MRED-14, Blueprint-Bench, CubiCasa5K,
FloorPlanCAD, P-PLAN, ProcTHOR, Tell2Design, RPLAN, and MSD also span method,
dataset, evaluation, or application sections and are not additional studies.

### 3D and Building Datasets

| Year | Type | Source | Dataset | Paper | Project |
|------|------|--------|---------|-------|---------|
| 2020 | Synthetic, photorealistic | Indoor buildings | Structured3D | [Structured3D](https://arxiv.org/abs/1908.00222) | [Project](https://structured3d-dataset.org/) |
| 2020 | Synthetic, furniture | 3D assets | 3D-FUTURE | [3D-FUTURE](https://arxiv.org/abs/2009.09633) | [Project](https://tianchi.aliyun.com/specials/promotion/alibaba-3d-future) |
| 2021 | Synthetic, furnished | Indoor rooms | 3D-FRONT | [3D-FRONT](https://arxiv.org/abs/2011.09127) | [Project](https://tianchi.aliyun.com/specials/promotion/alibaba-3d-scene-dataset) |
| 2022 | Synthetic, interactive | Houses | ProcTHOR | [ProcTHOR](https://arxiv.org/abs/2206.06994v1) | [Project](https://procthor.allenai.org/) |
| 2025 | Real BIM plus multi-sensor SLAM; downloads unverified | University building | SLABIM (12 sessions; DXF/PLY BIM, ROS bags, poses) | [SLABIM: A SLAM-BIM Coupled Dataset in HKUST Main Building](https://arxiv.org/abs/2502.16856v1) | [Repo](https://github.com/HKUST-Aerial-Robotics/SLABIM) |
| 2026 | Synthetic, multi-floor; CC BY 4.0 | Embodied-AI buildings | MansionWorld (1,000 buildings, 2–10 floors) | [MANSION](https://arxiv.org/abs/2603.11554v1) | [Dataset](https://huggingface.co/datasets/superbigsaw/MansionWorld) |
| 2026 | Synthetic, paired BIM/plan/point cloud | Residential units | ResBIM (1,000+ paired RVT/2D/point-cloud samples; known failure cases) | [Fully automated synthetic BIM dataset generation using a deep learning-based framework](https://doi.org/10.1016/j.autcon.2025.106584) | [Project](https://rogerliang0725.github.io/ResBIM/); [Repo](https://github.com/RogerLiang0725/ResBIM) |

Intentional cross-section duplicate: MansionWorld is the dataset contribution of
MANSION, whose method row is in Language-to-3D. It is not a new unique work.

Dataset scope note: SLABIM is a SLAM-BIM registration/localization dataset, not a
floorplan generator. ResBIM is a paired synthetic BIM/plan/point-cloud dataset with
reported failure cases. MSD is not included here because its verified contribution
is raster/vector/graph floorplan data.

## Evaluation and Benchmarks

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2024 | arXiv | DStruct2Design: numerical self/prompt consistency and graph metrics; source checked | [DStruct2Design](https://arxiv.org/abs/2407.15723v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=plstory/DS2D)](https://github.com/plstory/DS2D) |
| 2025 | ACM Multimedia | MRED-14: multimodal residential energy dataset and generator | [MRED-14](https://doi.org/10.1145/3746027.3754949) | [ACM](https://dl.acm.org/doi/10.1145/3746027.3754949) |  |
| 2025 | Buildings | RFP-A: room count, graph, quadrant, and per-room IoU evaluation | [Comprehensive Dedicated Metrics for Floor Plan Generation](https://doi.org/10.3390/buildings15101674) | [Publisher](https://www.mdpi.com/2075-5309/15/10/1674) |  |
| 2025 | arXiv | Blueprint-Bench: photo-to-plan benchmark for LLMs, image models, agents, and humans; archived generation-only repository, sample public, scorer/leaderboard and most benchmark data not public | [Blueprint-Bench](https://arxiv.org/abs/2509.25229v1) | [Leaderboard](https://andonlabs.com/evals/blueprint-bench) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=AndonLabs/Blueprint-Bench-generation)](https://github.com/AndonLabs/Blueprint-Bench-generation) |
| 2025 | ICCCBE | Replication of two point-cloud-to-floorplan methods on residential datasets | [Evaluating Automated Floorplan Generation: Benchmark on Residential Buildings](https://doi.org/10.1007/978-3-031-87364-5_34) | [DepositOnce](https://doi.org/10.14279/depositonce-23913) |  |
| 2025 (online 2024) | International Journal of Architectural Computing | Hybrid quantitative/qualitative evaluation of generated floorplans on MSD; abstract only, full text blocked | [Floor plan generation: The interplay among data, machine, and designer](https://doi.org/10.1177/14780771241290649) |  |  |
| 2026 | arXiv | RPLAN-SSI: space-syntax integration and distributional alignment | [Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement](https://arxiv.org/abs/2602.22507v4) |  |  |
| 2026 | arXiv | AECV-Bench: 120-plan object counting plus 192 drawing-QA pairs; source checked, preprint, AEC drawing-understanding benchmark rather than generation; provider APIs, registry drift, and no root license | [AECV-Bench: Benchmarking Multimodal Models on Architectural and Engineering Drawings Understanding](https://arxiv.org/abs/2601.04819v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=AECFoundry/AECV-Bench)](https://github.com/AECFoundry/AECV-Bench) |
| 2026 | arXiv | floorcheck: calibrated per-sample acceptance ladder against built baselines; MIT checker, solver not released, RPLAN-derived documents/conditioning withheld, generated geometry deposited; 131 tests passed; MSD CC BY versus CC BY-SA attribution discrepancy | [Where Generated Floor Plans Stop: Calibrated Sample-Level Checks Against a Built Baseline](https://arxiv.org/abs/2611.00063v2) | [Zenodo](https://doi.org/10.5281/zenodo.23129970) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=yiliangs/floorcheck)](https://github.com/yiliangs/floorcheck) |
| 2026 | arXiv | BIM-Edit: 324 natural-language IFC create/update/delete tasks scored on geometry, semantics, and topology; advertised dataset/code package was inaccessible at check | [BIM-Edit: Benchmarking Large Language Models for IFC-Based Building Information Modeling](https://arxiv.org/abs/2606.20146v3) | [Dataset (unreachable at check)](https://huggingface.co/BIM-Edit) |  |
| 2026 | EC3 | BIBIMBAP: 100 IFC CRUD tasks with structured outputs and deterministic Python tests; source checked, multi-provider agent backends | [BIBIMBAP: A Benchmark for Instructional BIM-Based Automated Programming](https://doi.org/10.35490/EC3.2026.271) | [Project](https://nbharathik.github.io/bibimbap/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=nbharathik/bibimbap)](https://github.com/nbharathik/bibimbap) |
| 2026 | arXiv | IfcGym: replayable IFC CodeAct sandbox, four verifiable checkers, and SFT+GRPO editing agent; source checked, datasets and training stack external | [Learning to Edit IFC Building Models: Verifiable Checkers as the Training Signal for Dependency-Aware Editing Agents](https://arxiv.org/abs/2611.22307v1) |  | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=wbw520/ifcgym)](https://github.com/wbw520/ifcgym) |
| 2026 | ICML | FloorplanQA: 2,000 symbolic JSON layouts and 16,000 spatial-reasoning questions covering distance, visibility, placement, free space, and paths; source checked | [FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations](https://proceedings.mlr.press/v306/rodionov26a.html) | [Project](https://olddelorean.github.io/FloorplanQA/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=OldDeLorean/FloorplanQA)](https://github.com/OldDeLorean/FloorplanQA) |
| 2026 | arXiv | SceneCritic: SceneOnto-grounded symbolic evaluator for scale, overlap, orientation, co-occurrence, and completeness, plus an LLM/VLM refinement testbed; source checked, no license file | [SceneCritic: A Symbolic Evaluator for 3D Indoor Scene Synthesis](https://arxiv.org/abs/2604.13035v1) | [Project](https://lab-spell.github.io/SceneCritic/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=lab-spell/SceneCritic)](https://github.com/lab-spell/SceneCritic) |
| 2026 | Periodica Polytechnica Civil Engineering | Zero-shot LLaVA/MiniCPM/BakLLaVA room-area estimation versus pixel counting on 100 color-coded ResPlan plans; no official code/data located | [Evaluating Vision-language Models for Zero-shot Room Area Estimation in Floor Plan Images](https://doi.org/10.3311/PPci.44138) | [Publisher PDF](https://pp.bme.hu/ci/article/download/44138/24640) |  |
| 2026 | arXiv | Controlled emit-vs-detect floorplan-vectorization study; source checked, ResPlan-FP, corrected CubiCasa annotations, edit-cost metric; 21 core tests passed, renderer test blocked by missing OpenCV | [When Should a Network Emit Geometry, and When Should It Detect It? Readout, Reconciliation, and Representation in Floorplan Vectorization](https://arxiv.org/abs/2608.25608v1) | [Repo](https://github.com/Cyprinus12138/fpvec-lab) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=Cyprinus12138/fpvec-lab)](https://github.com/Cyprinus12138/fpvec-lab) |

Evaluation scope note: AECV-Bench, Blueprint-Bench, fpvec-lab, floorcheck, and the
VLM room-area study evaluate different tasks and representations; their scores are
not interchangeable and none is a universal floorplan-quality benchmark.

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
| 2026 (preprint 2025) | CVPR Findings | GreenPlanner energy/function feasibility data, EnergyPlus-trained evaluator, and feedback-guided flow generation; code/data pending | [GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework](https://doi.org/10.1109/CVPRF71909.2026.00825) | [arXiv](https://arxiv.org/abs/2512.00406v1) |  |
| 2026 online (CDAC 2024) | AI for Architecture (CDAC 2024) | LoRA diffusion generation + pix2pixHD daylight surrogate evaluated with sDA; full HTML read, no official code/data/weights | [Performance Prediction of AI-Generated Architectural Layout Design: Using Daylight Performance of Residential Floorplans as an Example](https://doi.org/10.1007/978-981-95-0974-4_4) | [Publisher](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_4) |  |
| 2024 | Nature Communications | Hypergraph/BSP apartment-layout fitting with furniture, space-efficiency, energy, and daylight evaluation; source checked, official C#/Rhino source | [A hypergraph model shows the carbon reduction potential of effective space use in housing](https://doi.org/10.1038/s41467-024-52506-z) | [Article](https://www.nature.com/articles/s41467-024-52506-z) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=ramonweber/hypergraph)](https://github.com/ramonweber/hypergraph) |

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
| 2025 | IEEE BigData | Floorplan2Guide: LLM-derived navigation graphs and BLV instructions with ArUco checkpoints; contextual navigation aid only, not accessible/compliant plan generation; no BLV participant study or dynamic obstacle avoidance | [Floorplan2Guide: LLM-Guided Floorplan Parsing for BLV Indoor Navigation](https://doi.org/10.1109/BigData66926.2025.11401868) | [arXiv](https://arxiv.org/abs/2512.12177v1) |  |

Context note: Floorplan2Guide is a navigation aid, not evidence of accessible or
code-compliant floorplan generation. The accessible multi-occupancy paper's checker
is limited to the paper's stated scope and is not certification.

### Human-AI Collaboration

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2020 | ACM Transactions on Graphics | Graph2Plan: sparse constraints, graph editing, and regeneration | [Graph2Plan](https://arxiv.org/abs/2004.13204v1) | [Project](https://vcc.tech/research/2020/Graph2Plan) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=HanHan55/Graph2plan)](https://github.com/HanHan55/Graph2plan) |
| 2022 | AAAI | Uncertainty-based active expert correction for floorplan symbol detection | [Designing a Human-in-the-Loop System for Object Detection in Floor Plans](https://doi.org/10.1609/aaai.v36i11.21522) | [AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/21522) |  |
| 2023 | ACL | Tell2Design: human and artificial instructions with alignment evaluation | [Tell2Design](https://doi.org/10.18653/v1/2023.acl-long.820) | [ACL](https://aclanthology.org/2023.acl-long.820/) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=LengSicong/Tell2Design)](https://github.com/LengSicong/Tell2Design) |

Cross-section note: I-Design's canonical row is in Scene Graph and Object Layout.
The 2026 human-AI collaboration review is listed in Surveys and Reviews.
Graph2Plan, ChatHouseDiffusion, FloorplanMAE, HouseMind, and RenoLayout are
cross-listed across editing, completion, or collaboration views; these repeats are
not additional studies.

### Commercial and Large-scale Layouts

| Year | Venue | Method | Paper | Project | Repo@GitHub |
|------|-------|---------|-------|---------|-------------|
| 2022 | Buildings | Office-building typology enumeration | [Algorithmic Generation of Building Typology for Office Building Design](https://doi.org/10.3390/buildings12070884) | [Publisher](https://www.mdpi.com/2075-5309/12/7/884) |  |
| 2024 | ECCV | MSD: building-complex benchmark and two baselines; Kaggle CC BY-SA 4.0; main branch is curation/plotting, model code is on `unet` and `wip-house-diffusion-msd` | [MSD: A Benchmark Dataset for Floor Plan Generation of Building Complexes](https://arxiv.org/abs/2407.10121v3) | [Kaggle](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings) | [![GitHub](https://api.infinitescript.com/badgen/github?color=101411&repo=caspervanengelenburg/msd)](https://github.com/caspervanengelenburg/msd) |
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
| 2025 | Computational Visual Media | Review of floorplan, scene, building, and site layout generation; full HTML read; associated GitHub is a README-only placeholder, not a maintained resource list | [Computer-Aided Layout Generation for Building Design: A Review](https://doi.org/10.26599/cvm.2025.9450484) | [arXiv](https://arxiv.org/abs/2504.09694v1) |  |
| 2025 | npj Clean Energy | Review of AI methods for high-performance floorplans; full HTML read | [A Review of Artificial Intelligence Methodologies in Computational Automated Generation of High Performance Floorplans](https://doi.org/10.1038/s44406-025-00002-8) | [Article](https://www.nature.com/articles/s44406-025-00002-8) |  |
| 2025 | Journal of Asian Architecture and Building Engineering | Review of data-driven and knowledge-driven spatial layouts; online 2025, print 2026 | [Generative Design for Architectural Spatial Layouts: A Review of Technical Approaches](https://doi.org/10.1080/13467581.2025.2512235) |  |  |
| 2025 (online 2024) | Frontiers of Architectural Research | Six-step review of GANs, diffusion, 3D and foundation models, including plan generation; arXiv sections checked | [Generative AI models for different steps in architectural design: A literature review](https://doi.org/10.1016/j.foar.2024.10.001) | [arXiv](https://arxiv.org/abs/2404.01335v2) |  |
| 2025 | Automation in Construction | PRISMA review of models, tasks, data and evaluation across 161 architectural-design papers; abstract/sections checked | [Generative AI in architectural design: Application, data, and evaluation methods](https://doi.org/10.1016/j.autcon.2025.106174) | [Publisher](https://www.sciencedirect.com/science/article/abs/pii/S0926580525002146) |  |
| 2025 | Automation in Construction | Data-centric ML taxonomy across image, spatial, topology and 3D representations; abstract/tables checked | [Machine learning for generative architectural design: Advancements, opportunities, and challenges](https://doi.org/10.1016/j.autcon.2025.106129) | [Publisher](https://www.sciencedirect.com/science/article/pii/S0926580525001694) |  |
| 2025 (online 2024) | Progress in Engineering Science | State-of-the-art review of 179 studies across site, interior/floorplan and exterior design; abstract/sections checked | [Generative artificial intelligence (AI) in built environment design and planning – A state-of-the-art review](https://doi.org/10.1016/j.pes.2024.100040) | [Publisher](https://www.sciencedirect.com/science/article/pii/S2950425224000409) |  |
| 2025 | Buildings | PRISMA review of 153 performance-driven building-design studies, including floorplan scale and reproducibility; PDF extracted, abstract/corpus/floorplan-scale sections read | [Performance-Driven Generative Design in Buildings: A Systematic Review](https://doi.org/10.3390/buildings15244556) | [Article](https://www.mdpi.com/2075-5309/15/24/4556) |  |
| 2025 | Architecture | PRISMA review of 42 studies assessing output editability and CAD/BIM workflow readiness; PDF extracted, abstract/method/workflow-readiness sections read | [Shaping Architecture with Generative Artificial Intelligence: Deep Learning Models in Architectural Design Workflow](https://doi.org/10.3390/architecture5040094) | [Article](https://www.mdpi.com/2673-8945/5/4/94) |  |
| 2026 | Buildings | Scoping review of 58 studies on LLMs, diffusion, spatial layout, BIM coupling and human-AI workflows; PDF extracted, abstract/method/synthesis sections read | [Generative AI in Architectural Conceptual Design: A Structured Scoping Review of LLMs, Text-to-Image Diffusion Models, Spatial Layout Generation, BIM-AI Coupling, and Human-AI Workflows](https://doi.org/10.3390/buildings16142882) | [Article](https://www.mdpi.com/2075-5309/16/14/2882) |  |
| 2025 | Automation in Construction | Review of floorplan-analysis datasets, room-boundary/type/object/text methods, metrics, and applications (2000–2025); publisher-indexed abstract/methodology snippets, full text blocked | [Automatic floor plan analysis: Datasets, methods, and applications (2000–2025)](https://doi.org/10.1016/j.autcon.2025.106378) |  |  |
| 2025 online (2026 issue) | International Journal on Document Analysis and Recognition | Nine-category survey of floorplan image analysis, datasets, metrics, and applications; abstract/metadata read, full text subscription-blocked | [A Comprehensive Survey of Floor Plan Image Analysis and Related Applications](https://doi.org/10.1007/s10032-025-00528-8) | [Publisher](https://link.springer.com/article/10.1007/s10032-025-00528-8) |  |
| 2026 | Automation in Construction | Review of human-AI interaction, design process, data exchange, and controllability; publisher-indexed abstract/section snippets, full text blocked | [Human–AI collaboration in architectural design: Interaction, design process and controllability](https://doi.org/10.1016/j.autcon.2026.107155) |  |  |

## Repository Scrutiny

A repository link is not a reproduction claim. The following checks were made
against pinned commits on 2026-11-28–30. Round 4 re-resolved **95/95** GitHub
links: 94 repositories are active and one is archived; 79 have no GitHub release.
GitHub reports recognized SPDX labels for 45 repositories, NOASSERTION/other
labels for 19, and no recognized label for 31. “Source checked” means README and
named implementation files were read; no model was trained or paper metric
reproduced unless explicitly stated.

- **Static checks:** R1 compiled 40 selected Python files across 16 repositories;
  R2 passed 56 Python/JSON/TOML/shell checks across 13 repositories.
- **Bounded execution:** LayoutGen passed 14 tests and an offline mock SVG/JSON
  run; RLVR passed eight tests from `src/dataset_convert`, although root-level
  pytest collection fails on `rplan_graph` import; R3 passed 36/49 probes, with
  13 failed or blocked by legacy compatibility or missing dependencies;
  floorcheck passed 131 tests. An earlier fpvec-lab run passed 21 core tests,
  with its renderer blocked by missing OpenCV. These checks do not reproduce
  paper metrics.

- **House-GAN++:** the improved mask-conditioned generator exists, but the
  default train/test scripts import a different generator. Paper-faithful
  refinement needs manual wiring; the code carries GPLv3 research-only terms.
- **Graph2Plan:** the GNN/CNN and interactive graph code exist, but final
  alignment starts a MATLAB engine; the full pipeline is not Python-only and no
  root license was found.
- **FloorplanGAN:** vector generation and raster discrimination are present;
  pretrained testing and metric evaluation are marked “Coming soon,” and the
  requirements freeze contains machine-local paths.
- **WallPlan:** wall-graph generation is present, but the full dataset is
  withheld for copyright reasons, trained weights are external, and no root
  license was found.
- **HouseDiffusion:** transformer, graph masks, and dual continuous/discrete
  heads are present; README paths are stale, the authors warn the code is not
  cleaned, data/model files are external, and the license is non-commercial GPL.
- **AnyHome:** floorplan and layout code exist, but the README marks only the
  floorplan module complete while `main.py` calls incomplete room-layout code;
  SDS, trajectory, and texture modules are not a verified full release, and no
  root license was found.
- **3D-GPT (`590bf71b`):** the official repository is `Chuny1/3DGPT`; two
  agents/function documents exist, but task dispatch and the modified Infinigen
  release are absent, and no root license was found.
- **HouseCrafter (`fda9a0dc`):** RGB-D generation and Open3D fusion exist;
  checkpoints are external, `get_gen_data.py` retains author-machine defaults,
  and the canonical project URL is `neu-3dvi.github.io/houseCrafter/`.
- **MSD:** main `a5d069ee` contains curation/plotting; U-Net is on `unet` at
  `4b6e3721`, and Modified HouseDiffusion is on `wip-house-diffusion-msd` at
  `e504099c`. Kaggle data are CC BY-SA 4.0; the main README's `yt` pointer is
  stale.
- **Site2Flat:** generator, discriminator, transfer-learning, and Grasshopper
  source exist, but no requirements file, weights, or training data are included.
- **LLplace (`26f3eb3c`):** the author-owned repository contains only a README;
  no implementation, data, weights, or license was verified.
- **HouseMind:** project and paper links open, but code is labeled forthcoming.
- **FPDS:** no official repository was found.
- **Blueprint-Bench (`6e9b9a62`, archived):** generation scripts and a sample
  are public; the scorer, leaderboard code, and most of the 50-apartment
  benchmark data are not in the checked repository.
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
- **Point-cloud CAD:** source implements IFC/SVG export, but no license file was
  found, wall height is fixed at 2.0 m and thickness at 0.5 m, and doors, windows,
  and stairs remain future work.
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
  wall/door/window/object serialization are implemented; no floorplan/IFC
  exporter was verified, and external CUDA/Pointcept/Sonata dependencies and
  mixed component licenses remain.
- **Text2BIM (`b71b83d0`):** agent, code-generation, IFC, and Solibri-checking
  paths are implemented; it requires Windows, Vectorworks, and Solibri licenses
  and covers early-stage components only.
- **RLVR (`cf985784`):** verifiable rewards and vLLM JSON generation are
  implemented; eight dataset-convert tests passed with Shapely available, but
  root-level pytest collection fails because `rplan_graph` is not importable
  without the dataset-convert working directory. RPLAN is request-only, no root
  license was visible, and accessibility/egress/daylight/structure/local-code
  rewards are absent.
- **LayoutGen (`ff4d01c9`):** the evaluation gate and deterministic
  dimensional/legal-rule checks are implemented; 14 tests and an offline mock
  CLI run passed, producing SVG/JSON. Live provider APIs were not run, and the
  quantitative experiment scripts and Z3 baseline are absent.
- **HypergraphFormer (`91634282`):** Qwen/LoRA generation and deterministic
  edit primitives are implemented; the checked CLI is not an autonomous LLM
  tool-calling policy, external C#/Mono/vLLM dependencies remain, and the code
  license is unresolved.
- **Text2MBL (`f0f68247`):** the Revit C# module/unit/room hierarchy and
  text/code tooling are present; this is a proof-of-concept requiring Revit, with
  no compliance checker.
- **BIMgent (`efe978f6`):** floorplan interpretation, hierarchical planning,
  and GUI-action execution are implemented; the quickstart's private clone URL
  is stale, the public repository is GPL-3.0, and Windows/Vectorworks/API/weight
  dependencies plus the unverified final journal benchmark remain.
- **MANSION (`f5126948`):** multi-floor topology, vertical-core handling, wall
  generation, and dataset artifacts are present; AI2-THOR, external assets, API
  credentials, and a patch archive remain dependencies.
- **Infinigen Indoors (`53033dd5`):** graph/constraint/simulated-annealing
  floorplan source is present, but the current branch has evolved substantially
  since CVPR 2024; versioned branches are recommended.
- **Multi-unit floorplan (`1d95680d`):** TensorFlow segmentation and polygon
  post-processing are present; MURF data are withheld and no Blender, mesh
  exporter, or 3D reconstruction module was found.
- **GALA3D (`d629e824`):** the public repository is a project site;
  code/weights require an application and carry an academic-only restriction.
- **Layout2Scene (`bd7da6ed`):** geometry, appearance, TSDF extraction,
  Blender refinement, and benchmark scripts are present; reproduction needs
  Blender, submodules, CUDA, and 8.64 GB of external weights. Python 3 compile
  checks fail in `experiment/layout2scene/exp_scene.py:125` and
  `script/data/ctrlroom/convert_layout_from_ctrlroom_format.py:143`. The README
  claims MIT, but no root license file was found at the pin.
- **TreeSearchGen (`ee963008`):** the layout/Blender/GLB pipeline exists, but
  the repository has drifted to the 2026 extension `2606.06002`, retains an
  author-machine path, needs external APIs/assets, and advertises `2503.16113`
  instead of the CVPR paper's `2503.18476`.
- **MeshPad (`c27ca976`):** addition/deletion training and the interactive
  editor are implemented; three checkpoints and submodules are external, and the
  license is non-commercial.
- **CADrawer (`d6438fa5`):** autoregressive search, CAD execution, and STL
  conversion exist; hard-coded dataset paths, a ten-item generation cap,
  identical train/validation graph lists, and no root license limit reproduction.
- **FreeMesh (`52353edd`):** tokenizer, serialization, metric, and
  post-processing code exists, but autoregressive model training/inference does
  not; the second same-name repository is only a placeholder.
- **WAFFLE (`8373f394`):** collection code is present, but advertised
  SharePoint dataset/checkpoint downloads returned empty bodies; completeness
  and downloadability remain unverified, and Wikimedia assets carry per-file
  licenses rather than one uniform repository license.
- **ModRes (`f1c5dc3a`):** the full geometry/graph/BREP tree is present; code is
  MIT, upstream ResPlan data is CC BY 4.0, and 3D geometry uses the paper's stated
  height/aperture assumptions.
- **floorcheck (`b2c7a884`):** the MIT checker and deposited generated geometry
  were verified; 131 tests passed. The proprietary solver, RPLAN-derived
  documents, and generator conditioning remain withheld; archive MSD documents
  are labeled CC BY 4.0 although the official MSD record is CC BY-SA 4.0.
- **AECV-Bench (`e6f93644`):** benchmark runners and sampled labels match the
  paper; external provider APIs are required, the current model registry has
  evolved beyond the v1 paper, and no root license was found.
- **DeepLayout:** removed `sepidsh/Housegan-data-reader` (`ff0046ea`); it is
  RPLAN-to-House-GAN++ preprocessing, not DeepLayout code.
- **House-GAN:** graph-to-room-mask source is real, but the final boxes are a
  hybrid vector output and the code carries GPLv3 research-only terms.
- **TLC-Plan (`acd9fc1f`):** two-level VQ-VAE/autoregressive vector source,
  checkpoints, and data are present; the checked entrypoint has
  constructor/checkpoint mismatches and the non-commercial GPLv3 notice names a
  different paper.
- **ChatAssistDesign (`2f0db9b6`):** official LLM designer/memory managers and
  ConDiffPlan training/editing source are present; non-commercial GPLv3,
  external data/weights, and stale README paths remain.
- **HomeWorld (`f27ac177`):** the repository has drifted materially from the
  README/assets-only `cdca1cae` pin. Floorplan, furniture, and object scripts are
  now present, and the official README links public floorplan checkpoint/data;
  no root license or root lockfile was found, and Blender, SAM 3D, Qwen-Image,
  external assets, and provider APIs remain separate dependencies.
- **Tell2Design (`938d9c02`):** T5 source and dataset tooling exist; no root
  license file was found, run/license paths are stale, `T5` scripts contain
  author-machine paths, and the dataset is CC BY-NC 4.0.
- **CC3D (`928376b3`):** the release produces an implicit density/color field
  with optional MRC extraction; no root license was found and inherited/mixed
  terms remain unresolved.
- **Vitruvio (`48043d6`):** perspective-sketch-to-mesh source is present, but
  the stack is legacy, data/weights are request-gated, and bundled mesh-fusion
  code has separate non-commercial terms. Current compatibility probes fail on
  a Python-2-style `print` statement in a bundled test and the removed `np.int`
  alias in `im2mesh/utils/binvox_rw.py`.
- **I-Design (`7bc891c7`):** multi-agent furniture/scene source is present, not
  architectural floorplan generation, and no license file was found.
- **Ctrl-Room (`60b2b935`):** source, weights, data, and inference are released;
  detailed training instructions remain pending and the repository is GPL-3.0.
  A bundled Panoformer file fails Python 3 compilation because non-UTF-8
  comments have no encoding declaration, and the panorama utility import is
  blocked by missing OpenCV in the bounded environment.
- **FloorPlanCAD (`2052d21c`):** the repository is the project website, not
  implementation; the project shut down in early 2022, annotations/site are
  CC BY-NC 4.0, and drawing copyright remains with the owners.
- **ProcTHOR (`53d5bd4c`):** procedural AI2-THOR house source is real, but it is
  simulator-scene generation rather than learned mesh/BIM generation.
- **CityDreamer (`b3acc0a5`):** official source targets outdoor city rendering,
  not interior floorplans/BIM, and carries non-commercial terms.
- **MeshGPT (`d7796dce`):** official autoregressive triangle-mesh source targets
  generic ShapeNet objects, is not text-conditioned, and uses a non-commercial
  license; the correct venue is CVPR 2024.
- **jcliu0428/awesome-building-layout-generation (`2c5d35ac`):** one 36-byte
  README and no maintained resource-list or implementation content.
- **MaskPLAN (`4af728a7`):** TensorFlow generator/inference source and processed
  arrays are present; trained checkpoints are external and the documented
  environment requires ≥24 GB GPU, ≥32 GB RAM, and ≥20 GB disk.
- **Differentiable Voronoi (`d1da6efb`):** MIT Rust/Candle optimizer and SVG/GIF
  examples are present; no training data or weights are required.
- **Interactive housing design (`43034828`):** DGL/PyTorch graph-to-mask source
  and checkpoints are present; hard-coded author paths, external LIFULL-derived
  data, and no root license reduce portability.
- **SE-VGAE (`06d3b531`):** graph VAE/VQ source and dataset are present; no
  pretrained weights were located and the code license is CC BY-NC-SA 4.0.
- **SpaceLayoutGym (`02a09c17`):** the official Gymnasium/PPO environment and
  examples are released, but training code is withheld; this pin covers both the
  2024 foundation and the 2025 Illuminating Spaces extension.
- **Text2FloorEdit (`b22d7fe9`):** author-associated two-stage diffusion source
  is present; weights are external and inherited template attribution/license
  provenance needs review.
- **TextPLAN (`cbfffb3b`):** the official repository currently contains
  documentation/preprocessing only; the advertised core `TextPLAN/*.py`
  implementation is absent and preprocessing imports a missing decoder.
- **Plan-VAE+GA+DiT (`f7efa029`):** companion VAE/DiT source exists, but weights,
  full training pipeline, refined data, and the core GA optimizer are
  withheld/on request; CC BY-NC 4.0.
- **MCP4IFC (`62154932`):** paper-era Blender/Bonsai MCP tools and guarded
  IfcOpenShell execution are implemented; the successor
  `Show2Instruct/bonsai-mcp` is at `12cf135f`, and external MCP/LLM clients
  remain required.
- **BIBIMBAP (`88ad8449`):** 100 deterministic IFC CRUD tasks and agent
  execution source are present; MIT code, CC-BY-4.0 data, and provider APIs are
  separate dependencies.
- **IfcGym (`ea9f5dab`):** replayable CodeAct sandbox, four checkers, and
  SFT/GRPO source are present; Apache-2.0 code, external datasets, Python
  3.12/IfcOpenShell/vLLM/verl, and GPU resources remain required.
- **FloorplanQA (`fd59dd0d`):** symbolic layout/question generators and
  clearance-aware path code are present; MIT code, indirectly linked layout
  data, and optional image-generation APIs remain external.
- **SceneCritic (`99f287ac`):** symbolic semantic/geometric evaluator and
  refinement signals are implemented; no root license was found and SceneOnto
  generation needs external datasets.
- **BuildingBlock (`1b5edf44`):** the official release covers Stage 1 only;
  original Stage 2 is proprietary and code/data carry non-commercial terms. The
  generation CLI imports `turtle.color` in `BuildingBlock/scripts/utils.py:2`,
  so the bounded `--help` probe failed without `python3-tkinter`.
- **Layout-guided SceneCraft (`33cc5f8b`):** training/inference source is
  present; checkpoints/processed layouts are external, and this NeurIPS 2024
  work is distinct from the ICML 2024 Blender-code SceneCraft.
- **SpatialGen (`677c1168`):** training/inference and public weights exist; the
  full dataset is gated, model terms are mixed/non-commercial, and one script
  retains an internal absolute checkpoint path.
- **Top2Pano (`574295ab`):** panorama/occupancy generation source exists;
  external ControlNet/checkpoint/data dependencies and no root license remain.
- **ShellMaker (`61ff29fe`):** full and offline shell-generation paths exist;
  TRELLIS.2, 24 GB VRAM, APIs, and roughly 25 GB external textures are required.
- **Cloud2BIM (`v1.02` = `de725bd9`):** the paper-era tag implements
  slab/wall/opening/zone extraction and IFC export; its README says GPL-3.0 with
  no LICENSE file, while current master is MIT and adds a post-paper PTv3
  module.
- **BIMStruct3D/PyStruct3D (`fcbe3070`):** the official supporting library
  covers geometry, preprocessing, metrics, and I/O; no complete
  segmentation/topology/IFC-export pipeline was verified.
- **fpvec-lab (`b4b4a169`):** MIT emit-vs-detect metrics and ResPlan-FP builders
  are present; 21 core tests passed, while the renderer test was blocked by
  missing OpenCV and the full optional environment was not completed.
- **ResBIM (`6e7e26fd`):** MIT repository and project describe 1,000+ paired
  RVT/plan/point-cloud samples; the full dataset/source are external and known
  opening/range/collision failure cases remain.
- **CAGE (`11cf0d95`):** edge-centric reconstruction source and checkpoints
  exist; MIT plus Commons Clause restricts commercial use and
  RoomFormer-derived data/compiled operations remain dependencies.
- **PolyGraph (`a4c226a5`):** guided wall-point and graph-optimization source
  exists; no license was found and README commands/filenames are stale.
- **FloorSAM (`3088ca6b`):** the repository contains only a README and one-byte
  placeholder; code is announced for after acceptance, so no implementation or
  license is claimed.
- **Hypergraph carbon/space-use model (`fe049f1c`):** MIT C#/Rhino fitting and
  evaluation source is present; Windows/Rhino 7/ClimateStudio/Python and tracked
  binaries remain dependencies.
- **SLABIM (`d4cfc0b5`):** GPL-3.0 repository and tutorial scripts are present;
  BIM/SLAM data are on unverified SharePoint downloads and no separate dataset
  license was stated.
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
