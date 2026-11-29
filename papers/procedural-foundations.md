# Procedural and optimization foundations

These works predate the current deep-generative wave. They establish the graph,
shape-grammar, subdivision, treemap, stochastic-optimization, and procedural
architecture lineages that later learned methods build on.

Checked 2026-11-28.

| ID | Year | Venue | Method | Input → output | Paper | Project | Repo | Verification |
|---|---|---|---|---|---|---|---|---|
| FOUND-001 | 1976 | *Environment and Planning B: Planning and Design* 3(1):37–70 | Exhaustive topology + dimensioning/optimization | Adjacency and rectangular boundary → rectangular floorplans | [DOI](https://doi.org/10.1068/b030037) | not found | not found | Metadata + abstract |
| FOUND-002 | 1980 | *Environment and Planning B: Planning and Design* 7(3):343–351 | Shape grammars | Shape rules → spatial form | [DOI](https://doi.org/10.1068/b070343) | not found | not found | Metadata |
| FOUND-003 | 2010 | *ACM Transactions on Graphics* 29(6); also SIGGRAPH Asia 2010 | Bayesian program synthesis + stochastic optimization | High-level requirements → floorplans → complete 3D buildings | [Journal DOI](https://doi.org/10.1145/1882261.1866203) | [Project](https://vladlen.info/publications/computer-generated-residential-building-layouts/) | not found | Metadata + abstract + project page |
| FOUND-004 | 2010 | *International Journal of Computer Games Technology* 2010:1–10 | Squarified treemaps | Hierarchical room semantics → real-time floorplans | [DOI](https://doi.org/10.1155/2010/624817) | [OA PDF](https://downloads.hindawi.com/journals/ijcgt/2010/624817.pdf) | not found | Metadata + abstract |
| FOUND-005 | 2015 | *ACM Transactions on Graphics* 34(4):1–12 | CGA++ grammar language | Shape rules and events → procedural architecture | [DOI](https://doi.org/10.1145/2766956) | not found | not found | Metadata + abstract |

## Scrutiny notes

- **DOI versions:** the journal article is
  `10.1145/1882261.1866203`; the SIGGRAPH Asia proceedings record is
  `10.1145/1882262.1866203`. Crossref lists legacy
  `10.1145/1866158.1866203` as an alias of the proceedings record. They are one
  study; the journal DOI is used here.
- **Pipeline:** the Merrell project page confirms Bayesian network → architectural
  program → stochastic floorplan optimization → 3D building. No official source
  repository was identified in the checked page or search.
- **Scope:** CGA++ is architectural procedural modeling broadly, not a
  floorplan-only method. It is included as foundational context.
- **Not found** means no primary project/code link was identified in the stated
  search boundary; it does not prove none exists.

All five works are published. No retraction or expression-of-concern notice was
identified in the checked metadata on 2026-11-28.

## Sources

- Crossref: <https://api.crossref.org/works/10.1068/b030037>,
  <https://api.crossref.org/works/10.1068/b070343>,
  <https://api.crossref.org/works/10.1145/1882261.1866203>,
  <https://api.crossref.org/works/10.1145/1882262.1866203>,
  <https://api.crossref.org/works/10.1155/2010/624817>,
  <https://api.crossref.org/works/10.1145/2766956>
- OpenAlex: <https://api.openalex.org/works/doi:10.1145/1866158.1866203>,
  <https://api.openalex.org/works/doi:10.1155/2010/624817>
- Project: <https://vladlen.info/publications/computer-generated-residential-building-layouts/>
