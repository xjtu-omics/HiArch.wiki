# Checkerboard Module

The `Checkerboard` module calculates a compartmentalization entropy ("checkerboard") score based on normalized Hi-C maps. It measures the similarity of interaction patterns between genomic bins, as described in the associated paper.

## Algorithm Note
Bins that are genomically closer are more likely to have similar interaction profiles. To prevent this distance-dependent decay of similarity from biasing the entropy calculation, the script **computes entropies separately for different genomic distance intervals** and then averages them to produce the final score.

### Short-Range Focus
The calculation considers only **short-range** interactions (default: bins within 15% of the chromosome length). The final entropy score is robust to the exact choice of this threshold (e.g., 10% or 20% yield consistent results).

## Parameters

| Argument | Required | Description | Default |
| :--- | :--- | :--- | :--- |
| `-f`, `--sps_file` | **Yes** | Input **normalized** sparse matrix. | - |
| `-w`, `--index_file` | **Yes** | Window index file for the normalized matrix. | - |
| `-o`, `--out_file` | **Yes** | Output file name for the checkerboard score(s). | - |
| `-fo`, `--fig_output` | No | Prefix (including path) for output figures. | `None` |
| `-sd`, `--short_dis_max_per` | No | The short-distance threshold, defined as a percentage of the chromosome length. | `.15` (15%) |

## Workflow for checkerboard
![Fig S26](https://github.com/user-attachments/assets/bd3ee3e4-52bd-4291-a7e8-c58b03217bd1)

The upper panel represents three chromatin organization paradigms: checkerboard-dominant, random and global folding-dominant. Illustrations of the underlying physical structures are shown in black-edged circles, with colored circles denoting the compartments.

The lower panel provides three example species, representing the three types of maps: checkerboard-dominant (_Homo sapiens_, checkerboard score, CBS: 2.99), global folding-dominant (_Saccharomyces cerevisiae_, CBS: 2.34) and random (_Caenorhabditis elegans_, CBS: 2.42). This entropy-based approach objectively quantifies compartmentalization strength.

## Threshold-independent robustness of checkerboard quantification.
![Fig S27](https://github.com/user-attachments/assets/b020ae70-c6f2-4e51-a2eb-5e31a560ef3f)

(A) High consistency across long-distance thresholds of checkerboard quantification. Checkerboard scores exhibit strong correlation between 10%, 15%, and 20% thresholds across 1,025 species: 10% vs. 15% (Spearman correlation coefficient, SCC = 0.98, p-value < 10-16), 10% vs. 20% (SCC: 0.96, p-value <10-16), and 15% vs. 20% (SCC: 0.99, p-value <10-16).

(B) Consistency of checkboard scores across taxonomic groups. Checkerboard scores for 21 taxonomic groups remain concordant across thresholds. Results using a 15% interaction similarity threshold across 1,025 species are shown in Main Figure 3 from manuscript.

(C) Consistency of correlations between checkerboard scores and species complexity. Correlations using a 15% interaction similarity threshold across 1,025 species are shown in Main Figure 3 from manuscript. The threshold invariance of checkerboard quantification supports its reliability for cross-species comparisons.