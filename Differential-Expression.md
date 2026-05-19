# Differential expression analysis
This step was performed to identify which genes are significantly up or downregulated between different experimental conditions, namely rich medium (BH) and serum conditions, using the DESeq2 software and the an R script in UPPMAX environment, that can be found here: [DESeq2 R script](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/blob/main/code/DESeq2_analysis.R). <br> Then a created a bash script to be able to run this R script in UPPMAX environment.

```bash
# Load modules
module load R/4.5.1-gfbf-2024a
module load R-bundle-Bioconductor/3.20-foss-2024a-R-4.4.2

# Run Rscript
R
Rscript DESeq2_analysis.R
```

### Discussion
The first thought was to create a Volcano plot, alognside with the MA plot, but for unknown reasons the _EnhancedVolcano_ library couldn't be found in UPPMAX so I used another type of plot that is also useful in this kind of analysis, PCA plot. <br> The MA plots compare two samples and see if the genes are differentially expressed. 
<br>
<img width="567" height="670" alt="image" src="https://github.com/user-attachments/assets/ed8a1af2-a9a7-4730-9350-2095b0faef18" />
<br>
_Figure 1: MA plot - Each dot represents a gene. If the gene is not differentially expressed between the two conditions, then it's closer to the middle line. Otherwise, genes that are upregulated in serum conditions have a value of log2FC > 0 and genes that are downregulated, a value of log2FC < 0._ <br>



