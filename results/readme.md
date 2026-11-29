# DBpedia Archivo ontology metrics and rankings for MatOnto and OBI

These Excel workbooks report metrics for two versions of the DBpedia Archivo corpus prepared for continual pretraining (CPT) in taxonomy discovery experiments. Each version was screened separately against its corresponding test set, MatOnto or OBI, to remove detected matches to explicit subclass relations. Each row in `DetalleOntologías` represents a Turtle file containing an ontology or an ontology fragment.

## Files

| File | Reference test set | Files or fragments | Metrics used for scoring |
| --- | --- | ---: | ---: |
| `full_clean_matonto_scored.xlsx` | MatOnto | 2,258 | 11 |
| `full_clean_obi_scored.xlsx` | OBI (Ontology for Biomedical Investigations) | 2,258 | 16 |

In both workbooks, `DetalleOntologías` contains the ranking. The MatOnto workbook also includes `ResumenSelección`, which reports how many metrics were retained at each filtering stage. The OBI workbook includes `ResumenporDominio` and `EstadísticasGenerales`, which report aggregate corpus statistics.

## Reading `DetalleOntologías`

| Columns | Contents |
| --- | --- |
| `Dominio`, `Ontología`, `Archivo`, `RutaRelativa` | Metadata identifying each corpus entry and locating its Turtle file. |
| `NumTokensLlama32_3B` | Token count for the file using the Llama 3.2 3B tokenizer. |
| Metric columns without a suffix | Raw per-file metric values. MatOnto includes the 11 metrics used for scoring. OBI also includes additional general metrics. |
| `<metric>__minmax` | Value scaled to [0, 1] using the metric's minimum and maximum in the corresponding filtered corpus. |
| `<metric>__oriented` | Normalized value in the direction associated with higher F1. For a positive association, use the normalized value directly. For a negative association, subtract it from 1. |
| `<metric>__weighted` | Oriented value multiplied by the metric's association score $a_j$. |
| `global_correlation_score` | Overall file score. Sum the `__weighted` columns and divide by the sum of the association scores for that domain. |

## Association with F1

To reduce redundancy, iteratively remove one metric from pairs whose absolute Pearson correlation across files exceeds 0.85. For each remaining metric, compute its token-weighted mean in each of ten random subsets per domain. Correlate these means with taxonomy discovery F1 after one and two epochs of CPT, each followed by supervised fine-tuning.

Retain a metric when all four coefficients (Pearson and Spearman for each epoch) are defined, nonzero, and have the same sign. The association score $a_j$ is the mean of their absolute values. The metric's effective weight in the overall score is $a_j$ divided by the sum of the retained metrics' association scores. Applying the same rule separately to MatOnto and OBI yields a distinct set of metrics, directions, and weights for each domain.

In the tables, **Dir.** is the common sign, **r** is Pearson's correlation coefficient, and **ρ** is Spearman's. The **p** values are two-sided and unadjusted for multiple comparisons. Metric selection requires a consistent sign, with no minimum correlation magnitude or significance threshold.

### MatOnto

| Ontology metric | Excel column | Dir. | $a_j$ | r (epoch 1) | p for r (epoch 1) | ρ (epoch 1) | p for ρ (epoch 1) | r (epoch 2) | p for r (epoch 2) | ρ (epoch 2) | p for ρ (epoch 2) |
| --- | --- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Proportion of unique text blocks | `LogicalBlockUniquenessRatio` | + | 0.533 | 0.709 | 0.022 | 0.588 | 0.074 | 0.471 | 0.169 | 0.365 | 0.300 |
| Brunet index | `BrunetIndex` | - | 0.479 | -0.348 | 0.325 | -0.006 | 0.987 | -0.771 | 0.009 | -0.790 | 0.007 |
| Proportion of leaf nodes | `RatioLeafFanoutness` | + | 0.437 | 0.507 | 0.135 | 0.164 | 0.652 | 0.438 | 0.205 | 0.638 | 0.047 |
| Number of inverse-functional datatype properties | `NumInverseFunctionalDatatype` | + | 0.322 | 0.359 | 0.308 | 0.433 | 0.211 | 0.423 | 0.223 | 0.071 | 0.845 |
| RDF/OWL vocabulary diversity | `VocabSpecificDiversity` | - | 0.313 | -0.586 | 0.075 | -0.406 | 0.244 | -0.200 | 0.579 | -0.061 | 0.868 |
| Number of properties with an inverse | `NumPropsWithInverse` | - | 0.294 | -0.082 | 0.821 | -0.018 | 0.960 | -0.547 | 0.102 | -0.529 | 0.116 |
| Proportion of classes with equivalences | `ER_EquivalenceRatio` | - | 0.286 | -0.130 | 0.721 | -0.249 | 0.489 | -0.523 | 0.121 | -0.243 | 0.498 |
| RDF/OWL vocabulary density | `VocabSpecificDensity` | - | 0.249 | -0.271 | 0.450 | -0.042 | 0.907 | -0.458 | 0.183 | -0.225 | 0.532 |
| Number of non-empty classes | `NumNonEmptyClasses` | - | 0.228 | -0.294 | 0.410 | -0.333 | 0.347 | -0.151 | 0.677 | -0.134 | 0.713 |
| Inverse relations ratio | `IRR_InverseRelationsRatio` | - | 0.200 | -0.029 | 0.936 | -0.115 | 0.751 | -0.429 | 0.216 | -0.225 | 0.532 |
| Proportion of classes with attributes | `ACR_AttributeClassRatio` | + | 0.122 | 0.042 | 0.908 | 0.091 | 0.803 | 0.251 | 0.484 | 0.103 | 0.776 |

