# Procedural and optimization foundations

Date: 2026-11-28. Question: which pre-deep-learning works establish the
rule-based, graph, optimization, and procedural building-layout lineages?

## Search and retrieval record

| Work | Endpoint | Result / depth |
|---|---|---|
| Mitchell, Steadman, Liggett (1976) | `https://api.crossref.org/works/10.1068/b030037` | Metadata and abstract; verified |
| Stiny (1980) | `https://api.crossref.org/works/10.1068/b070343` | Metadata; verified |
| Merrell, Schkufza, Koltun (2010) | `https://api.openalex.org/works/doi:10.1145/1866158.1866203` | Metadata and abstract; verified |
| Merrell et al. legacy proceedings DOI | `https://api.crossref.org/works/10.1145/1866158.1866203` | First 429; retry resolved to proceedings DOI `10.1145/1882262.1866203`, with `10.1145/1866158.1866203` as alias; journal DOI `10.1145/1882261.1866203` checked separately |
| Merrell project | `https://vladlen.info/publications/computer-generated-residential-building-layouts/` | Project page and abstract read; verified |
| Marson and Musse (2010) | `https://api.openalex.org/works/doi:10.1155/2010/624817` | Metadata and abstract; verified |
| Marson and Musse canonical DOI | `https://api.crossref.org/works/10.1155/2010/624817` | First 429; retry succeeded; metadata and abstract |
| Schwarz and Müller (2015) | `https://api.crossref.org/works/10.1145/2766956` | Metadata and abstract; verified |

## Candidate entries

| ID | Year | Venue | Method | Input → output | Paper | Project | Repo | Status |
|---|---|---|---|---|---|---|---|---|
| FOUND-001 | 1976 | *Environment and Planning B* 3(1):37–70 | Exhaustive topological arrangements + dimensioning/optimization | Adjacency + rectangular boundary → rectangular floorplans | [DOI](https://doi.org/10.1068/b030037) | not found | not found | Metadata + abstract |
| FOUND-002 | 1980 | *Environment and Planning B* 7(3):343–351 | Shape grammars | Shape rules → spatial form | [DOI](https://doi.org/10.1068/b070343) | not found | not found | Metadata |
| FOUND-003 | 2010 | *ACM Transactions on Graphics* 29(6); also SIGGRAPH Asia 2010 | Bayesian program synthesis + stochastic optimization | High-level requirements → floorplans → 3D buildings | [Journal DOI](https://doi.org/10.1145/1882261.1866203) | [Project](https://vladlen.info/publications/computer-generated-residential-building-layouts/) | not found | Metadata + abstract + project |
| FOUND-004 | 2010 | *International Journal of Computer Games Technology* 2010:1–10 | Squarified treemaps | Hierarchical room semantics → real-time floorplans | [DOI](https://doi.org/10.1155/2010/624817) | Publisher OA PDF | not found | Metadata + abstract |
| FOUND-005 | 2015 | *ACM Transactions on Graphics* 34(4):1–12 | CGA++ grammar language | Shape rules/events → procedural architecture | [DOI](https://doi.org/10.1145/2766956) | not found | not found | Metadata + abstract |

## Scrutiny findings

- Merrell et al. has a journal DOI `10.1145/1882261.1866203` and a proceedings
  DOI `10.1145/1882262.1866203`. Crossref lists legacy
  `10.1145/1866158.1866203` as an alias of the proceedings record. They are one
  study; the curated table uses the journal DOI and records the other forms.
- The Merrell project page confirms the full pipeline: Bayesian network →
  architectural program → stochastic floorplan optimization → complete 3D
  building. No source repository was identified in the checked page or search.
- Marson and Musse is a direct rule/algorithmic floorplan precursor: the abstract
  explicitly adapts squarified treemaps to semantic house-floorplan generation.
- Schwarz and Müller's CGA++ is architectural procedural modeling more broadly;
  include it as foundational context, not as a floorplan-only method.

## Negative coverage

- Searches for code repositories accompanying Merrell, Marson, and CGA++ returned
  no verified official source repository. This is a bounded `not found`, not
  proof that no implementation exists.
- No full-text section claims are made for Stiny; only metadata was read.
