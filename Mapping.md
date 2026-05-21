# Mapping of RNA sequences to the assembled _E. faecium_ genome
The alignment step (also known as mapping) of the already trimmed sequences for both rich medium (BH) and serum conditions to the assembled genome of _E. faecium_ strain E745 that was done at the first part of this project, was performed with the BWA software and the following commands:

```bash
##BH##
# Paths
INPUT_DIR=/home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trimmed
OUTDIR=/proj/uppmax2026-1-61/nobackup/Marina2/SAM_files
REF_GENOME=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio/E.faeciumE745.contigs.fasta

# Index reference genome
bwa index "$REF_GENOME"

# Loop for all paired sequences
for SAMPLE in ERR1797972 ERR1797973 ERR1797974
do
    READ1="${INPUT_DIR}/trim_paired_${SAMPLE}_pass_1.fastq.gz"
    READ2="${INPUT_DIR}/trim_paired_${SAMPLE}_pass_2.fastq.gz"

    OUT_SAM="${OUTDIR}/${SAMPLE}.sam"

    # BWA on BH trimmed paired sequences
    bwa mem -M "$REF_GENOME" "$READ1" "$READ2" > "$OUT_SAM"


##Serum##
# Paths
INPUT_DIR=/home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trimmed
OUTDIR=/proj/uppmax2026-1-61/nobackup/Marina2/SAM_files
REF_GENOME=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio/E.faeciumE745.contigs.fasta

# Index reference genome
bwa index "$REF_GENOME"

# Loop for all paired sequences
for SAMPLE in ERR1797969 ERR1797970 ERR1797971
do
    READ1="${INPUT_DIR}/trim_paired_${SAMPLE}_pass_1.fastq.gz"
    READ2="${INPUT_DIR}/trim_paired_${SAMPLE}_pass_2.fastq.gz"

    OUT_SAM="${OUTDIR}/${SAMPLE}.sam"

    # BWA on Serum trimmed paired sequences
    bwa mem -M "$REF_GENOME" "$READ1" "$READ2" > "$OUT_SAM"
```

### Discussion 
The assembled genome acts as a reference in this case. The sequences of interest were the paired ones, since the original paper used paired-end sequences for this analysis. The output is a Sequence Alignment Map (SAM) file that stores this alignment information. However, such files can take so much space and is best to perform further post-mapping analyses that convert these files to their binary format.

# Post-mapping analyses
Further processing is needed to be done. This consists of convertion from SAM files to their binary format BAM, then sorting the alignments by leftmost coordinates and then indexing the sorted BAM files. This step is done using the SAMtools software and the following commads:
```bash
##BH##
# Paths
INPUT_DIR=/home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trimmed
OUTDIR=/proj/uppmax2026-1-61/nobackup/Marina2/SAM_files
REF_GENOME=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio/E.faeciumE745.contigs.fasta

# Loop for all paired sequences
for SAMPLE in ERR1797972 ERR1797973 ERR1797974
do
    READ1="${INPUT_DIR}/trim_paired_${SAMPLE}_pass_1.fastq.gz"
    READ2="${INPUT_DIR}/trim_paired_${SAMPLE}_pass_2.fastq.gz"

    OUT_SAM="${OUTDIR}/${SAMPLE}.sam"
    OUT_BAM="${OUTDIR}/${SAMPLE}.bam"

    # Convert SAM to BAM and then sort
    samtools view -bS "$OUT_SAM" -o "$OUT_BAM"

##Serum##
# Paths
INPUT_DIR=/home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trimmed
OUTDIR=/proj/uppmax2026-1-61/nobackup/Marina2/SAM_files
REF_GENOME=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio/E.faeciumE745.contigs.fasta

# Loop for all paired sequences
for SAMPLE in ERR1797969 ERR1797970 ERR1797971
do
    READ1="${INPUT_DIR}/trim_paired_${SAMPLE}_pass_1.fastq.gz"
    READ2="${INPUT_DIR}/trim_paired_${SAMPLE}_pass_2.fastq.gz"

    OUT_SAM="${OUTDIR}/${SAMPLE}.sam"
    OUT_BAM="${OUTDIR}/${SAMPLE}.bam"

    # Convert SAM to BAM and then sort
    samtools view -bS "$OUT_SAM" -o "$OUT_BAM"

# Sort BAM files
for SAMPLE in ERR1797969 ERR1797970 ERR1797971 ERR1797972 ERR1797973 ERR1797974
do
    
    BAM="${DIR}/${SAMPLE}.bam"
    SORT_BAM="${DIR}/${SAMPLE}.sorted.bam"

    # Sort BAM files
    samtools sort "$BAM" -o "$SORT_BAM"

    # Index BAM
    samtools index "$SORT_BAM"

    # Remove SAM
    rm "$OUT_SAM"

done
```

