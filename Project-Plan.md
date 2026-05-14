# Steps with corresponding software and allocated times (including extra analyses)

For reference:
* Illumina - short reads (**extra analysis**)
* PacBio - long reads 
* Nanopore - long reads (**extra analysis**)

## Genome Assembly & Analysis

|A/A|Step name|Software|Estimated time|Cores needed|Input file|Output file|
|:-:|---------|--------|--------------|:----------:|----------|----------|
|**1**|Quality control|FastQC <u>only</u> Illumina (**extra analysis**)|10min (before trimming)|1|Raw FastQ files|Quality metrics|
|**2**|Reads preprocessing|Trimmomatic|50min/file|1|Raw FastQ files|Trimmed FastQ files|
|**3**|Quality control|FastQC <u>only</u> Illumina (**extra analysis**)|10 min (after trimming - but some already trimmed files can be found in UPPMAX)|1|Trimmed FastQ files|Quality metrics|
|**4**|DNA assembly|Canu PacBio (Nanopore **extra analysis**) <br> SPAdes (Nanopore, Illumina **extra analysis**)|2.5h <br> 2h|4 <br> 1|Raw or Trimmed FastQ files (depending on quality metrics)|Assembled genome|
|**5**|Assembly evaluation|Quast <br> Mummerplot <br> BCFtools <br> BUSCO (**extra analysis**)|15min <br> 5min <br> 90min <br> 30min|1|Assembled genome|Evaluation metrics|
|**6**|Annotation|Prokka <br> EggNOGmapper (**extra analysis - for annotation refinement**)|5min <br> 13h|1 <br> 2|Corrected assembled genome|Annotated genome|
|**7**|Plasmid identification (**extra analysis**)|BLAST <br> PlasmidFinder <br> MOB-suite <br> (not incl. in UPPMAX)|1h|-|Corrected assembled genome|Plasmids|
|**8**|Antibiotic resistance analysis (**extra analysis**)|ResFinder <br> CARD <br> (not incl. in UPPMAX)|30min|-|Corrected assembled genome|Resistance genes|
|**9**|Genome - synteny comparison|BLAST <br> MUMmerplot|1min <br> 5min|2 <br> 1|Genomes (for comparison)|Similarities|
|**10**|Visualization|IGV <br> Artemis <br> (not incl. in UPPMAX)|10min|-|Synteny|Visualization|

## RNA-seq Analysis
|A/A|Step name|Software|Estimated time|Cores needed|Input file|Output file|
|:-:|---------|--------|--------------|:----------:|----------|----------|
|**11**|Quality control|FastQC Illumina|10min (before trimming)|1|Raw FastQ files|Quality metrics|
|**12**|Reads preprocessing|Trimmomatic|50min/file (some already trimmed files can be found in UPPMAX)|1|Raw FastQ files|Trimmed FastQ files|
|**13**|Quality control|FastQC Illumina|10 min (after trimming - but some already trimmed files can be found in UPPMAX)|1|Trimmed FastQ files|Quality metrics|
|**14**|Aligner - Mapping|BWA|paired-end reads: 30min <br> single-reads: 15min|1|Raw or Trimmed FastQ files (depending on quality metrics) & Reference assembled genome|Alignment file|
|**15**|Post-mapping analyses|SAMtools <br> BCFtools|30min|1|Alignment file|Further analysed file|
|**16**|Read counting (features)|Htseq|paired-end reads: 2-7h <br> single-reads: 10min|1|Alignment file|Count matrix|
|**17**|Differential expression analysis (comparison of BHI medium & heat-inactivated serum)|DESeq2 (in R or UPPMAX)|few min|1 <br> _(if in UPPMAX)_|Count matrix|Differential expression results|
|**18**|Single nucleotide polymorphisms (SNPs) calling (**extra analysis**)|BCFtools (short reads)|30min|1|Alignment file|Variants|
|**19**|Essential genes for growth in human serum (**extra analysis**)|Bowtie2|30min|1|Differential expression results|Genes that are upregulated in serum (compared to rich medium)|
