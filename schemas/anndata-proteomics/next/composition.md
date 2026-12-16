# Choose modalities, then extend each one independently

Every modality is optional, including protein. The producer chooses one or more, and including one never requires another: a peptide-only file, a precursor-only file and a file with both are all valid.

For each modality it includes, the core requires a unique ID per feature (`var.index`) and a quantity matrix (`X`) with one row per observation and one column per feature. A producer can stop there or add independently versioned extensions.

## What each modality can carry

Each selected modality requires its own core; the extensions are suggestions that producers adopt independently. A link extension is the exception: in a file that links by foreign keys, it becomes required when the file contains its target modality. In the lists below, an observation is a run.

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
- **Protein annotation**, required when the file contains protein groups and links by foreign keys
  - Protein group ID the peptide is assigned to (var)
  - UniProt accessions of the proteins the peptide maps to (var)
  - Gene names, aligned with those accessions (var)
  - Gene name of the leading protein of the assigned group (var)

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
- **Protein annotation**, required when the file contains protein groups and links by foreign keys
  - Protein group ID the peptidoform is assigned to (var)
  - UniProt accessions of the proteins the peptidoform maps to (var)
  - Gene names, aligned with those accessions (var)
  - Gene name of the leading protein of the assigned group (var)
- **Peptide link**, required when the file contains peptides and links by foreign keys
  - Unmodified peptide sequence (var)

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
- **Protein annotation**, required when the file contains protein groups and links by foreign keys
  - Protein group ID the precursor is assigned to (var)
  - UniProt accessions of the proteins the precursor maps to (var)
  - Gene names, aligned with those accessions (var)
  - Gene name of the leading protein of the assigned group (var)
- **Peptide link**, required when the file contains peptides and links by foreign keys
  - Unmodified peptide sequence (var)
- **Peptidoform link**, required when the file contains peptidoforms and links by foreign keys
  - Peptidoform of the precursor (var)

### Modification sites (`site`)

- **Core**
  - Localized modification site ID (var)
  - Abundance per site and run (layer)
- **Protein annotation**, required when the file contains protein groups and links by foreign keys
  - Protein group ID the site is assigned to (var)
  - UniProt accession of the protein carrying the site (var)
  - Gene name of that protein (var)
- **Peptidoform link**, required when the file contains peptidoforms and links by foreign keys
  - Peptidoforms that localize the site, separated by `;` (var)

### Scope of confidence values

Where a value goes depends on how often it is reported. With runs as observations, a value reported per run gets its own matrix in `layers`, in the same run and feature order as `X`, and a value reported once per feature gets its own column in `var`. A producer that reports one PEP per peptide stores it in `var` and omits the per-run PEP layer.

## One file, different extensions

Take a file with protein groups and precursors, where the producer has protein-group q-values and measured precursor retention times. The protein modality declares confidence, the precursor modality declares chromatography, and neither declaration applies to the other modality.

| Modality | Core | Additional data | Illustrative declaration |
| --- | --- | --- | --- |
| Protein | Group IDs and quantities | Protein-group q-values | `["core 1.0", "confidence 1.0"]` |
| Peptidoform ion | Precursor IDs and quantities | Protein group IDs, retention times in seconds | `["core 1.0", "protein annotation 1.0", "chromatography 1.0"]` |

The file links by foreign keys, so the precursors must declare protein annotation because the file contains protein groups. If the producer later adds precursor q-values, only the precursor declaration changes, to `["core 1.0", "protein annotation 1.0", "chromatography 1.0", "confidence 1.0"]`. IDs, quantities and the protein declaration stay as they were. Adding peptides to the same file would require protein annotation on the peptides and the peptide link on the precursors. A file that links by the adjacency instead needs neither.

## Declaration and validation

| Scope | Proposed rule |
| --- | --- |
| Single modality | Store the declaration in the AnnData object's `uns["specs"]`. |
| Multiple modalities | Store each declaration in the corresponding AnnData object's `uns["specs"]` within MuData. Store the link mechanism in the MuData object's `uns["linkage_convention"]`, `"foreign_keys"` or `"varp"`. Apply the shared observation and linkage rules to the modalities present. |
| Core | For each included modality, check that `var.index` supplies a non-empty ID unique within that modality for each feature and that the quantity matrix `X` has one row per observation and one column per feature. |
| Extensions | Check only the extensions declared for that modality. Check the applicable feature level, units, value ranges and alignment. A missing declared measurement is an error. An omitted extension creates no requirement, except a link extension in a file that links by foreign keys and contains its target modality. |
| Versions | Each declaration lists the core and each selected extension once, with its version. Report any version the validator cannot check. A file conforms fully only when every declared check passes. |

The names and versions above only illustrate the mechanism. A new chromatography version can leave the core and confidence versions as they are.

## Links between modalities

Links are required only in a file with two or more modalities; a single-modality file has none. 0.5.0 requires two link mechanisms at once, foreign-key columns in `var` and the adjacency in `varp["feature_mapping"]`. This is redundant: both carry the same links, and the adjacency can be built from the columns. The redundancy should be resolved, either by requiring only one of the two or by making one of them optional. We propose that a file requires one, names it in `uns["linkage_convention"]` (`"foreign_keys"` or `"varp"`), and may carry the other as optional. A validator checks the named mechanism, and only between the modalities present.

Foreign keys. Each link is an extension of the finer modality, named after its target: protein annotation, peptide link and peptidoform link. A link extension is required when the file contains its target modality, the way an SDRF template makes a column conditional with `required_when`. A file with peptides and protein groups needs protein group IDs on the peptides, and the peptide modality declares `"protein annotation 1.0"`. Every non-empty link value must match a feature ID in the target modality's `var.index`; a site may list several peptidoforms, and each must match. A feature without an assignment, such as a peptide that no protein group claims, leaves the value empty. The adjacency is optional in such a file.

Adjacency. The links are a boolean matrix in `varp["feature_mapping"]` over all features of all modalities, for example written with mulink. The link extensions are then optional. Because the matrix spans the modalities, feature IDs must be unique across them. An unmodified peptidoform has the same ID as its peptide, and MuData's `var_names_make_unique()` renames every feature ID to `<modality>:<id>`.

## Reference

The [APB catalog](https://anndata-omics-bridge.github.io/apb-catalog/sets/) already groups related fields into small dictionaries. Field names are for the working group to choose.

- [Confidence](https://anndata-omics-bridge.github.io/apb-catalog/sets/#confidence_alpha) distinguishes per-run q-values, experiment-wide q-values and posterior error probabilities.
- [Chromatography](https://anndata-omics-bridge.github.io/apb-catalog/sets/#chromatography_alpha) distinguishes measured and predicted retention times, peak boundaries and peak widths.
- [FASTA annotations](https://anndata-omics-bridge.github.io/apb-catalog/sets/#fasta_proteins_alpha) group gene names, protein descriptions and source organisms.

## Relationship to the working-group decisions

[Issue #6](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/6) defines a single-modality protein file as the core, and [ADR-004 in #34](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/pull/34) records that decision: the other modalities become profiles, and an ion-only file, as DIA engines emit, is not core-conformant. [This proposal](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/28) revises that decision. A file containing only protein data remains a valid example. The same minimum of feature ID and quantity applies independently at every level, so an ion-only file conforms at its own level.

The [SDRF decision](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/4#issuecomment-7132189397) continues to govern sample metadata. Like the [versioned SDRF templates](https://github.com/bigbio/sdrf-templates), it builds the specification from parts, where [#11](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/11) defines profiles by subtraction from the full schema. The [0.5.0 draft](../../miape-anndata/0.5.0/schema.md) stays unchanged.
