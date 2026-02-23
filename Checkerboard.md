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