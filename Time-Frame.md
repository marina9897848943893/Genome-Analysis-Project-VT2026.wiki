# Schedule of the analyses including checkpoints

### **21/05 Project Deadline!**
### **26/05 Project Presentation!**

|A/A|Step name|Software|Estimated time|Actual time|Personal Deadline|Official Deadline|Status|
|:-:|---------|--------|:------------:|:---------:|:---------------:|:---------------:|:----:|
|**1**|Quality control <u>PacBio</u>|FastQC|10min||15/04|-|To Do|
|**2**|Quality control <u>Illumina</u> (**extra analysis**)|LongQC|10min|18sec|15/04|-|**Done**|
|**3**|Quality control <u>Nanopore</u> (**extra analysis**)|LongQC|10min||15/04|-|To Do|
|**4**|Reads preprocessing <u>PacBio</u>|Trimmomatic|50min/file||15/04|-|To Do|
|**5**|Reads preprocessing <u>Illumina</u> (**extra analysis**)|Trimmomatic|50min/file||15/04|-|To Do|
|**6**|Reads preprocessing <u>Nanopore</u> (**extra analysis**)|Trimmomatic|50min/file||15/04|-|To Do|
|**7**|Quality control <u>PacBio</u>|FastQC|10min||15/04|-|To Do|
|**8**|Quality control <u>Illumina</u> (**extra analysis**)|LongQC|10min||15/04|-|To Do|
|**9**|Quality control <u>Nanopore</u> (**extra analysis**)|LongQC|10min||15/04|-|To Do|
|**10**|DNA assembly <u>PacBio</u>|Canu|2-2.5h||15/04|16/04 _compulsory_|To Do|
|**11**|DNA assembly <u>Illumina</u> (**extra analysis**)|SPAdes|2-2.5h||15/04|16/04 _compulsory_|To Do|
|**12**|DNA assembly <u>Nanopore</u> (**extra analysis**)|SPAdes|2-2.5h||15/04|16/04 _compulsory_|To Do|
|**13**|Assembly evaluation <u>PacBio</u>|Quast|15min||15/04|21/04|To Do|
|**14**|Assembly evaluation <u>Illumina</u> (**extra analysis**)|Quast|15min||15/04|21/04|To Do|
|**15**|Assembly evaluation <u>Nanopore</u> (**extra analysis**)|Quast|15min||15/04|21/04|To Do|
|**16**|Assembly evaluation <u>PacBio</u> (**extra analysis**)|BUSCO|30min||16/04|21/04|To Do|
|**17**|Assembly evaluation <u>Illumina</u> (**extra analysis**)|BUSCO|30min||16/04|21/04|To Do|
|**18**|Assembly evaluation <u>Nanopore</u> (**extra analysis**)|BUSCO|30min||16/04|21/04|To Do|
|**19**|Check which assembly is best to continue|-|-|-|16/04|-|To Do|
|**20**|Annotation|Prokka|5min||17/04|28/04 _compulsory_|To Do|
|**21**|Annotation (**extra analysis**)|EggNOGmapper|13h||18/04|28/04 _compulsory_|To Do|
|**22**|Plasmid identification (**extra analysis**)|PlasmidFinder|1h||19/04|-|To Do|
|**23**|Antibiotic resistance analysis (**extra analysis**)|ResFinder|30min||19/04|-|To Do|
|**24**|Genome comparison - Homology search|BLAST|1min||19/04|05/05|To Do|
|**25**|Visualization|IGV / ACT|few min||19/04|-|To Do|


## RNA-seq Analysis
|A/A|Step name|Estimated time|Personal Deadline|Official Deadline|Status|
|:-:|---------|--------------|:---------------:|:---------------:|:----:|
|**11**|Quality control|10min|25/04|-|To Do|
|**12**|Reads preprocessing|50min/file|25/04|-|To Do|
|**13**|Quality control|10 min|25/04|08/05|To Do|
|**14**|Aligner - Mapping|15-30min|25/04|11/05 _compulsory_|To Do|
|**15**|Post-mapping analyses|-|26/04|11/05 _compulsory_|To Do|
|**16**|Read counting (features)|10min-7h|26/04|13/05|To Do|
|**17**|Differential expression analysis (comparison of BHI medium & heat-inactivated serum)|few min|28/04|19/05 _compulsory_|To Do|
|**18**|Single nucleotide polymorphisms (SNPs) calling (**extra analysis**)|-|28/04|19/05 _compulsory_|To Do|
|**19**|Essential genes for growth in human serum (**extra analysis**)|-|28/04|19/05 _compulsory_|To Do|