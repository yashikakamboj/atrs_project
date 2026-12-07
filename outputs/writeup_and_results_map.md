# Manuscript and results map

**Model paper.** Paiva, G., Canedo, E. D., and Rocha Filho, G. P. (2026). *From issue titles to requirements: an empirical study of large language models and prompt engineering strategies*. Requirements Engineering, 31, Article 7. https://doi.org/10.1007/s00766-026-00462-z

**Working title.** From Algorithmic Transparency Records to Traceable Software Requirements: A Paired Study of Prompting Strategies

1. **Introduction.** Define the requirements engineering problem: converting public-sector AI disclosures into candidate requirements that a practitioner can trace and verify. State the four RQs and contributions.
2. **Background and related work.** Cover requirements elicitation from unstructured text, prompt-based requirements generation, the UK ATRS, source traceability, and unsupported claims. Position the contribution against Paiva et al., who use open-source feature requests and intrinsic quality measures.
3. **Methodology.** Describe the record sampling and completeness score, prompt conditions, model snapshot and request settings, valid and failed outputs, rubric, annotation allocation, calibration, and analysis. Register the protocol before collecting or inspecting outcomes. The operational protocol here pairs records, uses A for primary scores and B for overlap agreement, and treats completeness analyses as exploratory. Describe the prompts as bundled interventions because they change several instructions together.
4. **Results and discussion.** Start with generation yield and agreement. Report the four RQs in order, followed by concrete examples from genuine rated cases and implications for practitioners. Explain the trade-off between emission and quality, and how practitioners can inspect evidence for semantic support.
5. **Threats to validity.** Cover the selected record sample, one model snapshot, annotations and possible stylistic unblinding, source completeness as a proxy, variable yield, and conditioning comparisons on records with rated outputs in both conditions.
6. **Conclusion and future work.** Report the supported findings and define where further validation would be needed. Include the journal's data availability statement and applicable declarations.

| RQ | Question | Main outputs |
|---|---|---|
| RQ1 | How do paired record-average clarity and verifiability scores differ by prompt? | Table 1 and Figure 1 |
| RQ2 | How does source traceability differ by prompt? | Table 2 and Figure 2. Grounded evidence substring and length screens are supplementary. |
| RQ3 | How is source completeness associated with record-mean ratings within each condition? | Table 3 and Figure 3. These exploratory correlations do not test moderation. |
| RQ4 | How does the record-average fraction of unsupported requirements differ by prompt? | Table 4 and Figure 4. Supplementary item-weighted counts use a different denominator. |

Table 1, Table 2 and Table 4 use the paired-record population with at least one rated item in each condition. Figure 2's traceability distribution and Figure 3 use all emitted rated items or all applicable records, respectively. Report denominators alongside results. Report absolute RQ4 changes in percentage points when multiplying the table's fractions by 100. Report failure and emission status for all intended record–condition combinations using generation coverage, the yield table and Figure S1. Quote substring checks are mechanical checks against the frozen text. RQ2's human traceability rating is a semantic source-support judgment.

In the empirical mode, 95% percentile bootstrap intervals resample paired records and are unadjusted. The signed-rank p-values are Holm-adjusted across four outcomes. The signed-rank test assumes appropriately symmetric paired differences under its null. Score ties are retained and zero differences follow the Wilcoxon zero convention. The RQ3 p-values are separately adjusted across calculable exploratory correlations. Review estimates and denominators before writing conclusions. Results should describe this dataset, prompt package and model snapshot. Low yield can condition which records contribute to quality estimates. The analysis does not measure requirements recall or judge a production specification as a whole.
