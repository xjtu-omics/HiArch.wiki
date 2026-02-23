<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Scatterplot Visualization Module
</h1><p>The <code>Scatter_plot</code>module visualizes the relative strength of <strong>Checkerboard</strong>​ and <strong>Global Folding</strong>​ scores for your analyzed species against a comprehensive background dataset of over 1,000 species.</p>
<ul class="ybc-ul-component"><li class="ybc-li-component ybc-li-component_ul"><span class="ybc-li-component__dot-wp"></span><span class="ybc-li-component_content"><p><strong>Checkerboard Score</strong>: Reflects the degree of spatial compartmentalization within the genome.</p>
</span></li><li class="ybc-li-component ybc-li-component_ul"><span class="ybc-li-component__dot-wp"></span><span class="ybc-li-component_content"><p><strong>Global Folding Score</strong>: Quantifies the strength of whole-chromosome architectural patterns.</p>
</span></li></ul><h2>Purpose
</h2><p>This script normalizes your computed scores against a pre-existing background dataset. This process is essential for:</p>
<ol class="ybc-ol-component ybc-ol-component_1"><li class="ybc-li-component ybc-li-component_ol"><span class="ybc-li-component__dot-wp"></span><span class="ybc-li-component_content"><p>Making scores comparable across different architectural types.</p>
</span></li><li class="ybc-li-component ybc-li-component_ol"><span class="ybc-li-component__dot-wp"></span><span class="ybc-li-component_content"><p>Providing an evolutionary context by showing where your sample(s) fall within the distribution of a broad range of species.</p>
</span></li></ol><h2>Background Data
</h2><p>The normalization relies on precomputed values from our large-scale analysis:</p>
<ul class="ybc-ul-component"><li class="ybc-li-component ybc-li-component_ul"><span class="ybc-li-component__dot-wp"></span><span class="ybc-li-component_content"><p><strong>Checkerboard background values</strong>: <code>ave_complex.txt</code></p>
</span></li><li class="ybc-li-component ybc-li-component_ul"><span class="ybc-li-component__dot-wp"></span><span class="ybc-li-component_content"><p><strong>Global Folding background values</strong>: Located in the <code>HiArch/</code>directory:</p>
<ul class="ybc-ul-component"><li class="ybc-li-component ybc-li-component_ul"><span class="ybc-li-component__dot-wp"></span><span class="ybc-li-component_content"><p><code>inter_ave_confor.txt</code></p>
</span></li><li class="ybc-li-component ybc-li-component_ul"><span class="ybc-li-component__dot-wp"></span><span class="ybc-li-component_content"><p><code>intra_ave_confor.txt</code></p>
</span></li></ul></span></li></ul><h2>Usage
</h2><p><strong>Important:</strong>​ This script requires internal configuration. You must edit the main function in <code>Scatter_plot.py</code>to specify the paths to your result files before running it.</p>
<h3>Configuration
</h3><p>Locate and edit the following paths in the <code>Scatter_plot.py</code>script:</p>
<pre class="ybc-pre-component ybc-pre-component_not-math"><code># In Scatter_plot.py, find and update these variables:
if __name__ == '__main__':
    # === SET YOUR RESULT PATHS HERE ===
    cb_file = "path/to/your/checkerboard_results.txt"  # e.g., ./results/checkerBoard/scores.txt
    gf_file = "path/to/your/global_folding_results.txt" # e.g., ./results/globalFolding_s2/scores.txt
    # ===================================
    generate_scatter(cb_file, gf_file)</code></pre><h3>Parameters to Set (Inside the Script)
</h3><div class="hyc-common-markdown__table-wrapper isDark" data-has-scroll="false" style="font-size: 14px; border-collapse: separate; border-spacing: 0px; padding: 0px;">

| Variable | Description |
| -- | -- |
| cb_file | File path (or a dictionary of paths) containing the checkerboard scores​ for your sample(s). |
| gf_file | File path (or a dictionary of paths) containing the global folding scores​ for your sample(s). |


</div><h2>Output
</h2><p>The script generates a scatter plot (e.g., <code>.png</code>format) where:</p>
<ul class="ybc-ul-component"><li class="ybc-li-component ybc-li-component_ul"><span class="ybc-li-component__dot-wp"></span><span class="ybc-li-component_content"><p>The <strong>x-axis</strong>​ represents the normalized Global Folding score.</p>
</span></li><li class="ybc-li-component ybc-li-component_ul"><span class="ybc-li-component__dot-wp"></span><span class="ybc-li-component_content"><p>The <strong>y-axis</strong>​ represents the normalized Checkerboard score.</p>
</span></li><li class="ybc-li-component ybc-li-component_ul"><span class="ybc-li-component__dot-wp"></span><span class="ybc-li-component_content"><p>Your data point(s) are plotted against the cloud of background species points, enabling visual comparison.</p>
</span></li></ul></body></html><!--EndFragment-->
</body>
</html>