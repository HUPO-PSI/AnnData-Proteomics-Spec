# AnnData-Proteomics decision log

## Sample metadata

**Decided by the working group.** The [process track, #6](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/6#issuecomment-7131976978) and the [document track, #4](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/4#issuecomment-7132189397) recorded this decision on 24 November 2026.

Keep sample metadata in the specification. Import SDRF-Proteomics metadata elements directly into `obs` and link the source SDRF file. This applies to the base specification across modalities.

The 0.5.0 draft renamed and sometimes split SDRF fields. Maintaining a second vocabulary would require updating the mapping whenever a source template changed. A link alone would leave the sample annotations outside the artifact. Direct import preserves them for readers and leaves template-specific validation with SDRF-Proteomics.

[Issue #27](https://github.com/HUPO-PSI/AnnData-Proteomics-Spec/issues/27) proposes the [observation and storage rules](../schemas/anndata-proteomics/next/observations.md), including how to retain repeated SDRF headers in a table with unique column names. These encoding details are under review.
