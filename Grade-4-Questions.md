# Reads quality control (RNA-seq analysis)

### 1. How is the quality of your data?
As far as the raw reads go, all the rich medium (BH) reads1 display warnings in:
* Per tile sequence quality
* Per base sequence content
* Overrepresented sequences 

And fails in:
* Sequence duplication levels
* Adapter content

The reads2 of the BH conditions, display warnings only for the overreprsented sequences. But they display fails in:
* Per base sequence content
* Sequence duplication levels
* Adapter content

The raw serum read1 display warnings only for the per tile sequence quality, but they display fails in:
* Per base sequence content
* Per sequence GC content
* Sequence duplication levels
* Overrepresented sequences 
* Adapter content

And the reads2 of the serum conditions display only fails in:
* Per base sequence content
* Per sequence GC content
* Sequence duplication levels
* Overrepresented sequences 
* Adapter content

Thus, we can explicitly state that the quality of the raw reads is not optimal for any downstream analyses. <br>
The already trimmed samples, on the other hand, can be used as is for any further analyses, as their quality reports show that the overall sequence quality is high enough and no further trimming is required. <br>
To be more precise, even though they display some warnings as well, all samples showed the per-base sequence quality high across the full read length, as well as, succeeded on basic statistics and adapter sequences metric. These kind of warnings are expected in RNA-seq datasets and do not necessarily indicate poor sequencing quality. <br>
The most important metrics to look out for, is the per-base sequence quality, as it provides the distribution of quality scores across all bases at each position in the reads, as well as, the adapter content, to remove any risk for contaminations. <br>
Generally, reads are often trimmed to remove low-quality bases or adapter sequences. Therefore, these samples on both rich medium (BH) and serum conditions, do not any affect downstream analyses and so the trimmed reads are suitable for further processing. Nonetheless, since trimming is a compulsory analysis for this project, it needed to be done on the raw reads of both experimental conditions samples. But I still chose to proceed the RNA-seq analyses with the given-already-trimmed ones, to ensure good quality and results as close to the original paper's.

### 2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?
In RNA-seq data errors, warnings or fails, are often expected and biological. In the RNA-seq data of this project, errors can be due to:
* Per tile sequence quality: A good result, as per the FastQC documentatio, is a blue plot all over. While, a few warnings may appear, generally this error is ignored when a small number of tiles are affected (2-4 in this case).
* Per base sequence content: This gives an error for RNA-seq data very often, as the first 10-12 bases result from the hexamer priming, which happens during RNA-seq library preparation.
* Per sequence GC content: In RNA-seq data there may be a greater or lesser distribution of mean GC content among transcripts. This can lead to the plot being wider or narrower than an idealized-theoritical normal distribution, which is why FastQC may assign a warning to it.
* Sequence length distribution: Errors in this metric can be ignored, as reads may have different lengths.
* Sequence duplication levels: In RNA-seq, some	very highly abundant transcripts and some lowly	abundant ones can appear. Therefore, one can expect duplicate reads	for the high abundance	transcripts, and FastQC can give an error for it, even though the duplication is expected in cases like this one.
* Overrepresented sequences: Unlike DNA-seq, RNA expression varies, and short transcripts and very highly expressed transcripts, can create "natural duplicate" fragments. The normal practice for RNA-seq data, is to not remove PCR duplicates, as their removal would distort the data. However, de-duplification can be helpful in some cases, but only when using unique molecular identifiers (UMIs).

The above errors won't probably cause any probelms on the following downstream analyses, as long as the per base sequence quality and the adapter content metrics have succeeded.

# Reads preprocessing 

### 1. How many reads have been discarded after trimming? 
The number of reads that have been discarded after trimming, along with the percentage, can be found in the .out file of the corresponding slurm job. 

|Sample|Condition|Input Pairs|Dropped Pairs|% Dropped|
|------|---------|-----------|-------------|---------|
|ERR1797969 | Serum|25,937,368 | 1,070,765 | 4.13%|
ERR1797970 |Serum| 26,634,380 | 1,210,818 | 4.55%|
ERR1797971 | Serum|27,609,615 | 1,545,835 | 5.60%|
|ERR1797972 | BH|27,078,884 | 1,357,220 | 5.01%|
|ERR1797973 |BH| 23,953,340 | 923,331 | 3.85%|
|ERR1797974 | BH|23,240,177 | 1,080,091 | 4.65%|

