# Quality metrics of PacBio assembly
This step was performed using Quast software and the following commands:

```bash 
# Quast assembly evaluation on PacBio reads
python /sw/arch/eb/software/QUAST/5.3.0-gfbf-2024a/bin/quast.py /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio/E.faeciumE745.contigs.fasta \
	-o /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Quast-evaluation-PacBio
```

### Discussion
Based on the report provided by the Quast software _(see results folder)_, this assembly seems to be remarkably cohesive, as it consists of only 10 total contigs, all of which have more than 1,000 bp length, indicating a highly contiguous assembly. <br> The total genome size of approximately 3.16 Mbp is consistent with the original study, suggesting completeness of this assembly. Moreover, as has also been said before, the largest contig covers the majority of the genome. <br> As for the most important assembly metrics, the extremely high N50 value, which is equal to the largest contig, indicates that the genome assembly is near-complete with minimal fragmentation. Moreover, the L50 metric that is equal to 1, suggests that a single contig contains at least half of the genome. <br> In addition to standard metrics, this assembly exhibits a steep cumulative length curve and a stable Nx profile, demonstrating what is already known, that most of the genome is covered within one contig (the largest one). The GC content distribution appears to be unimodal and with no abnormal peaks, suggesting good quality and no contamination. <br> Overall, the PacBio assembly illustrates excellent continuity, high completeness and great coverage. <br> _(For references see the References page and the course's lecture slides)_

# Quality metrics of Illumina-Nanopore assembly
This step was performed using Quast software and the following commands:

```bash 
# Quast assembly evaluation on Illumina-Nanopore reads
python /sw/arch/eb/software/QUAST/5.3.0-gfbf-2024a/bin/quast.py /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/Illumina-Nanopore/SPAdes-assembly-Illumina_Nanopore/contigs.fasta \
	-o /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly//Illumina-Nanopore/Quast-evaluation-Illumina_Nanopore
```

### Discussion
Based on the report provided by the Quast software _(see results folder)_, this assembly resulted in a relatively high number of contigs, namely 45, which indicates a fragmented assembly. Although the total genome size (approximately 3.13 Mbp) is within the expected range, the presence of many short contigs implies incomplete assembly continuity. <br> As for the most important assembly metrics, the moderate N50 value, shows that while some long sequences were assembled, the genome is still split into multiple pieces. Additionally, the L50 value of 3 indicates that at least three contigs are required to cover 50% of the genome, further supporting fragmentation. <br> Additionally, this hybrid assembly demonstrates a a more gradual cumulative length curve and a less stable Nx profile, indicating that the genome is distributed across multiple contigs, which is consistent with a more fragmented genome assembly. However, the GC content distribution appears unimodal, with no abnormal peaks, suggesting acceptable sequence quality and no significant contamination. <br> The coverage histogram and contig coverage distribution plots show variability in sequencing depth across contigs, with some regions displaying lower coverage. This uneven coverage may have contributed to gaps and fragmentation in the assembly, explaining the higher number of contigs observed. <br> Overall, the hybrid Illumina-Nanopore assembly demonstrates moderate completeness but lower continuity and uneven coverage, indicating reduced overall assembly quality. _(For references see the References page and the course's lecture slides)_


# Overall conclusions 
In summary, the comparison between the Illumina–Nanopore assembly and the PacBio one reveals clear differences in assembly quality. While both assemblies produce genome sizes within the expected range and show no signs of contamination based on GC content distribution, their levels of contiguity and completeness differ substantially. <br> The Illumina–Nanopore assembly is more fragmented, as indicated by its higher number of contigs, lower N50 value, and uneven coverage, which may affect the reliability of further downstream analyses. <br> In contrast, the PacBio assembly demonstrates superior performance across all important assembly metrics, including contiguity and completeness, indicating a near-complete genome assembly. <br> All in all, the PacBio assembly is the most reliable and highest-quality assembly. Therefore, all subsequent analyses will be performed exclusively using PacBio sequence reads.

# Genome completeness of PacBio assembly - Extra analysis
This step was performed only on PacBio reads, as that assembly had the highest quality, using BUSCO software and the following commands:
```bash
# BUSCO evaluation on PacBio reads
busco -i /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio/E.faeciumE745.contigs.fasta \
	-m genome \
	-l bacteria_odb10 \
	-o BUSCO_PacBio \
	--out_path /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/BUSCO-evaluation-PacBio
```

### Discussion
The results provided by BUSCO, _(see results folder)_ indicate that this assembly has a high level of completeness, with 98.4% of conserved single-copy orthologs identified as complete. The vast majority of the identified orthologs were present as single-copy genes (96.8%), while only a small fraction (1.6%) were duplicated. Additionally, only 1.6% of the genes were fragmented and no genes were missing. <br> BUSCO software also reports for the percentage of gaps, here 0% and the N50 assembly metric, again 2, thus confirming the Quast outcomes, that this is a higly contiguous assembly.

# Comparison of _E. faecium_ assembled genome with the _E. faecalis_ reference genome
QUAST analysis alone wasn't enough to answer the corresponding grade 4 questions, specifically the first one: [Grade 4 questions](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/wiki/Grade-4-Questions). <br>
Therefore, MUMmerplot analysis needed to be done on the assembled genome with the reference one, taken from NCBI website _(see References page)_. <br> Both relaxed filtering and more strict 1-to-1 filtering were applied, to explore different levels of sequence similarity. <br> The commands used are the following:
```bash
# Paths
REF_ASSEMBLED=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio/E.faeciumE745.contigs.fasta
QUERY_NCBI=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/E_faecium/GCF_001750885.1_ASM175088v1_genomic.fna
OUTDIR=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/MUMmerplot-synteny/reference_assembled

mkdir -p $OUTDIR

# Assembled genome vs reference
nucmer --maxmatch --prefix=$OUTDIR/assembled_vs_reference \
$REF_ASSEMBLED \
$QUERY_NCBI


# relaxed filter
delta-filter -i 70 -l 1000 \
$OUTDIR/assembled_vs_reference.delta \
> $OUTDIR/assembled_vs_reference.relaxed.delta

mummerplot --png --layout \
--prefix=$OUTDIR/assembled_vs_reference_relaxed \
$OUTDIR/assembled_vs_reference.relaxed.delta


# 1-to-1 filter
delta-filter -1 \
$OUTDIR/assembled_vs_reference.delta \
> $OUTDIR/assembled_vs_reference.1to1.delta

mummerplot --png --layout \
--prefix=$OUTDIR/assembled_vs_reference_1to1 \
$OUTDIR/assembled_vs_reference.1to1.delta
```

### Discussion
This approach resulted in the following two dotplots: <br>
<img width="600" height="600" alt="assembled_vs_reference_relaxed" src="https://github.com/user-attachments/assets/ffde270a-4859-48d3-92e7-4c4f8dc037ca" />
<br>
_Figure 1. Resulting dotplot of the comparison between E. faecium assembled contigs and E. faecium reference genome with the relaxed filtering_
<br>

<img width="600" height="600" alt="assembled_vs_reference_1to1" src="https://github.com/user-attachments/assets/ccf23086-9420-4d20-b8dc-5fb4ea76eb33" />

_Figure 2. Resulting dotplot of the comparison between E. faecium assembled contigs and E. faecium reference genome with the 1-1 filtering_ 
<br>

Every dot or line represents a region of similarity between the two sequences. <br>
The comparison using relaxed filtering resulted in scattered alignment patterns with a couple of continuous diagonal lines, which suggest conserved aligned regions. The scatterdots are likely due to the fragmented assembly of the _E. faecium_ contigs. <br>
In contrast, the 1‑to‑1 filter resulted in a few diagonal lines, which indicate that the query sequence aligns in the same order/orientation as the reference one. <br>
Together, the two plots show that the overall structure of the assembly is highly consistent with the reference. <br>
_(see References page)_