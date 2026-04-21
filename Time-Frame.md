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
|**9**|Visualization of annotation|ACT|few min|2sec|20/04|-|**Done** _Interpretation_|
|**10**|Annotation <u>PacBio</u> (**extra analysis**)|EggNOGmapper|13h|N/A|21/04|28/04 _compulsory_|_Doing_ _Interpretation_|
|**11**|Plasmid identification <u>PacBio</u> (**extra analysis**)|BLAST|1h|4h45min|21/04|-|_Doing_|
|**12**|Antibiotic resistance analysis <u>PacBio</u> (**extra analysis**)|ResFinder|30min|5min|20/04|-|**Done** _Interpretation_|
|**13**|Genome - synteny comparison <u>PacBio</u> _E.faecium_ and _E.faecalis_ |BLAST|1min||21/04|05/05|**Done** _Interpretation_|
|**14**|Visualization of synteny comparison|ACT|few min||21/04|-|To Do|


## RNA-seq Analysis
|A/A|Step name|Estimated time|Personal Deadline|Official Deadline|Status|
|:-:|---------|--------------|:---------------:|:---------------:|:----:|
|**3**|Quality control <u>Nanopore</u> (**extra analysis**)|NOT NEEDED|-|-|-|-|-|
|**4**|Reads preprocessing <u>Illumina</u> (**extra analysis**)|Trimmomatic|50min/file||15/04|-|To Do|
|**5**|Reads preprocessing <u>Nanopore</u> (**extra analysis**)|Trimmomatic|50min/file||15/04|-|To Do|
|**6**|Quality control <u>Illumina</u> (**extra analysis**)|FastQC|10min||15/04|-|To Do|
|**11**|Quality control|10min|25/04|-|To Do|
|**12**|Reads preprocessing|50min/file|25/04|-|To Do|
|**13**|Quality control|10 min|25/04|08/05|To Do|
|**14**|Aligner - Mapping|15-30min|25/04|11/05 _compulsory_|To Do|
|**15**|Post-mapping analyses|-|26/04|11/05 _compulsory_|To Do|
|**16**|Read counting (features)|10min-7h|26/04|13/05|To Do|
|**17**|Differential expression analysis (comparison of BHI medium & heat-inactivated serum)|few min|28/04|19/05 _compulsory_|To Do|
|**18**|Single nucleotide polymorphisms (SNPs) calling (**extra analysis**)|-|28/04|19/05 _compulsory_|To Do|
|**19**|Essential genes for growth in human serum (**extra analysis**)|-|28/04|19/05 _compulsory_|To Do|