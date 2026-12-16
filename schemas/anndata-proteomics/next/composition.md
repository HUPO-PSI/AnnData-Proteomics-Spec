# Choose modalities, then extend each one independently

Every modality is optional, including protein. The producer chooses one or more, and including one never requires another: a peptide-only file, a precursor-only file and a file with both are all valid.

For each modality it includes, the core requires a unique ID per feature (`var.index`) and a quantity matrix (`X`) with one row per observation and one column per feature. A producer can stop there or add independently versioned extensions.

## What each modality can carry

Each selected modality requires its own core; the extensions are suggestions that producers adopt independently. In the lists below, an observation is a run.

### Protein groups (`protein`)

- **Core**
  - Protein group ID (var)
  - Abundance per protein group and run (layer)
- **Confidence**
  - q-value per protein group and run (layer)
  - Experiment-wide q-value per protein group (var)
  - Number of distinct peptides per protein group across the experiment (var)
- **Annotation**, from a UniProt FASTA search
  - UniProt accessions of the group members (var)
  - Entry names (UniProt IDs), aligned with the accessions (var)
  - Gene names (`GN`), aligned with the accessions (var)
  - Protein descriptions, aligned with the accessions (var)
  - Accession of the leading protein (var)
  - Gene name of the leading protein (var)
  - Description of the leading protein (var)

A protein group has several members, so its annotations come in two forms: an aligned field holds one value per member, `;`-joined, in the same order and count as the accessions; a leading field holds the single value of the leading protein.

### Peptides (`peptide`)

- **Core**
  - Unmodified peptide sequence as the feature ID (var)
  - Abundance per peptide and run (layer)
- **Confidence**
  - Posterior error probability per peptide and run (layer)
  - q-value per peptide and run (layer)
  - Experiment-wide q-value per peptide (var)
- **Annotation**
  - Accessions of the proteins to which the peptide maps (var)

### Peptidoforms (`peptidoform`)

- **Core**
  - Peptide sequence with its modifications as the feature ID (var)
  - Abundance per peptidoform and run (layer)
- **Confidence**
  - Posterior error probability per peptidoform and run (layer)
  - q-value per peptidoform and run (layer)
  - Experiment-wide q-value per peptidoform (var)
- **Chromatography**
  - Retention time per peptidoform and run (layer)

### Precursors (`peptidoform_ion`)

- **Core**
  - Peptidoform and charge state together as the feature ID (var)
  - Abundance per precursor and run (layer)
- **Confidence**
  - Posterior error probability per precursor and run (layer)
  - q-value per precursor and run (layer)
  - Experiment-wide q-value per precursor (var)
- **Chromatography**
  - Retention time per precursor and run (layer)
  - Peak start time per precursor and run (layer)
  - Peak end time per precursor and run (layer)

### Modification sites (`site`)

- **Core**
  - Localized modification site ID (var)
  - Abundance per site and run (layer)

### Scope of confidence values

Where a value goes depends on how often it is reported. With runs as observations, a value reported per run gets its own matrix in `layers`, in the same run and feature order as `X`, and a value reported once per feature gets its own column in `var`. A producer that reports one PEP per peptide stores it in `var` and omits the per-run PEP layer.

## One file, different extensions

Take a file with protein groups and precursors, where the producer has protein-group q-values and measured precursor retention times. The protein modality declares confidence, the precursor modality declares chromatography, and neither declaration applies to the other modality.

| Modality | Core | Additional data | Illustrative declaration |
| --- | --- | --- | --- |
| Protein | Group IDs and quantities | Protein-group q-values | `["core 1.0", "confidence 1.0"]` |
| Peptidoform ion | Precursor IDs and quantities | Retention times in seconds | `["core 1.0", "chromatography 1.0"]` |

If the producer later adds precursor q-values, only the precursor declaration changes, to `["core 1.0", "chromatography 1.0", "confidence 1.0"]`. IDs, quantities and the protein declaration stay as they were. The same file could also hold a peptide modality declaring only `["core 1.0"]`.

## Declaration and validation

| Scope | Proposed rule |
| --- | --- |
| Single modality | Store the declaration in the AnnData object's `uns["specs"]`. |
| Multiple modalities | Store each declaration in the corresponding AnnData object's `uns["specs"]` within MuData. Apply the shared observation and linkage rules to the modalities present. |
| Core | For each included modality, check that `var.index` supplies a non-empty ID unique within that modality for each feature and that the quantity matrix `X` has one row per observation and one column per feature. |
| Extensions | Check only the extensions declared for that modality. Check the applicable feature level, units, value ranges and alignment. A missing declared measurement is an error. An omitted extension creates no requirement. |
| Versions | Each declaration lists the core and each selected extension once, with its version. Report any version the validator cannot check. A file conforms fully only when every declared check passes. |

The names and versions above only illustrate the mechanism. A new chromatography version can leave the core and confidence versions as they are.

## Links between modalities

Links are required only in a file with two or more modalities; a single-modality file has none. 0.5.0 requires two link mechanisms at once. We propose exactly one: either a foreign-key column in the finer modality's `var`, for example `protein_group` on peptides, or the adjacency in `varp["feature_mapping"]`, for example written with mulink. A validator checks links only between the modalities present.

One more pull request will follow and define the links (see [#9](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/9)). It adds a protein annotation extension to the peptide, peptidoform and precursor modalities. The extension is optional on its own and becomes required when the file also contains the protein modality, the way an SDRF template makes a column conditional with `required_when`. It carries each feature's protein group ID, which links the feature to the protein modality.

## Reference

The [APB catalog](https://anndata-omics-bridge.github.io/apb-catalog/sets/) already groups related fields into small dictionaries. Field names are for the working group to choose.

- [Confidence](https://anndata-omics-bridge.github.io/apb-catalog/sets/#confidence_alpha) distinguishes per-run q-values, experiment-wide q-values and posterior error probabilities.
- [Chromatography](https://anndata-omics-bridge.github.io/apb-catalog/sets/#chromatography_alpha) distinguishes measured and predicted retention times, peak boundaries and peak widths.
- [FASTA annotations](https://anndata-omics-bridge.github.io/apb-catalog/sets/#fasta_proteins_alpha) group gene names, protein descriptions and source organisms.

## Relationship to the working-group decisions

[Issue #6](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/6) defines a single-modality protein file as the core, and [ADR-004 in #34](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/pull/34) records that decision: the other modalities become profiles, and an ion-only file, as DIA engines emit, is not core-conformant. [This proposal](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/28) revises that decision. A file containing only protein data remains a valid example. The same minimum of feature ID and quantity applies independently at every level, so an ion-only file conforms at its own level.

The [SDRF decision](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/4#issuecomment-7132189397) continues to govern sample metadata. Like the [versioned SDRF templates](https://github.com/bigbio/sdrf-templates), it builds the specification from parts, where [#11](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/11) defines profiles by subtraction from the full schema. The [0.5.0 draft](../../miape-anndata/0.5.0/schema.md) stays unchanged.
