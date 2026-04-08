# Steps with corresponding software and allocated times (including extra analyses)

|Read type|Technology|
|--|--|
|short reads|Illumina|
|long reads|PacBio <br> Nanopore|

## Genome Assembly & Analysis

|A/A|Step name|Software|Estimated time|Cores needed|
|:-:|---------|--------|--------------|:----------:|
|**1**|Quality control|FastQC (Illumina, PacBio, Nanopore)|10min (before trimming)|-|
|**2**|Reads preprocessing|Trimmomatic|50min/file|1|
|**3**|Quality control|FastQC (Illumina, PacBio, Nanopore)|10 min (after trimming - but some already trimmed files can be found in UPPMAX)|-|
|**4**|DNA assembly|Canu (PacBio, Nanopore) <br> SPAdes (Nanopore, Illumina)|2.5h <br> 2h|4 <br> 1|
|**5**|Assembly evaluation|Quast <br> Mummerplot <br> BCFtools <br> BUSCO (**extra analysis**)|15min <br> 5min <br> 90min|1|
|**6**|Annotation|Prokka <br> EggNOGmapper (**extra analysis - annotation refinement**)|5min <br> 13h|1 <br> 2|
|**7**|Plasmid identification (**extra analysis**)|PlasmidFinder <br> MOB-suite|1h|-|
|**8**|Antibiotic resistance analysis (**extra analysis**)|ResFinder <br> CARD|30min|-|
|**9**|Genome comparison - Homology search|BLAST|1min|2|
|**10**|Visualization|IGV <br> Artemis|-|-|

## RNA-seq Analysis
|A/A|Step name|Software|Estimated time|Cores needed|
|:-:|---------|--------|--------------|:----------:|
|**11**|Quality control|FastQC (Illumina, PacBio, Nanopore)|10min (before trimming)|-|
|**12**|Reads preprocessing|Trimmomatic|50min/file|1|
|**13**|Quality control|FastQC (Illumina, PacBio, Nanopore)|10 min (after trimming - but some already trimmed files can be found in UPPMAX)|-|
|**14**|Aligner - Mapping|BWA|paired-end reads: 30min <br> single-reads: 15min|1|
|**15**|Post-mapping analyses|SAMtools <br> BCFtools|-|-|
|**16**|Read counting (features)|Htseq|paired-end reads: 2-7h <br> single-reads: 10min|1|
|**17**|Differential expression analysis (comparison of BHI medium & heat-inactivated serum)|Deseq2 (R)|few min|-|
|**18**|Single nucleotide polymorphisms (SNPs) calling (**extra analysis**)|-|-|-|
|**19**|Essential genes for growth in human serum (**extra analysis**)|Bowtie2|-|-|
