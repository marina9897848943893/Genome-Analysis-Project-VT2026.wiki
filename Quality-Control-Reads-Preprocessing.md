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

# FastQC on trimmed serum reads
fastqc /home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trimmed/* \
        --outdir /home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/QC_Serum_trimmed
```

### Discussion
The quality reports of the already trimmed paired-end samples (both read 1 and read 2 for each sequence) show that the overall sequence quality is high and no further trimming is required. <br> More specifically, all samples showed the per-base sequence quality (first metric shown on the report), is high across the full read length, as well as all samples also succeeded on adapter sequences metric (last metric shown on the report). <br> Although some other metrics, such as overrepresented sequences and sequence duplication levels, show warnings, these are expected in RNA-seq datasets and do not necessarily indicate poor sequencing quality. Therefore, they do not affect downstream analyses and so the trimmed reads are suitable for further processing. <br> _(see references in References page)_