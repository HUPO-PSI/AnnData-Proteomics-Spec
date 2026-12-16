# Peptidoform ion (precursor)

**Next draft · schema reference.** This section replaces the [0.5.0 peptidoform ion table](../../miape-anndata/0.5.0/schema.md#peptidoform-ion-modality) and its entries in the index, linkage, per-feature confidence and layer rules. It applies to the `peptidoform_ion` modality in either AnnData or MuData. The modality name stays the same.

A column of `X` represents a peptidoform in one charge state. Its sequence and charge are properties of the column. Confidence and retention time can differ between observations of that same column.

## Feature identity and annotation

| `var` field | Requirement | Value and checks |
| --- | --- | --- |
| `peptidoform_ion` | MUST | Unique, non-empty ProForma 2.1 peptidoform with charge suffix `/z`. The string MUST equal `var.index` at the same position. Keep engine-specific identifiers in separate columns. |
| `sequence` | MUST | Bare amino acid sequence of the ion. If a peptide modality is present, the value MUST resolve to its `var.index`. |
| `charge` | SHOULD | Positive integer. If present, MUST agree with the charge in `peptidoform_ion`. |
| `peptidoform` | MUST with a peptidoform modality, otherwise SHOULD | ProForma string without the charge suffix. If the modality is present, the value MUST resolve to its `var.index`. |
| `protein_group` | MUST with a protein modality, otherwise SHOULD | Nullable string identifying the protein group used for quantification. Each non-null value MUST resolve to the protein modality's `var.index` when that modality is present. |
| `protein_ids` | SHOULD | All matching protein accessions as non-empty, semicolon-separated tokens without whitespace. An assignment to one group can coexist with matches to several proteins. |

An ion-only file needs no parent modality. In MuData, use the keys above for the corresponding relationships in the [feature linkage](../../miape-anndata/0.5.0/schema.md#varp-cross-modality-feature-linkage). Preserve the distinction between an unassigned ion and a broken reference to a group.

### Optional FASTA annotations

| `var` field | Requirement | Value |
| --- | --- | --- |
| `gene_name` | MAY | Gene name from the matched FASTA entry |
| `protein_description` | MAY | Protein description from the FASTA header |
| `protein_organism` | MAY | Source organism from the FASTA header |

Each cell is a string or null. If several accessions match and a single value cannot be assigned unambiguously, leave that cell null. The organism here describes the matched sequence. Sample organism belongs in `obs`.

## Quantity and observation-level measurements

The [matrix rules](../../miape-anndata/0.5.0/schema.md#x-matrix-layers) apply. Each layer below MUST be a dense float32 or float64 matrix in the same observation and precursor order as `X`. Use `NaN` for missing values. A missing score does not imply a missing intensity.

| Location | Requirement | Value and checks |
| --- | --- | --- |
| `X` | MUST | Primary quantity, observations × precursors |
| `layers["intensity"]` | MUST | Unmodified engine intensities. This is the precursor modality's input to the transformation chain, including when `X` holds processed values. |
| `layers["q_value"]` | MAY | Per-observation precursor q-value in [0, 1], e.g. DIA-NN `Q.Value` or Spectronaut `EG.Qvalue` |
| `layers["pep"]` | MAY | Per-observation posterior error probability in [0, 1], on the linear probability scale |
| `layers["retention_time"]` | MAY | Observed retention time in seconds, finite and non-negative when present |

An experiment-wide q-value such as DIA-NN `Global.Q.Value` MUST NOT be copied down the observation axis. A producer with only a global score omits the observation-level layer. The missingness and transformation rules that refer to `layers["raw"]` refer to `layers["intensity"]` for this modality.

## Example

Two runs quantify the same precursor. The second run lacks a PEP. Both intensity values and the measured retention times remain available. `null` in this illustration represents a floating-point `NaN` on disk.

```json
{
  "obs_index": ["run1", "run2"],
  "var_index": ["PEPTIDE/2"],
  "var": {
    "peptidoform_ion": ["PEPTIDE/2"],
    "sequence": ["PEPTIDE"],
    "charge": [2],
    "peptidoform": ["PEPTIDE"],
    "protein_group": ["group_7"],
    "protein_ids": ["P12345"]
  },
  "X": [[1400.0], [920.0]],
  "layers": {
    "intensity": [[1400.0], [920.0]],
    "q_value": [[0.003], [0.018]],
    "pep": [[0.001], [null]],
    "retention_time": [[903.0], [912.0]]
  }
}
```

## Decision record · proposed in [#26](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/26)

The reader and engine comparison in #26 supports requiring the bare sequence and recommending the redundant charge. Retaining a single experiment-wide confidence field would lose the different values in the example. Optional matrices cost space only for measurements the producer supplies.

| 0.5.0 field in the precursor modality | Next draft |
| --- | --- |
| `layers["raw"]` | `layers["intensity"]`, the name most readers already use |
| `var["q_value"]`, `var["n_psms"]`, `var["detection_rate"]`, `var["is_unique"]` | Removed from the precursor requirements. Producers MAY retain these as additional annotations. No per-run value can be inferred from these summaries. |

The key columns keep their 0.5.0 names, `peptidoform_ion` and `protein_group`. New names follow the snake_case of 0.5.0: the per-run layers `q_value`, `pep` and `retention_time` match `var["q_value"]`, and the FASTA columns match the protein modality's `gene_name` and `protein_description`. Readers of 0.5.0 continue to use that version's names. Other modalities retain their existing field names and requirements.
