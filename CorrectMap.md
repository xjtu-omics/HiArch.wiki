# CorrectMap Module

`CorrectMap` is an **optional but recommended** quality control step. It allows for the manual inspection and removal of poorly assembled or abnormal chromosomes from the normalized maps produced by `NormDis`. It can also reorder chromosomes by length.

## Recommended Workflow
1.  Run the initial pipeline **without** the `-ac` (abnormal chromosomes) parameter.
2.  Visually inspect the generated `clean_denor_map` figure (e.g., `*_clean_denor_map.png`) for chromosomes with aberrant contact patterns (e.g., weak, patchy, or overly strong signals across the entire chromosome).
3.  Re-run the pipeline, this time specifying the identified abnormal chromosome(s) using the `-ac` parameter.

### Example: *Anas acuta*
The first run (without `-ac`) revealed an abnormal chromosome (the 7th from the end):
![Anas acuta first run](path/to/first_run_image.png)

Setting `ac="-7"` in the parameters file and re-running successfully removed it:
![Anas acuta corrected run](path/to/corrected_run_image.png)

## Parameters

| Argument | Required | Description | Default |
| :--- | :--- | :--- | :--- |
| `-f`, `--sps_file` | **Yes** | Input normalized sparse matrix (output from `NormDis`). | - |
| `-w`, `--index_file` | **Yes** | Window index file (output from `NormDis`). | - |
| `-o`, `--output` | **Yes** | Prefix (including path) for the output corrected matrix. | - |
| `-fo`, `--fig_output` | No | Prefix (including path) for output figures. | `None` |
| `-ac`, `--abnormal_chrs` | No | The sequential number(s) of abnormal chromosomes to remove. Uses **0-based** indexing based on the order in the normalized map. **Negative numbers count backwards** (e.g., `-1` is the last chromosome). Separate multiple numbers with spaces (e.g., `-ac "2 -5 -1"`). | `None` |
| `-drc`, `--do_reorder_chrs` | No | If `True`, reorders chromosomes by length (longest to shortest) in the output. | `True` |