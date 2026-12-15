# Observation identity and SDRF-Proteomics

**Next draft · schema reference.** This section replaces the sample metadata table, the SDRF mapping rules, the `sdrf_file` entry and the local label vocabulary in [0.5.0](../../miape-anndata/0.5.0/schema.md). The [decision on direct import](../../../docs/decisions.md#sample-metadata) applies across modalities. The storage details below are proposed for review.

One observation identifies one row of `X`. For a multiplexed file, the same acquisition contributes a row for each quantified label. A biological sample can occur on several rows.

## Matrix rows

| Location | Requirement |
| --- | --- |
| `obs.index` | MUST contain one unique, non-empty string per matrix row, in matrix order. The identifier is opaque. Readers MUST NOT parse it to recover a file or label. |
| `X` and `layers` | MUST use the same observation order. Filtering or reordering observations MUST apply the same selection to all matrices and imported metadata. |
| MuData | Every modality MUST use the same ordered observation index. Shared metadata MAY be stored once in `mdata.obs`. Copies MUST agree when aligned by that index. |

A producer can supply the index alone when no SDRF is available. The index takes the place of the duplicated `assay_id` column. No separate set of required sample fields, ontology identifiers or quality-control columns is inferred from an SDRF template.

## Direct import

When an SDRF describes the observations, the producer imports its columns and retains a link to the source. The rules below apply to the rows represented in the matrix. A producer may select a subset of a larger study.

| Location | Requirement |
| --- | --- |
| `obs` | MUST retain the SDRF header names, column order and cell text, including ontology annotations, factors and missing-value tokens. The encoding for repeated headers is given below. |
| Row alignment | Each imported SDRF row MUST correspond to exactly one observation and vice versa. Match on `comment[data file]` and `comment[label]` together. Each pair MUST be unique in the selection. Ambiguous matches are errors. |
| `uns["sdrf_file"]` | MUST identify the original SDRF with a relative file reference or a persistent URI. A relative reference resolves against the artifact's directory. |
| `uns["sdrf_templates"]` | MUST list the template names and exact versions used for validation as a one-dimensional string array. Record one entry per template, e.g. `["human v1.1.0", "ms-proteomics v2.0.0"]`. The list MUST agree with the file's declarations when present. For an older SDRF without declarations, record the versions actually used. |
| `uns["sdrf_columns"]` | MUST be present if headers repeat, if a header cannot be stored literally, or if `obs` includes additional columns. Otherwise MAY be omitted. See the encoding below. |
| MuData | Store the shared SDRF reference, template list and any column mapping at the root in `mdata.uns`. |

Use the [SDRF-Proteomics rules](https://github.com/bigbio/proteomics-sample-metadata/tree/master/sdrf-proteomics) and [versioned templates](https://github.com/bigbio/sdrf-templates) for names, values, cardinality and required fields. A validator MUST check the original table against the recorded templates and verify the selected rows against the stored values. If the source or a specified version is unavailable, report the SDRF check as incomplete. Do not substitute the latest template or report a successful full check. Matrix alignment and header reconstruction can still be checked locally.

### Repeated headers

SDRF can repeat a header, for instance to declare two templates. AnnData requires unique column names. Keep the first occurrence under its original name where possible. Assign each further occurrence or unrepresentable header a distinct unused storage name. The storage name has no semantic meaning.

`sdrf_columns` is a two-column string array in SDRF column order. Each row gives the unique `obs` column name followed by the original header. It MUST cover every imported column exactly once. A storage name MUST exist in `obs` and MUST NOT occur twice in the mapping. Without a mapping, all `obs` columns are SDRF columns in their original order.

For example, the two template declarations in this excerpt survive a round trip. Readers select the listed columns in order and restore the second column of the mapping as the headers.

```json
[
  ["source name", "source name"],
  ["comment[data file]", "comment[data file]"],
  ["comment[label]", "comment[label]"],
  ["comment[sdrf template]", "comment[sdrf template]"],
  ["template_2", "comment[sdrf template]"]
]
```

### Example and boundary cases

The index is shown at left. These are selected columns from two observations of one multiplexed acquisition.

| `obs.index` | `source name` | `comment[data file]` | `comment[label]` | `comment[sdrf template]` | `template_2` |
| --- | --- | --- | --- | --- | --- |
| ch01 | sample_1 | file01.raw | TMT126 | human v1.1.0 | ms-proteomics v2.0.0 |
| ch02 | sample_2 | file01.raw | TMT127N | human v1.1.0 | ms-proteomics v2.0.0 |

- For label-free data, retain the SDRF label value, e.g. `label free sample`. For fractions or repeat injections quantified separately, retain a row for each file and label.
- An aggregate covering several SDRF rows has no one-to-one match. Keep its matrix row identifier, link the original file and record the contributing file/label pairs in aggregation provenance. Do not duplicate the quantity, pick an arbitrary source row or claim direct import for the aggregate. A source link alone does not assert row alignment.
- Preserve the general prohibition on direct personal identifiers. Use a de-identified source before import.
