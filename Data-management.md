# Space Needed 
It is difficult to determine before doing any analysis how much space will be needed in advance. That being said, I am aware that my home directory has 32GB of storage, which I will try to stay within. However, if I come across any problems (_e.g._ some softwares requiring more storage to run), then I will use the "nobackup" folder located in /proj/uppmax2026-1-61/nobackup/work/, to store files.

# Data Storage and File System
Raw data that will be used are included in the project folder on UPPMAX. Any analyses that will be done will be saved in the corresponding folder in UPPMAX.
<br> The file system created in UPPMAX (in the GitHub cloned folder) is shown below: <br>
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/0dacfe2b-0189-43b9-a957-e8bce6b7f476" />
<br> _(The rest of the folders will be created once I identify which out of the two assemblies worked better, so I can continue with only the "better" data. Also the folders "Trimmed*" may not be used if the quality metrics of the non-trimmed sequences are better compared to the trimmed ones.)_

# Types of Data
|Type of Data|Sample name|Description|
|------------|-----------|-----------|
|Genome sequencing|_E. faecium_ strain E745|Enterococci genome sequenced using Illumina, Nanopore and PacBio technologies|
|RNA-seq|_E. faecium_ strain E745 in rich medium|Transcriptomic data collected under rich lab medium conditions|
|RNA-seq|_E. faecium_ strain E745 in heat-inactivated serum|Transcriptomic data obtained under heat-inactivated serum conditions|
|Tn-seq|_E. faecium_ strain E745 mutant library|Identify important genes for growth in human serum|

# Metadata
The metadata for this study can be found at the NCBI website in the SRA database under BioProject number PRJEB19025, and are provided as a table [SraRunTable.csv](https://github.com/user-attachments/files/26645193/SraRunTable.csv).