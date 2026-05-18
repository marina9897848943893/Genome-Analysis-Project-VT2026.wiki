# Read counting - Feature counting
After the mapping the reads to the reference assembled genome, and before continuing with the differential expression analysis, an essential step is to count how many reads map to different genomic features. This step is done using the HTSeq software and the following commands:

```bash
##BH##
# Paths
OUTDIR=/home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/Htseq-BH
BAMDIR=/home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/BAM-BH
GFF=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Prokka-annotation-PacBio/Prokka_Annotation_PacBio_noFasta.gff

# HTSeq on BH BAM files
for SAMPLE in ERR1797972 ERR1797973 ERR1797974
do
    htseq-count -f bam -r pos -s no -t CDS -i locus_tag \
    $BAMDIR/${SAMPLE}.sorted.bam $GFF > $OUTDIR/${SAMPLE}_counts.txt
done

##Serum##
# Paths
OUTDIR=/home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/Htseq-Serum
BAMDIR=/home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/BAM-Serum
GFF=/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Prokka-annotation-PacBio/Prokka_Annotation_PacBio_noFasta.gff

# HTSeq on Serum BAM files
for SAMPLE in ERR1797969 ERR1797970 ERR1797971
do
    htseq-count -f bam -r pos -s no -t CDS -i locus_tag \
    $BAMDIR/${SAMPLE}.sorted.bam $GFF > $OUTDIR/${SAMPLE}_counts.txt
done
```

### Discussion
It's worth noting that to be able to use the .gff output file from Prokka annotation, it must not contain nucleotide sequences, thus the fasta file that is appended at the end of the .gff file needed to be manually removed, to use this tool. <br> Additionally, the meaning of the options used here are the following:
* -f bam: input file is BAM
* -r pos: reads are sorted by genomic position (thus the sorting of the BAM files)
* -s no: library is not stranded-specific (no indication that it is)
* -t CDS: count only features annotated as CDS (Prokka annotation denotes CDS - when -t gene was used the following differential expression analysis didn't work)
* -i locus_tag: use that as gene ID
<br> The output was one .txt file for each BAM file with the following contents (the sample numbers from 69-71 correspond to serum conditions and from 72-74 to rich medium (BH) conditions):

```bash
ERR1797969_counts.txt
__no_feature	12600991
__ambiguous	0
__too_low_aQual	248742
__not_aligned	220830
__alignment_not_unique	0

ERR1797970_counts.txt
__no_feature	14165658
__ambiguous	0
__too_low_aQual	294230
__not_aligned	232861
__alignment_not_unique	0

ERR1797971_counts.txt
__no_feature	13532161
__ambiguous	0
__too_low_aQual	275043
__not_aligned	231456
__alignment_not_unique	0

ERR1797972_counts.txt
__no_feature	13393960
__ambiguous	0
__too_low_aQual	173965
__not_aligned	188951
__alignment_not_unique	0

ERR1797973_counts.txt
__no_feature	13355511
__ambiguous	0
__too_low_aQual	162928
__not_aligned	179215
__alignment_not_unique	0

ERR1797974_counts.txt
__no_feature	12097506
__ambiguous	0
__too_low_aQual	152187
__not_aligned	164278
__alignment_not_unique	0
```

### Discussion
The high no feature number is expected, since this approach is only counting the coding sequences (CDS), and the data is usable for further differential expression analysis.