### OBI

| Ontology metric | Excel column | Dir. | $a_j$ | r (epoch 1) | p for r (epoch 1) | ρ (epoch 1) | p for ρ (epoch 1) | r (epoch 2) | p for r (epoch 2) | ρ (epoch 2) | p for ρ (epoch 2) |
| --- | --- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Inverse relations ratio | `IRR_InverseRelationsRatio` | - | 0.609 | -0.707 | 0.022 | -0.697 | 0.025 | -0.328 | 0.355 | -0.705 | 0.023 |
| Number of classes with multiple parents | `NumMultiParentClasses` | - | 0.516 | -0.766 | 0.010 | -0.782 | 0.008 | -0.192 | 0.595 | -0.322 | 0.364 |
| Proportion of classes with multiple inheritance | `Tangledness` | - | 0.466 | -0.674 | 0.032 | -0.794 | 0.006 | -0.074 | 0.838 | -0.322 | 0.364 |
| Number of datatype properties | `NumDatatypeProperties` | + | 0.403 | 0.481 | 0.160 | 0.273 | 0.446 | 0.222 | 0.538 | 0.638 | 0.047 |
| Proportion of classes with attributes | `ACR_AttributeClassRatio` | + | 0.402 | 0.226 | 0.530 | 0.164 | 0.652 | 0.472 | 0.169 | 0.748 | 0.013 |
| Mean number of non-taxonomic relations per class | `NTR` | + | 0.396 | 0.332 | 0.348 | 0.346 | 0.328 | 0.175 | 0.629 | 0.730 | 0.017 |
| Minimum breadth | `MinBreadth` | + | 0.393 | 0.484 | 0.156 | 0.455 | 0.187 | 0.203 | 0.574 | 0.432 | 0.213 |
| Attribute richness | `AR_AttributeRichness` | + | 0.386 | 0.444 | 0.199 | 0.370 | 0.293 | 0.222 | 0.539 | 0.511 | 0.132 |
| Mean number of subclasses per class | `SC` | - | 0.373 | -0.661 | 0.038 | -0.661 | 0.038 | -0.163 | 0.652 | -0.006 | 0.987 |
| Number of non-taxonomic relations | `PNonTaxonomic` | + | 0.358 | 0.444 | 0.198 | 0.249 | 0.489 | 0.076 | 0.835 | 0.663 | 0.037 |
| Mean number of associated properties | `AvgAi_Annotations` | + | 0.339 | 0.347 | 0.326 | 0.297 | 0.405 | 0.256 | 0.475 | 0.456 | 0.185 |
| Relationship richness | `RR_RelationshipRichness` | + | 0.318 | 0.348 | 0.324 | 0.115 | 0.751 | 0.304 | 0.393 | 0.505 | 0.137 |
| Mean number of paths | `ANOP` | - | 0.226 | -0.337 | 0.341 | -0.346 | 0.328 | -0.068 | 0.851 | -0.152 | 0.675 |
| Proportion of classes with equivalences | `ER_EquivalenceRatio` | - | 0.165 | -0.176 | 0.628 | -0.079 | 0.829 | -0.094 | 0.795 | -0.310 | 0.383 |
| Number of properties with an inverse | `NumPropsWithInverse` | - | 0.160 | -0.038 | 0.916 | -0.079 | 0.829 | -0.335 | 0.344 | -0.189 | 0.602 |
| Maximum depth | `MaxDepth` | - | 0.144 | -0.197 | 0.586 | -0.152 | 0.676 | -0.065 | 0.859 | -0.164 | 0.651 |

In the OBI workbook, the association score for attribute richness is 0.386456, which rounds to 0.386 in the table.

## Selecting the highest-scoring files

1. Open `DetalleOntologías` in the workbook for your benchmark. The rows are already sorted by `global_correlation_score` in descending order.
2. Start at the top of the ranking and use `RutaRelativa` to locate each Turtle file in the corresponding filtered corpus.
3. To select a subset by token budget, add the values in `NumTokensLlama32_3B` as you work down the ranking. For example, a *Top* 10% subset targets 10% of the workbook's total tokens. The final percentage can vary because complete files or fragments are selected.

A higher score means that a file's metrics better match the characteristics associated with higher F1 for that benchmark. The ranking uses this definition of quality to prioritize data for CPT.
