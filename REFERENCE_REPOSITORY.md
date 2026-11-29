# Organizational reference

Studied: [`hzxie/Awesome-3D-Scene-Generation`](https://github.com/hzxie/Awesome-3D-Scene-Generation)
at commit [`3fb2f78b7084f8e681407877c729b3af8323d443`](https://github.com/hzxie/Awesome-3D-Scene-Generation/tree/3fb2f78b7084f8e681407877c729b3af8323d443).

The repository was cloned and its `README.md` was read directly. The observations
below refer to that snapshot.

## Conventions adopted

| Reference convention | Source location | Use here |
|---|---|---|
| Hierarchical method taxonomy | [`README.md:65-223`](https://github.com/hzxie/Awesome-3D-Scene-Generation/blob/3fb2f78b7084f8e681407877c729b3af8323d443/README.md#L65-L223) | Procedural and neural method families with nested subfamilies. |
| Rule-based, optimization, LLM split | [`README.md:67-137`](https://github.com/hzxie/Awesome-3D-Scene-Generation/blob/3fb2f78b7084f8e681407877c729b3af8323d443/README.md#L67-L137) | Preserved for procedural generation. |
| Neural representation split | [`README.md:223-323`](https://github.com/hzxie/Awesome-3D-Scene-Generation/blob/3fb2f78b7084f8e681407877c729b3af8323d443/README.md#L223-L323) | Adapted to raster, vector/graph, 3D layout, and mesh outputs. |
| Paper table columns | [`README.md:71-72`](https://github.com/hzxie/Awesome-3D-Scene-Generation/blob/3fb2f78b7084f8e681407877c729b3af8323d443/README.md#L71-L72) | Year, venue, method, paper, project, and repository. |
| Dataset section | [`README.md:587-645`](https://github.com/hzxie/Awesome-3D-Scene-Generation/blob/3fb2f78b7084f8e681407877c729b3af8323d443/README.md#L587-L645) | Separate dataset and benchmark collection. |
| Tasks/applications section | [`README.md:647-776`](https://github.com/hzxie/Awesome-3D-Scene-Generation/blob/3fb2f78b7084f8e681407877c729b3af8323d443/README.md#L647-L776) | Applications retained only when floorplans are central. |
| Issue/PR contribution route | [`README.md:778-780`](https://github.com/hzxie/Awesome-3D-Scene-Generation/blob/3fb2f78b7084f8e681407877c729b3af8323d443/README.md#L778-L780) | Corrections and additions through issues and pull requests. |

## Differences

- Tasks and output representations are classified independently from methods.
- Reconstruction and conversion are first-class families, not downstream notes.
- Each link has a verification status and read depth.
- Code claims require source inspection; a README badge is not enough.
- Search endpoints and inaccessible sources are recorded.
- Citation counts are omitted from the main tables; when reported, the index and
  check date are named.
- The reference repository's image/video generation sections are not copied
  wholesale. Here, image conditioning appears under raster generation or
  reconstruction; video-only work is adjacent unless a floorplan is central.

## Secondary survey resource

The 2025 review *Computer-Aided Layout Generation for Building Design* links
[`jcliu0428/awesome-building-layout-generation`](https://github.com/jcliu0428/awesome-building-layout-generation).
It was cloned at commit
[`2c5d35ac8059012bf4adc4ae2f4be3e95b04a3cb`](https://github.com/jcliu0428/awesome-building-layout-generation/tree/2c5d35ac8059012bf4adc4ae2f4be3e95b04a3cb).
The checked repository contains only a README with the project title, so it is
recorded as a verified link but not used as a populated taxonomy reference.