### 2. How can this affect your future analyses and results? 
Usually, removing low‑quality reads, contaminated with adapters, or even very short ones, leads to improvement of mapping accuracy and to reduced noise when doing differential expression analyses. However, trimming also reduces the total number of usable reads, but in this case only ~4–6% of reads were discarded, which is unlikely to negatively impact the following downstream analyses.

### 3. How is the quality of your data after trimming? 
Similar to the given-already-trimmed sequences, thw overall sequence quality is high.
More specifically, all samples showed the per-base sequence quality high across the full read length, as well as, succeeded on basic statistics and adapter sequences metric. As also stated above, even though some metrics, like per tile sequence quality, overrepresented sequences and sequence duplication levels, showed warnings, these are expected in RNA-seq datasets and do not necessarily indicate poor sequencing quality.

### 4. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?
The parameters I chose for the trimming were the following (this information can also be found on the wiki page [QC and preprocessing](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/wiki/Quality-Control-Reads-Preprocessing) ):
```bash
  trimmomatic PE -threads 1 -phred33 \
    "$READ1" "$READ2" \
    "$OUT_P1" "$OUT_U1" \
    "$OUT_P2" "$OUT_U2" \
    ILLUMINACLIP:/sw/arch/eb/software/Trimmomatic/0.39-Java-17/adapters/TruSeq3-PE.fa:2:30:10 \
    SLIDINGWINDOW:4:15 \
    MINLEN:36
```
The use of these exact parameters were:
* ```PE```: paired-end sequences
* ```phred33```: standard Sanger format (```phred64``` is an older Illumina format and no longer used)
* ```ILLUMINACLIP```: cuts adapters
* ```TruSeq3-PE.fa```: paired-end adapter set
* ```SLIDINGWINDOW:4:15```: removes low-quality bases, while preserving high-quality sequence
* ```MINLEN:36```: minimum read length threshold, used to discard very short reads

The above paremeters were selected to ensure that only minimal and necessary trimming would happen, so that the 'biological information' is preserved but with high quality.

# Genome and Metagenome Assembly 
### 1. What information can you get from the plots and reports given by the assembler (if you get any)? 
Canu assembly (used on PacBio reads) gives an output file called .report _(included in the results folder)_, which includes a few histograms, namely that of raw reads, corrected reads and corrected-trimmed reads. It also includes information like Correction/Mers, Correction/Layout, Trimming/Reads, Trimming/Mers, Trimming/Trimming, Trimming/Splitting, Untigging/Reads, Untigging/Mers, Untigging/Overlaps, Untigging/Error rates, Untigging/Contigs, Untigging/Consensus.