# Discussion
For some reason the sorting didn't work properly inside the loop, so I decided to create two separate bash scripts. Moreover, the SAM file is removed as it takes up a lot of space. <br> To identify the quality of the BAM files, the following command was used on all of the files. <br> The number 'x' corresponds to the last two digits of the sample names, namely from 69-71 for serum conditions and 72-74 for rich medium (BH) conditions.

```bash
$ samtools flagstat ERR17979x.sorted.bam
```
The results are as follows: 
```bash

#ERR1797969
26172356 + 0 in total (QC-passed reads + QC-failed reads)
26141126 + 0 primary
31230 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
25729037 + 0 mapped (98.31% : N/A)
25697807 + 0 primary mapped (98.30% : N/A)
26141126 + 0 paired in sequencing
13070563 + 0 read1
13070563 + 0 read2
25120562 + 0 properly paired (96.10% : N/A)
25696148 + 0 with itself and mate mapped
1659 + 0 singletons (0.01% : N/A)
5716 + 0 with mate mapped to a different chr
2391 + 0 with mate mapped to a different chr (mapQ>=5)

#ERR1797970
29423026 + 0 in total (QC-passed reads + QC-failed reads)
29385498 + 0 primary
37528 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
28955300 + 0 mapped (98.41% : N/A)
28917772 + 0 primary mapped (98.41% : N/A)
29385498 + 0 paired in sequencing
14692749 + 0 read1
14692749 + 0 read2
28291388 + 0 properly paired (96.28% : N/A)
28915768 + 0 with itself and mate mapped
2004 + 0 singletons (0.01% : N/A)
7260 + 0 with mate mapped to a different chr
3474 + 0 with mate mapped to a different chr (mapQ>=5)

#ERR1797971
28112042 + 0 in total (QC-passed reads + QC-failed reads)
28077320 + 0 primary
34722 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
27647324 + 0 mapped (98.35% : N/A)
27612602 + 0 primary mapped (98.34% : N/A)
28077320 + 0 paired in sequencing
14038660 + 0 read1
14038660 + 0 read2
27075070 + 0 properly paired (96.43% : N/A)
27610796 + 0 with itself and mate mapped
1806 + 0 singletons (0.01% : N/A)
6154 + 0 with mate mapped to a different chr
2983 + 0 with mate mapped to a different chr (mapQ>=5)

#ERR1797972
27538363 + 0 in total (QC-passed reads + QC-failed reads)
27513752 + 0 primary
24611 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
27159341 + 0 mapped (98.62% : N/A)
27134730 + 0 primary mapped (98.62% : N/A)
27513752 + 0 paired in sequencing
13756876 + 0 read1
13756876 + 0 read2
26629546 + 0 properly paired (96.79% : N/A)
27133610 + 0 with itself and mate mapped
1120 + 0 singletons (0.00% : N/A)
2496 + 0 with mate mapped to a different chr
1267 + 0 with mate mapped to a different chr (mapQ>=5)

#ERR1797973
27418692 + 0 in total (QC-passed reads + QC-failed reads)
27395308 + 0 primary
23384 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
27059025 + 0 mapped (98.69% : N/A)
27035641 + 0 primary mapped (98.69% : N/A)
27395308 + 0 paired in sequencing
13697654 + 0 read1
13697654 + 0 read2
26535074 + 0 properly paired (96.86% : N/A)
27034404 + 0 with itself and mate mapped
1237 + 0 singletons (0.00% : N/A)
2590 + 0 with mate mapped to a different chr
1348 + 0 with mate mapped to a different chr (mapQ>=5)

#ERR1797974
24849685 + 0 in total (QC-passed reads + QC-failed reads)
24827942 + 0 primary
21743 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
24520042 + 0 mapped (98.67% : N/A)
24498299 + 0 primary mapped (98.67% : N/A)
24827942 + 0 paired in sequencing
12413971 + 0 read1
12413971 + 0 read2
24048076 + 0 properly paired (96.86% : N/A)
24497212 + 0 with itself and mate mapped
1087 + 0 singletons (0.00% : N/A)
2184 + 0 with mate mapped to a different chr
1056 + 0 with mate mapped to a different chr (mapQ>=5)
```

### Discussion
As it can be seen from the results given above, the percentages of the mapped reads are relatively high, varying from 98.3% to 98.7%, which indicates that the majority of each sequence matched well on the reference genome. Generally, high mapping percentages indicate a high-quality reference genome and clean sequencing reads.
<br> Moreover, the high percentages of the properly paired metric, state that these samples align with the largest contig of the reference genome, namely the entire chromosome, in proper orientation and distance. <br> Additionally, there are no duplicates in any of the samples. <br> Generally, these metrics indicate that the reads are clean, the genome assembly was relatively good and the BAM files are of high quality.