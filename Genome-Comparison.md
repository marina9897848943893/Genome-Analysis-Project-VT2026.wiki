# Synteny comparison of _E. faecium_ assembled genome with the closely related _E. faecalis_ reference genome
Initially, sequence similarity between the two genomes was assessed using BLAST (the reference genome of _E. faecalis_ was downloaded from NCBI website). However, when trying to visualize the output file in ACT, it couldn't be successfully loaded despite multiple attemps with different formats, including TSV, XML, and tabular formats. <br> Therefore, an alternative approach was adopted using MUMmerplot software, to perform whole-genome alignment and visualization through dot plots, between the _E. faecium_ assembly (contigs) and the _E. faecalis_ reference genome. Both relaxed filtering and more strict 1-to-1 filtering were applied, to explore different levels of sequence similarity.<br> The commands used are shown below:

```bash
# MUMmerplot to compare genomes
nucmer --maxmatch --prefix=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/faecium_vs_faecalis \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/E_faecalis/GCF_000393015.1_Ente_faec_T5_V1_genomic.fna \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio/E.faeciumE745.contigs.fasta

# relaxed filter
delta-filter -i 70 -l 1000 \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/faecium_vs_faecalis.delta \
> /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/faecium_vs_faecalis.relaxed.delta

mummerplot --png --layout \
--prefix=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/faecium_vs_faecalis_relaxed \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/faecium_vs_faecalis.relaxed.delta


# 1-to-1 matches
delta-filter -1 \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/faecium_vs_faecalis.delta \
> /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/faecium_vs_faecalis.1to1.delta

mummerplot --png --layout \
--prefix=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/faecium_vs_faecalis_1to1 \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/faecium_vs_faecalis.1to1.delta
```

### Discussion
This approach resulted in the following two dotplots: <br>

<img width="500" height="500" alt="faecium_vs_faecalis_relaxed" src="https://github.com/user-attachments/assets/1521e138-5c6d-4d94-bc90-2ac93fab36d7" />

_Figure 1. Resulting dotplot of the comparison between E. faecium assembled contigs and E. faecalis reference genome with the relaxed filtering_

<br>
<img width="500" height="500" alt="faecium_vs_faecalis_1to1" src="https://github.com/user-attachments/assets/6fedf251-bbb4-4425-8a12-16a6c36c29ce" />

_Figure 2. Resulting dotplot of the comparison between E. faecium assembled contigs and E. faecalis reference genome with the 1-1 filtering_

Every dot or line represents a region of similarity between the two sequences. The comparisons resulted in scattered alignment patterns rather than continuous diagonal lines, which indicate that the query sequence aligns in the same order/orientation as the reference one.

# Synteny comparison of _E. faecium_ reference genome with the closely related _E. faecalis_ reference genome
To determine whether this pattern was due to assembly fragmentation or biological differences of the two closely related species, an additional comparison was performed between the reference genomes of both _E. faecium_ and _E. faecalis_, again using MUMmerplot and the two different filters:

```bash
# Unzip E. faecium reference genome
gunzip /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/E_faecium/GCF_001750885.1_ASM175088v1_genomic.fna.gz

# MUMmerplot to compare genomes
nucmer --maxmatch --prefix=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/reference_genome/reference_faecium_vs_faecalis \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/E_faecalis/GCF_000393015.1_Ente_faec_T5_V1_genomic.fna \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/E_faecium/GCF_001750885.1_ASM175088v1_genomic.fna

# relaxed filter
delta-filter -i 70 -l 1000 \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/reference_genome/reference_faecium_vs_faecalis.delta \
> /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/reference_genome/reference_faecium_vs_faecalis.relaxed.delta

mummerplot --png --layout \
--prefix=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/reference_genome/reference_faecium_vs_faecalis_relaxed \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/reference_genome/reference_faecium_vs_faecalis.relaxed.delta


# 1-to-1 matches
delta-filter -1 \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/reference_genome/reference_faecium_vs_faecalis.delta \
> /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/reference_genome/reference_faecium_vs_faecalis.1to1.delta

mummerplot --png --layout \
--prefix=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/reference_genome/reference_faecium_vs_faecalis_1to1 \
/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/reference_genome/reference_faecium_vs_faecalis.1to1.delta
```

### Discussion
This approach resulted in the following plots: <br>

<img width="500" height="500" alt="reference_faecium_vs_faecalis_relaxed" src="https://github.com/user-attachments/assets/c0a52a2f-0c7f-4c9b-93d9-1fe3ff06e523" />

_Figure 3. Resulting dotplot of the comparison between E. faecium and E. faecalis reference genomes with the relaxed filtering_ <br>

<img width="500" height="500" alt="reference_faecium_vs_faecalis_1to1" src="https://github.com/user-attachments/assets/487d8106-7a17-480e-aee4-afae049237d4" />

_Figure 4. Resulting dotplot of the comparison between E. faecium and E. faecalis reference genomes with the 1-1 filtering_ <br>

The resulting plots again showed similar fragmented patterns, lacking strong diagonal structures. <br> <br>
All in all, these results indicate that although these two genomes share homologous regions (shown by the dots in the dotplots), they do not exhibit strong synteny. This is consistent with the fact that _E. faecium_ and _E. faecalis_ are closely related but distinct species _(see References page)_.