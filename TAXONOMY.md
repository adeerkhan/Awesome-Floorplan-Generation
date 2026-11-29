# Taxonomy

Floorplan research crosses two different dimensions: **what is produced** and
**how it is produced**. This index keeps those dimensions separate. A diffusion
model can generate a raster image, a vector graph, or a 3D layout; placing it in
only one box hides that distinction.

## Axis 1 — Task and representation

| Family | Input examples | Output examples | Primary question |
|---|---|---|---|
| 2D raster generation | Boundary, room programme, text, partial image | Pixel floorplan image | Does the model produce a plausible and controllable plan image? |
| 2D vector/graph generation | Boundary, adjacency, room list, text | Walls, polygons, room graph | Does the output preserve geometry, topology, and semantics? |
| Reconstruction/vectorization | Drawing, scan, photo, point cloud, BIM | Vector plan, room graph, BIM elements | Can observed geometry be recovered as editable data? |
| 3D layout/building generation | 2D plan, graph, text, sketch | Extruded layout, building shell, structured 3D scene | Can a plan become coherent 3D geometry? |
| 3D mesh/asset generation | Text, image, primitive layout, partial mesh | Mesh, B-rep, textured scene | Can detailed geometry be generated with valid topology? |
| Editing and completion | Partial plan, constraints, instructions | Completed/revised plan or scene | Can a method preserve existing structure while changing part of it? |
| Optimization and performance | Programme, constraints, objectives | Ranked or optimized layouts | Can hard constraints and design objectives be handled explicitly? |

A paper can appear in more than one row when it genuinely spans tasks. Its
canonical record lists all applicable tags.

### Output-contract tags

Use one or more of these in addition to the task row:

- `raster` — pixel/mask floorplan image
- `vector` — editable polygons, lines, or room/door graph
- `mesh` — triangle mesh or point cloud
- `b-rep` — boundary-representation CAD solid
- `implicit` — neural field, occupancy field, or radiance field
- `simulator` — scene JSON, Unity/AI2-THOR environment, or similar runtime data
- `code` — executable Blender/Infinigen/other procedural program

These tags prevent “3D generation” from collapsing editable geometry, renderable
fields, simulator scenes, and code into one category.

## Axis 2 — Method family

### Procedural generation

- **Rule-based:** grammars, shape grammars, splitting rules, templates, parametric
  scripts, and constraint-programming pipelines.
- **Optimization-based:** stochastic search, evolutionary algorithms, mixed
  integer programming, simulated annealing, and energy minimization.
- **LLM-based:** language-to-layout, program synthesis, tool-using agents,
  retrieval-augmented generation, and multi-agent constraint repair.

### Neural generation

- **2D raster models:** CNNs, GANs, VAEs, diffusion, and image transformers.
- **2D vector/graph models:** graph neural networks, graph diffusion,
  autoregressive sequence models, and discrete diffusion.
- **3D parameter/layout models:** scene parameters, scene graphs, object
  arrangements, and layout transformers.
- **3D geometry models:** mesh transformers, B-rep diffusion, neural fields,
  voxels, Gaussian splatting, and primitive-based generation.

### Reconstruction and conversion

- **Raster-to-vector:** line extraction, semantic segmentation, polygonization,
  and graph induction.
- **Image/sketch-to-plan:** floorplan recognition, structural reconstruction, and
  vector-floorplan generation.
- **Scan-to-plan/BIM:** point-cloud or RGB-D reconstruction to architectural
  primitives and editable models.
- **2D-to-3D:** plan extrusion, room/scene assembly, mesh generation, and
  texture or appearance generation.

## Supporting collections

- **Datasets and benchmarks:** real/synthetic plans, building complexes, 3D
  houses, meshes, scans, and language annotations.
- **Evaluation:** geometric validity, topology, accessibility, diversity,
  controllability, architectural quality, performance, and human judgment.
- **Applications:** residential, commercial, housing, renovation, embodied AI,
  robotics, and urban design when floorplans remain central.

## Inclusion rule

Include a work when a floorplan, room layout, building plan, or plan-derived 3D
geometry is a primary input, output, or intermediate representation. Generic
image generation, object placement without a meaningful plan, and city-scale
work with no floorplan component are adjacent rather than core.

## Reference-model adaptation

The hierarchy follows the organizational pattern of
[`hzxie/Awesome-3D-Scene-Generation`](https://github.com/hzxie/Awesome-3D-Scene-Generation):
methods first, then datasets, then tasks/applications. This repository adds a
separate task/representation axis and a verification record for each paper and
repository.
