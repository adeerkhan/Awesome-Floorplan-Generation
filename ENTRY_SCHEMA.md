# Entry schema

Every curated entry uses the same evidence fields. Blank means **not checked**;
it does not mean **does not exist**.

## Required fields

| Field | Meaning |
|---|---|
| `ID` | Stable local identifier, for example `FP-001`. |
| `Year` | Publication year, with online-first date noted when different. |
| `Venue` | Journal, conference, workshop, or preprint server. |
| `Method` | Short method name; use the paper's name when available. |
| `Task` | One or more taxonomy task tags. |
| `Representation` | Input → output representation, for example raster → vector graph. |
| `Output contract` | Editable vector, raster, mesh/B-rep, implicit field, simulator scene, executable code, or other explicit form. |
| `Paper` | DOI, versioned arXiv identifier, or verified publisher URL. |
| `Project` | Official project page, or `not found`. |
| `Repo` | Official source repository, or `not found`. |
| `Metadata status` | `verified`, `partial`, `blocked`, or `unverified`. |
| `Project status` | Whether the project URL was opened. |
| `Code status` | Whether source was inspected, and what was checked. |
| `Release scope` | Full, partial, dataset-only, development-branch-only, or unverified; list missing weights/data/assets. |
| `Read depth` | `metadata`, `snippet`, `abstract`, `section`, `full`, `pdf-page`, or `table`. |
| `Notes` | Reproduction risks, mismatches, missing assets, and caveats. |

## Status definitions

- **verified:** the named source or repository was opened and the specific claim
  was checked there.
- **partial:** metadata or a limited section was checked; a claim needs more text
  or code inspection.
- **blocked:** the source could not be accessed or is paywalled.
- **unverified:** a link is recorded as a lead but has not been checked.
- **not found:** no primary link was identified in the stated search boundary. It
  is not proof that no project or code exists.

## Repository scrutiny levels

1. **Link checked:** repository resolves and identifies the paper or method.
2. **README checked:** claimed components, datasets, and usage were read.
3. **Source checked:** named implementation files were opened and tied to the
   paper's method.
4. **Reproduction checked:** setup or tests were actually run.

Do not report level 3 or 4 for a README-only inspection. Record the commit or
release inspected. A repository can be official but incomplete, outdated, or
different from the paper; those are findings, not reasons to hide the link.

## Source identity

Deduplicate on DOI or bare arXiv ID. Keep the highest arXiv version actually read
in notes. Link a preprint and its journal version as one work. Citation counts
must name the index and check date; never average counts from different indexes.
