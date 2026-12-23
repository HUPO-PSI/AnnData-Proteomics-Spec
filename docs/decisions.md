# Decisions

Decision log of the PSI-AI Quant Subgroup for the AnnData-Proteomics specification. One entry
per non-trivial decision, newest first. An accepted entry is never edited; a later entry
supersedes it.

## ADR-007 — Validator and core library live in this repository
**Date:** 2026-12-15
**Status:** Accepted
**Context:** The roadmap left the location of the validator and the core library open: this
repository or a sibling. The LinkML schema already has a home here at `schema/`, and the
validator is built at the hackathon, so it needs a repository before then.
**Decision:** The validator and the core library (LinkML schema, generated models, read and
write helpers) live in this repository. The CV access library is not covered by this decision.
**Alternatives considered:**
- A sibling repository per component — separates the ratified text from the tooling, the
  pattern mzQC follows with pymzqc, but more repositories for a small subgroup to maintain and
  keep in sync.
**Rationale:** One repository to point hackathon participants at; specification, schema and
validator version together.
**Trade-offs:** Python packaging and CI live in a specification repository, and the text and
the code share one tag history. Package name and layout are decided when the library is
started (#14).

## ADR-006 — Quantification CV terms live in the PSI-MS CV with `MS:` accessions
**Date:** 2026-12-15
**Status:** Accepted
**Context:** The roadmap planned a separate `PSI-Quant-CV` repository with its own tagged OWL
release, and the accession prefix was a one-way door to be fixed before the first tag (#13).
T. Claeys advised following the PSI-MS prefixes as in the other applications of the ontology.
**Decision:** There is no separate repository or release. Terms authored in WebProtégé are
submitted to `HUPO-PSI/psi-ms-CV` by pull request and receive `MS:` accessions. The validator
pins a PSI-MS release. #13 changes from "tagged release" to "pull request to psi-ms-CV".
**Alternatives considered:**
- Own repository and a new PSI prefix — the subgroup controls release cadence, but a new
  prefix must be registered, tools must load a second CV, and quantification terms would split
  across two vocabularies.
**Rationale:** PSI-MS is where producers and validators already resolve terms; one CV to pin.
**Trade-offs:** Release cadence is PSI-MS's. A term must pass PSI-MS review before the
validator can require it.

## ADR-005 — Specification text licensed CC-BY 4.0
**Date:** 2026-12-15
**Status:** Accepted
**Context:** Sibling PSI specifications differ: mzPeak uses CC-BY-ND 4.0, mzQC uses CC-BY 4.0.
**Decision:** CC-BY 4.0.
**Alternatives considered:**
- CC-BY-ND 4.0 — forbids derivative texts. T. Claeys notes the ND clause on mzPeak was a
  mistake, not PSI policy.
**Rationale:** Matches PSI practice and permits translations and derived documentation.
**Trade-offs:** Derivative specifications may be published, which PSI accepts.

## ADR-004 — Core is a single-modality protein artifact; other modalities are profiles
**Date:** 2026-12-15
**Status:** Accepted
**Context:** Schema 0.5.0 defines five feature modalities and a multi-modality `.h5mu` shape,
and profiles are defined by subtraction from the full schema. The Conformance chapter (#11)
needs a named core.
**Decision:** The core conformance level is a single-modality protein `.h5ad`. The peptide,
peptidoform, peptidoform ion and site modalities, and the multi-modality `.h5mu`, are profiles
(extensions).
**Alternatives considered:**
- Core is the full schema — every producer would have to implement every modality.
- Core is protein plus peptide — most tools read both, but not every producer emits a
  peptide table.
**Rationale:** Every producer emits a protein-level table and most downstream tools read it.
This is also how the schema was built: v0.1.0 covered protein only and each later minor
version added one modality.
**Trade-offs:** An ion-only artifact, as DIA engines emit, is not core-conformant; its
requirement levels are defined in the ion profile, where the feedback in #26 lands.

## ADR-003 — SDRF-derived `obs` columns stay in the specification
**Date:** 2026-12-15
**Status:** Accepted
**Context:** About thirty `obs` sample-metadata columns derive from SDRF-Proteomics. The
question was whether to keep them in the specification or delegate them to SDRF-Proteomics
through the mapping rule. The first-cut default was to keep them and flag the question as a
profile candidate.
**Decision:** The columns stay in the specification as a direct import of the SDRF-Proteomics
metadata elements, with a link to the SDRF file (`uns.sdrf_file`). Not a profile candidate.
**Alternatives considered:**
- Delegate entirely: `obs` carries row identity only and the SDRF file carries the metadata —
  every consumer needs the SDRF file and a join before it can filter samples.
- Keep the 0.5.0 columns as the schema's own fields — diverges from SDRF naming and duplicates
  validation.
**Rationale:** Sample metadata travels with the matrix, and naming and validation authority
stay with SDRF.
**Trade-offs:** The column-level mapping that implements this (names, requirement levels,
which validator checks them; see #27) is decided separately and will be a schema minor
version, not part of 0.5.1.

## ADR-002 — Rename MIAPE-AnnData to AnnData-Proteomics
**Date:** 2026-12-15
**Status:** Accepted
**Context:** The schema carried "MIAPE" in its name although the document is a Recommendation
(ADR-001). The repository is already named AnnData-Proteomics-Spec. T. Claeys suggested
dropping MIAPE from the title.
**Decision:** "AnnData-Proteomics" everywhere in this repository: the document title, the
`schemas/` path, and the `uns` key `miape_anndata_spec`, renamed `anndata_proteomics_spec`
and shipped as schema 0.5.1. It is a working title until the subgroup picks a final name. The
citations of the PSI MIAPE modules (MIAPE-MSI and siblings) in the provenance section are
unchanged.
**Alternatives considered:**
- Rename the title only and keep the key and path — two names in circulation.
- Keep "MIAPE-AnnData" as the name of the core conformance level — a second name to explain.
**Rationale:** One name, applied before the LinkML schema (#14) and the hackathon converters
exist.
**Trade-offs:** The six producers emitting 0.5.0 change one key; validators accept the old key
with a WARNING for the 0.5 series. External links to the old path break. PR #25 needs a rebase.

## ADR-001 — The document is a PSI Recommendation, not a MIAPE module
**Date:** 2026-12-15
**Status:** Accepted
**Context:** PSI Document Process v1.1.2 distinguishes Informational, MIAPE and Recommendation
documents. A MIAPE module is a reporting guideline accompanied by three experiment
descriptions; a Recommendation is a data format accompanied by a schema, three instance files
and a reference implementation. The working title suggested MIAPE.
**Decision:** Recommendation.
**Alternatives considered:**
- MIAPE — continuity with the working title, but the wrong template and the wrong supplementary
  requirements for a data format.
**Rationale:** The deliverable is a data format.
**Trade-offs:** The submission needs three instance files and a reference implementation
(#15, #16) rather than experiment descriptions.
