# CorrectMap Module

`CorrectMap` is an **optional but recommended** quality control step. It allows for the manual inspection and removal of poorly assembled or abnormal chromosomes from the normalized maps produced by `NormDis`. It can also reorder chromosomes by length.

![Fig S21](https://github.com/user-attachments/assets/ec9cf6fc-ea61-4b3a-9a90-387cf8382286)

Above Figure. Assembly quality assessment based on Hi-C.
Top: Example species with poor assemblies. Low-quality assemblies display sharp artifactual interaction spikes at erroneous scaffold junctions. These chromosomes can be manually selected out.

Middle: Example Hi-C map of ecDNA in human cancer cells. The structural variation in the genome also displays sharp artifactual interaction spikes.

Bottom: Example species with high-quality assemblies. Species with center-whole global folding patterns exhibit gradual interaction decay from interaction-dense genomic bins, without sharp transition. High-quality Hi-C assemblies are a prerequisite for resolving true chromatin architectures, as poor assemblies could introduce biases.


## Recommended Workflow
1.  Run the initial pipeline **without** the `-ac` (abnormal chromosomes) parameter.
2.  Visually inspect the generated `clean_denor_map` figure (e.g., `*_clean_denor_map.png`) for chromosomes with aberrant contact patterns (e.g., weak, patchy, or overly strong signals across the entire chromosome).
3.  Re-run the pipeline, this time specifying the identified abnormal chromosome(s) using the `-ac` parameter.

### Example: *Anas acuta*
The first run (without `-ac`) revealed an abnormal chromosome (the 7th from the end):

<img width="419" height="419" alt="image" src="https://github.com/user-attachments/assets/60d45761-6478-405f-8556-932b38079066" />

Setting `ac="-7"` in the parameters file and re-running successfully removed it:

<img width="430" height="430" alt="image" src="https://github.com/user-attachments/assets/b8b56b86-7a7e-4835-a970-4e05fc3d8793" />

## Parameters

| Argument | Required | Description | Default |
| :--- | :--- | :--- | :--- |
| `-f`, `--sps_file` | **Yes** | Input normalized sparse matrix (output from `NormDis`). | - |
| `-w`, `--index_file` | **Yes** | Window index file (output from `NormDis`). | - |
| `-o`, `--output` | **Yes** | Prefix (including path) for the output corrected matrix. | - |
| `-fo`, `--fig_output` | No | Prefix (including path) for output figures. | `None` |
| `-ac`, `--abnormal_chrs` | No | The sequential number(s) of abnormal chromosomes to remove. Uses **0-based** indexing based on the order in the normalized map. **Negative numbers count backwards** (e.g., `-1` is the last chromosome). Separate multiple numbers with spaces (e.g., `-ac "2 -5 -1"`). | `None` |
| `-drc`, `--do_reorder_chrs` | No | If `True`, reorders chromosomes by length (longest to shortest) in the output. | `True` |