### 2. What intermediate steps generate informative output about the assembly?
Canu assembler generates extensive intermediate files, organized by its three main steps, read correction, trimming, and unitigging. Correction subdirectory contains the corrected reads and overlaps generated during the correction step. The trimming one contains the trimmed, corrected reads that are ready for final assembly, while the unitigging directory contains intermediate overlap files and layout information for building contigs. There is also one other subdirectory that is not included in the main steps of this assembler, called canu-scripts and it contains the shell scripts used to run parallel jobs on a cluster, along with their output logs. <br> While not intermediate, these are the final assembly files found in the output directory:
* .contigs.fasta: Primary assembly contigs
* .unitigs.fasta: Unitigs (primary assembly split at alternate paths)
* .unassembled.fasta: Reads not included in contigs
* .report: A detailed summary of the assembly
<br> _(all infomartion regarding this are taken from the software's manual - see References page)_

### 3. How many contigs do you expect? How many do you obtain? 
While in the study they originally found 15 contigs including one contig covering the entire 2.77 Mbp chromosome, and after discarding the ones with low-coverage, they were left with 10 contigs, I obtained 10 contigs including the large one that covers almost the entire chromosome. <br> However, some of the idenitified contigs corresponded to the same plasmids as other, which is a signal of fragmented assembly.

### 4. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?
Different assemblers lead to different results, possibly due to different algorithms. For example, during this project I have also used the SPAdes assembler, which lead to different results compared to Canu assembler, including the number of the contigs, their length and coverage, as well as different values of the assembly metrics. This is possibly because Canu uses the Overlap-Layout-Consensus (OLC) algorithm, which is optimized for long reads, whereas SPAdes uses multi-k-mer De Bruijn graph.

### 5. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?
K-mer is a substring of length k extracted from a longer DNA or RNA sequence and it represents a trade-off between specificity and sensitivity. <br> Small K-mers (_e.g._, 15–25 bp) have high coverage (fewer sequences are "missing" from the data), are better for identifying short motifs, and more robust to sequencing errors. However, they have low specificity, thus many k-mers will appear multiple times in the genome. They are best used for detecting low-abundance species (metagenomics), error correction, and smaller genomes. <br> On the other side, large K-mers (_e.g._, 30–100+ bp) are characterised by high uniqueness (lower likelihood of appearing by chance), which helps resolve complex repetitive regions in genome assembly and improves mapping precision. But they have higher memory usage and lower coverage. They are used for large, complex genome assembly (e.g., eukaryotes), taxonomic identification using long-read data, and reducing noise. _(see References page)_

### 6. Some assemblers can include a read-correction step before doing the assembly. What is this step doing? 
Some assemblers, including Canu, implement a correction phase, which aims in improving the accuracy of bases in reads. This step aims to correct the reads by either aligning the reads to each other or by aligning the reads to high-quality short reads. Both processes substantially improve the read quality for the assembly. _(see References page and Canu manual)_


# Assembly evaluation 
### 1. How does your assembly compare with the reference assembly? What could have caused the differences?
QUAST analysis alone wasn't enough to answer this question. Therefore, MUMmerplot analysis needed to be done on the assembled genome with the reference one, taken from NCBI website _(see References page)_. <br> Both relaxed filtering and more strict 1-to-1 filtering were applied, to explore different levels of sequence similarity _(the code can be found here: [MUMmerplot assembled vs reference](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/blob/main/code/MUMmerplot_reference_assembled.sh). <br>

As also stated in the corresponding wiki page ([Assembly evaluation](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/wiki/Assembly-Evaluation)), this approach resulted in the following two dotplots: <br>
<img width="600" height="600" alt="assembled_vs_reference_relaxed" src="https://github.com/user-attachments/assets/ffde270a-4859-48d3-92e7-4c4f8dc037ca" />
<br>
_Figure 1. Resulting dotplot of the comparison between E. faecium assembled contigs and E. faecium reference genome with the relaxed filtering_
<br>

<img width="600" height="600" alt="assembled_vs_reference_1to1" src="https://github.com/user-attachments/assets/ccf23086-9420-4d20-b8dc-5fb4ea76eb33" />

_Figure 2. Resulting dotplot of the comparison between E. faecium assembled contigs and E. faecium reference genome with the 1-1 filtering_ 
<br>

Every dot or line represents a region of similarity between the two sequences. <br>
The comparison using relaxed filtering resulted in scattered alignment patterns with a couple of continuous diagonal lines. These diagonal lines suggest conserved aligned regions. The scatterdots are likely due to the fragmented assembly of the _E. faecium_ contigs. <br>
In contrast, the 1‑to‑1 filter resulted in a few diagonal lines, which indicate that the query sequence aligns in the same order/orientation as the reference one. <br>
Together, the two plots show that the overall structure of the assembly is highly consistent with the reference. 

### 2. Do you think your assembly is better/worse than the public one? 
Based on the quality metrics shown on the Quast report that is included in the _Results_ folder, my assembly can be considered good. While I successfully identified the plasmids shown in the original paper, as well as the largest contig that covers the majority of the chromosome, there were some differences in plasmid contig lengths between my assembly and in the original study. This might be because some contigs align to the same plasmids and some contigs were aligned to the same plasmids, which is an indication of a small fragmentation in the assembly.

# Annotation

### 1. What types of features are detected by the software? Would you trust the prediction of some features over others and why? 
Prokka software detected the following:
```bash
organism: Enterococcus faecium E745 
contigs: 10
bases: 3155800
CDS: 3122
tRNA: 85
tmRNA: 1
```

Generally, predictions for tRNA and tmRNA (bifunctional RNA) tend to be very reliable because these regions are highly conserved and have distinct sequence patterns. <br> Normally I would assume that I should also get a result for the rRNAs that are present in this genome, which are also highly conserved regions. <br> 
Prokka uses Prodigal as its default gene prediction tool, which applies an ab initio gene model. Prodigal predicts protein-coding genes by identifying open reading frames and translation initiation sites, which are annotated as CDS, thus the prediction might be more variable. <br>
_(reference from Genome Analysis course's lectures, and also see References page)_


### 2. How can you evaluate the quality of the obtained functional annotation? 
We can evaluate the annotation by comparing results with databases like UniProt or Pfam. These databases include closely related, well-established model species and this comparison aims to spot any structural 'anomalies'. Moreover, we can also use the BUSCO tool, which is mainly used to assess completeness. It works by evaluating the presence of highly conserved, single-copy genes expected to be in the species, and high completeness indicates a high-quality annotation, as well as, a biologically meaningful one.

### 3. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
To compare feature counts fairly, the reference genome was re‑annotated using Prokka software with the same parameters as used for my assembly _(the specific code can be found in the Code folder)_. Since Prokka uses ARAGORN to identify the genes and the standard NCBI pipeline uses tRNAscan-SE, which is more sensitive and has a stricter quality control than ARAGORN. Therefore, the above approach ensures that differences in feature counts reflect biological differences rather than annotation pipeline differences. <br>
Prokka software detected the following features for the reference genome:
```bash
organism: Enterococcus faecium E745
contigs: 7
bases: 3168410
CDS: 3093
tRNA: 70
tmRNA: 1
```
However, the NCBI website provides their official annotation of this genome _(see References page for the link)_, which also includes rRNA genes (important for bacterial genomes). So, after some more reading of the Prokka manual, the option ```--rnammer``` should have been included for "better" rRNA prediction. <br> Moreover both my assembled genome and the reference one include one tmRNA gene (double function of mRNA and tRNA), which is not identified on the official NCBI annotation. This may be due to the differences in the annotation pipelines. <br>
All in all, my results are extremely similar to the paper's, with a few more CDS and tRNAs detected. This is mostly because of the differences in the contig number, which as mentioned before, might be due to the fact that some contigs were fragmented.

### 4. How many genes are annotated as 'hypothetical protein'? Why is that so? How would you tackle that problem? 
To identify how many genes are annotated as 'hypothetical protein', I used the following command:
``` bash
$ grep -c "hypothetical protein" Prokka_Annotation_PacBio.gff
1371
```
In total 1371 genes were annotated as hypothetical. These genes lack detectable homology to known proteins in current databases, and thus remain functionally uncharacterized. This is usually a reflection of database incompleteness, or rapidly evolving sequences, or even because of the training datasets used, which may not have the protein annotations. <br> One way to improve functional annotation, is additional annotation refinement analyses, with tools like EggNOG, which has the ability to identify orthology and provide functional annotation of novel sequences.

# Mapping 
### 1. What percentage of your reads map back to your contigs? Why do you think that is? 
The percentages of the mapped reads are relatively high, varying from 98.3% to 98.7%, which indicates that the majority of each sequence matched well on the reference genome. The exact percentages of each sample can be found here: [Percentages](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/wiki/Mapping). 

High mapping percentages indicate a high-quality reference genome and clean sequencing reads. Also, the high percentages of the properly paired metric, show that these samples align with the largest contig of the reference genome (the entire chromosome) in proper orientation and distance.
Generally, these metrics indicate that the reads are clean, the genome assembly was relatively good and the BAM files are of high quality.

### 2. What do you interpret from your read coverage differences across the genome? 
Coverage was high for each sample _(see number of mapped reads: [Percentages](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/wiki/Mapping))_, but some small deviations are likely due to either technical or biological variation. Usually uneven read coverage across transcripts is standard in RNA mapping and key differences arise from library preparation, sequencing biases and mapping algorithms handling splice junctions. _(see References page)_

### 3. Do you see big differences between replicates?
Replicates show very similar mapping statistics and no large differences, thus indicating high-quality and reliable alignments.

# Read counting
### 1. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?
To plot a histogram of read counts per gene for all six samples, I used this code in Rstudio, that takes the mean of each gene in each of the samples: [Read count plot](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/blob/main/code/Read%20count%20plot.R).

This resulted in the following histogram: <br>
<img width="584" height="541" alt="image" src="https://github.com/user-attachments/assets/1271d824-8a26-467a-b4c7-2e113527b2e7" />
<br>
_Figure 3. Histogram of raw mean read counts per gene_

As can be seen, the distribution is highly skewed, because a few genes have extremely high counts and most genes have low counts, which is in fact normal for RNA‑seq. <br> 
Therefore, I used log10(count + 1) to make the distribution readable. The ```+1``` is used since log10(0) is undefined. This resulted in this plot: <br>
<img width="546" height="538" alt="image" src="https://github.com/user-attachments/assets/954d545d-0d82-469b-9285-a6e1949e86f7" />
<br>
_Figure 4. Histogram of log10 mean read counts per gene_

The histogram shows that most genes have low expression and a smaller group have very high counts. Genes with less than 10 counts can be considered noise as they follow a Poisson distribution _(see References page)_. Genes with more than 10 counts can be considered expressed, while genes with >50–100 counts show strong expression. <br> 
To identify how many genes are expressed (percentage), I have used the following code in Rstudio _(also in the Code folder)_:
```bash
> perc <- mean(gene_means > 0) * 100
> perc
95.90006
```
It is clear that the majority of the genes are in fact expressed.

# Expression analyses  
### 1. If your expression results differ from those in the published article, why could it be? 
Even though I have identified 124 genes that are included in both my assembly and in the original paper (the full list can be viewed here: [List of common genes](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/wiki/Differential-Expression), with the most important ones being genes that are involved in de novo nucleotide biosynthesis and genes that encode a phosphotransferase system subunit, there are some differences. This might happen because I have used different genome assembly, which also appeared to be a bit fragmented, as well as, different annotation software and different pipeline in general. Even minor differences at each step can accumulate differences and therefore lead to deviations in the final results. 

### 2. How do the different samples and replicates cluster together? 
To identify how the samples cluster together, except for the standard plots for differential expression analysis visualization (that can be found here: [Differential expression analysis](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/wiki/Differential-Expression)), I have also created a PCA plot _(exact code can be found in the Code folder)_ that shows that all the three samples of each condition, namely rich medium (BH) and serum cluster together perfectly: <br>
<img width="488" height="447" alt="image" src="https://github.com/user-attachments/assets/2a909204-d49d-451d-9614-a7adb6d4dea5" />
<br> _Figure 5. PCA plot_
<br>
The volcano plot shows that genes on the right are upregulated and on the left are the downregulated ones, while the MA plot shows that genes that are above the middle line are upregulated and below are downregulated. Both plots are based on the log2FC values.
<br>
<img width="562" height="559" alt="image" src="https://github.com/user-attachments/assets/d481900c-2569-4714-a79a-2689a3edc494" />
<br>
_Figure 6. Volcano plot_ <br> <br>

<img width="567" height="670" alt="image" src="https://github.com/user-attachments/assets/ed8a1af2-a9a7-4730-9350-2095b0faef18" />


_Figure 7. MA plot_


### 3. How did you sort your differential expression results? Why?
I sorted the DE results by adjusted p‑value first to see the most statistically significant genes ```resOrdered <- res[order(res$padj), ]```. <br> 
Then I looked at log2 fold change, in order to find the up‑ and down‑regulated genes that are important for biological interpretation ```serum_up <- subset(sig_res, log2FoldChange > 1)``` and ```bh_up <- subset(sig_res, log2FoldChange < -1)```.

### 4. Do you need a normalization step? What would you normalize against? Does DESeq do it?
Yes, RNA‑seq needs normalization because each sample has a different number of reads. To normalize I only needed to include this command in my Rscript ```normalized_counts <- counts(dds, normalized=TRUE)```, but DESeq2 software does it automatically by using the median of ratios method _(see References page)_.

### 5. What would you do to increase the statistical power of your expression analysis?
The easiest way to increase power is to add more biological replicates. One other approach could be to increase the sequencing depth. Even so, increasing sample size is known to have greater influence in increasing power, than sequencing depth _(see References page)_.