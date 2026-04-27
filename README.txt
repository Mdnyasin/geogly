GeoPhysML repository package populated from the manuscript PDF
Prepared: 2026-04-26

This ZIP package has been populated only with values explicitly reported in the manuscript PDF.
It does NOT fabricate cell-level geophysical measurements.

Important limitation:
The manuscript PDF reports aggregate counts, ranges, model metrics, and methodological details,
but it does not contain the 247 row-by-row labelled feature values or the 1,284 unlabeled feature
values. Therefore, processed_feature_matrix.csv and train_validation_test_split.csv are kept as
header-only files and must be populated from the original processed geophysical workflow before
public repository submission.

Files populated from the manuscript:
- data_dictionary.csv
- label_summary.csv
- split_summary_from_manuscript.csv
- model_metrics_summary.csv
- baseline_comparison_metrics.csv
- ablation_study_metrics.csv
- manuscript_extracted_geophysical_summary.csv

Files requiring the real processed dataset:
- processed_feature_matrix.csv
- train_validation_test_split.csv

Do not upload fabricated row-level values. For Zenodo, upload this package only after replacing
the two header-only files with the real processed/anonymized data exported from the project.

Suggested data availability statement:
The processed feature matrix used for GeoPhysML model development has been deposited in
[Repository Name] under DOI: [insert DOI]. The deposited dataset includes collocated
aeromagnetic attributes, IP--ERI-derived resistivity and chargeability values, borehole-constrained
labels, and train--validation--test split information used to reproduce the reported
model-performance results. The raw geophysical survey files are not publicly available due to
project and institutional restrictions.
