# Schedule of the analyses including checkpoints
* **21/05 Project Deadline!**
* **26/05 Project Presentation!**

## Genome Assembly and Analysis
|A/A|Step name|Software|Estimated time|Actual time|Personal Deadline|Official Deadline|Status|
|:-:|---------|--------|:------------:|:---------:|:---------------:|:---------------:|:----:|
|**1**|DNA assembly <u>PacBio</u>|Canu|2-2.5h|54min|15/04|16/04 _compulsory_|**Done**|
|**2**|Quality control <u>Illumina</u> on clean sequences (**extra analysis**)|FastQC|10min|18sec|15/04|-|**Done**|
|**3**|DNA assembly <u>Illumina + Nanopore</u> (**extra analysis**)|SPAdes|2-2.5h|13min|15/04|16/04 _compulsory_|**Done**|
|**4**|Assembly evaluation <u>PacBio</u>|Quast|15min|17sec|15/04|21/04|**Done**|
|**5**|Assembly evaluation <u>Illumina + Nanopore</u> (**extra analysis**)|Quast|15min|2sec|15/04|21/04|**Done**|
|**6**|Check which assembly is best to continue|-|-|-|16/04|-|**Done**|
|**7**|Assembly evaluation <u>PacBio</u> (**extra analysis**)|BUSCO|30min|28sec|19/04|21/04|**Done**|
|**8**|Annotation <u>PacBio</u>|Prokka|5min|5min|20/04|28/04 _compulsory_|**Done**|
|**9**|Visualization of annotation|ACT|few min|2sec|20/04|-|**Done**|
|**10**|Annotation <u>PacBio</u> (**extra analysis**)|EggNOGmapper|13h|6h23min|21/04|28/04 _compulsory_|**Done**|
|**11**|Plasmid identification <u>PacBio</u> (**extra analysis**)|BLAST|1h|13h56min|21/04|-|**Done**|
|**12**|Antibiotic resistance analysis <u>PacBio</u> (**extra analysis**)|ResFinder|30min|5min|20/04|-|**Done**|
|**13**|Synteny comparison <u>PacBio</u> _E.faecium_ and _E.faecalis_ & Visualization|MUMerplot|5min|6sec|24/04|05/05|**Done**|



## RNA-seq Analysis
|A/A|Step name|Software|Estimated time|Actual time|Personal Deadline|Official Deadline|Status|
|:-:|---------|--------|:------------:|:---------:|:---------------:|:---------------:|:----:|
|**1**|Quality control <u>Illumina</u> on <u>raw BH</u> sequences|FastQC|10min|11min|10/05|08/05|**Done**|
|**2**|Quality control <u>Illumina</u> on <u>raw serum</u> sequences|FastQC|10min|11min|10/05|08/05|**Done**|
|**3**|Reads preprocessing <u>Illumina BH</u>|Trimmomatic|50min/file|-|10/05|08/05|_Unneeded (already trimmed sequences)_|
|**4**|Reads preprocessing <u>Illumina serum</u>|Trimmomatic|50min/file|-|10/05|08/05|_Unneeded (already trimmed sequences)_|
|**5**|Quality control <u>Illumina</u> on <u>trimmed BH</u> sequences|FastQC|10min|8min|10/05|08/05|**Done**|
|**6**|Quality control <u>Illumina</u> on <u>trimmed serum</u> sequences|FastQC|10min|7min|10/05|08/05|**Done**|
|**7**|Aligner - Mapping of <u>paired trimmed BH</u> reads to assembled genome|BWA|15-30min|43min _(mapping & converting to BAM)_|11/05|11/05 _compulsory_|**Done**|
|**8**|Aligner - Mapping of <u>paired trimmed serum</u> reads to assembled genome|BWA|15-30min|39min _(mapping & converting to BAM)_|11/05|11/05 _compulsory_|**Done**|
|**9**|Post-mapping analyses: Convert SAM to BAM & sort & index BAM files|SAMtools|30min|15min <br> _(only sorting & indexing)_|12/05|11/05 _compulsory_|**Done**|
|**10**|Read counting (features) <u>BH</u>|Htseq|10min-7h|55min|13/05|13/05|**Done**|
|**10**|Read counting (features) <u>Serum</u>|Htseq|10min-7h|59min|13/05|13/05|**Done**|
|**11**|Differential expression analysis (comparison of BHI medium & heat-inactivated serum)|DESeq2|few min|24sec <br> _(analysis & interpretation)_|14/05|19/05 _compulsory_|**Done**|
|**12**|Single nucleotide polymorphisms (SNPs) calling (**extra analysis**)|BCFtools|30min|--|11/05|19/05 _compulsory_|_Omitted (due to time constraints)_|
|**13**|Essential genes for growth in human serum based on the Tn-seq data analysis (**extra analysis**)|Similar pipeline to RNA-seq|30min|33min _(whole pipeline)_|15/05|19/05 _compulsory_|**Done**|