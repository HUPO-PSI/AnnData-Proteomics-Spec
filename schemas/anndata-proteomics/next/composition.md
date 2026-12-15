# Composing AnnData-Proteomics specifications

**Next draft · schema reference.** A protein matrix can conform to the core alone. A producer that also reports per-run confidence declares the confidence specification. A reader can then tell which definitions and checks apply, even if the core and confidence specifications have changed at different times.

The [process decision in #6](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/6) assigns a single protein `.h5ad` to the core. Other levels and multi-modality storage are extensions. A level extension supplies the identity rule for its own features. An ion-only artifact therefore needs no artificial protein matrix.

## Declaration

| Location | Requirement |
| --- | --- |
| `uns["specs"]` | MUST be a non-empty one-dimensional array of strings on the AnnData object for `.h5ad` or the MuData root for `.h5mu`. One declaration covers the whole artifact. |
| Each entry | MUST contain a specification identifier, one ASCII space and an exact [semantic version](https://semver.org/). Identifiers are case-sensitive and match `[a-z][a-z0-9_]*`. No ranges or implicit latest versions. |
| Membership | MUST include `core` exactly once. Each identifier MAY occur only once. Order has no meaning. |
| `uns["level"]` | MUST identify the modality for a single matrix. For MuData the root level MUST be `multi` and each component's level MUST equal its modality key. |
| Scope | Declare each non-protein level present and the `multi` extension for MuData. A measurement specification applies to the modalities that carry its fields. At least one applicable field MUST be present for each declared measurement specification. |

The document version identifies the rules for reading the declaration. It does not select a version of any component. Files written against [0.5.0](../../miape-anndata/0.5.0/schema.md) retain that version's validation rules. Absence of `specs` on an old file is not a claim of core-only conformance.

## What a specification owns

Each specification publishes an identifier, a version, its applicable levels, its field table, any required specifications and compatible versions, and its validation rules. A new version changes only the specification that owns the rule. A component cannot relax a requirement from another component. Conflicting requirements make the combination invalid.

| Component | Scope and checks |
| --- | --- |
| `core` | One observation identifier per row, one feature identifier per column and an observation × feature quantity matrix `X`. Both axes MUST be unique and non-empty. `X` MUST be dense float32 or float64 with `NaN` for missing quantities. Every layer MUST align to both axes. The protein key is `protein_group` and MUST equal the feature index. Direct SDRF import and the link to the source remain common observation rules across levels. |
| `peptide`, `peptidoform`, `peptidoform_ion`, `site` | Each level defines its own feature key, required identity fields and quantity rules. The corresponding extension replaces only the protein-specific identity rule for that level. For example, the ion key is `precursor_id` and the ion table requires `sequence`. |
| `multi` | Two or more modalities with the same ordered observation index. Check the [MuData linkage rules](../../miape-anndata/0.5.0/schema.md#mudata-composition) using the keys from the declared levels. Each component MUST satisfy its own level's rules. |
| `confidence` | Per-observation `qValue` or `pep` layers. Each observed probability MUST be in [0, 1]. An experiment-wide score cannot satisfy this declaration. |
| `chromatography` | Per-observation `rt_second` in seconds. Observed times MUST be finite and non-negative. |
| `fasta` | One or more of `gene_name`, `description` and `fasta_organisms` on features. Check alignment and the applicable level's annotation rules. |
| `provenance` | A record of the operations producing the quantities, with the [transformation fields](../../miape-anndata/0.5.0/schema.md#quantification_provenance) and references to the matrices actually used. |

A producer MAY omit an optional component and its fields. A producer that writes a component's reserved fields MUST declare that component. Additional engine-native fields do not activate a component or satisfy its requirements. Sample metadata follows the [direct import decision](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/4#issuecomment-7132189397) independently of the optional components. SDRF template versions remain separate from `specs`.

## Worked declarations

These excerpts show the declaration and level only. Version numbers are illustrative. They do not assign release numbers.

A single protein matrix with no optional components:

```json
{"level": "protein", "specs": ["core 1.0.0"]}
```

An ion matrix with a q-value layer and retention times. An update to chromatography alone leaves the other three pins unchanged.

```json
{
  "level": "peptidoform_ion",
  "specs": [
    "core 1.0.0",
    "peptidoform_ion 1.0.0",
    "confidence 1.0.0",
    "chromatography 1.1.0"
  ]
}
```

A protein and peptide MuData file with recorded transformations. The protein identity rule comes from the core.

```json
{"level": "multi", "specs": ["core 1.0.0", "multi 1.0.0", "peptide 1.0.0", "provenance 1.0.0"]}
```

## Validation

| Check | Result |
| --- | --- |
| Missing core, malformed entry, duplicate identifier, missing dependency, incompatible versions or level mismatch | Error. Report the offending identifier or missing declaration. |
| Unknown identifier or unavailable exact version | Report the unresolved entry. A reader MAY inspect known components. A validator MUST NOT claim full conformance. |
| All entries resolved | Check the union of the declared tables, including shared axis and cross-modality constraints. A failed MUST is an error. A failed SHOULD is a warning. |
| Optional component absent with none of its fields present | Skip that component's checks. |
| Required checks complete with no errors | The artifact conforms to the declared combination. Report the exact versions checked and any warnings. |

For example, removing `confidence 1.0.0` while retaining `qValue` is an error. Removing both the declaration and all confidence layers is valid. Listing `confidence 1.0.0` and `confidence 1.1.0` together is an error even if the two versions accept the same values.

## Decision record · proposed in [#28](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/28)

[The original profile proposal](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/11) starts with the full schema and lists exemptions. Composition starts with the core and names the additional checks the producer can support. It preserves the agreed protein baseline and lets a new measurement evolve independently. The cost is that validators must resolve exact versions and report any they cannot check. The declaration follows the precedent of [versioned SDRF templates](https://github.com/bigbio/sdrf-templates).
