# Quality control
Quality control was performed on each sequence (both read1 and read2) on both the raw reads and the already trimmed ones for the rich medium (BH) and the serum conditions, using the following commads:

```bash
# FastQC on raw BH reads 
fastqc /home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/raw/* \
	--outdir /home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/QC_BH_raw

# FastQC on raw serum reads
fastqc /home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/raw/* \
        --outdir /home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/QC_Serum_raw

# FastQC on trimmed BH reads
fastqc /home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trimmed/* \
        --outdir /home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/QC_BH_trimmed

# FastQC on serum trimmed reads
fastqc /home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trimmed/* \
        --outdir /home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/QC_Serum_trimmed
```

### Discussion
Based on the reports of the already trimmed files, and more specifically on 