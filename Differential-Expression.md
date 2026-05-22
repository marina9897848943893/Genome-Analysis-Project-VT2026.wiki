# Differential expression analysis
This step was performed to identify which genes are significantly up or downregulated between different experimental conditions, namely rich medium (BH) and serum conditions, using the DESeq2 software and the an R script in UPPMAX environment, that can be found here: [DESeq2 R script](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/blob/main/code/DESeq2_analysis.R). <br> Then a created a bash script to be able to run this R script in UPPMAX environment.

```bash
# Load modules
module load R/4.5.1-gfbf-2024a
module load R-bundle-Bioconductor/3.20-foss-2024a-R-4.4.2

# Run Rscript
R
Rscript DESeq2_analysis.R
```

### Discussion
The first thought was to create a Volcano plot, alongside with the MA plot, but for unknown reasons the _EnhancedVolcano_ library couldn't be found in UPPMAX so I run that part in Rstudio, using this code: [Rscript volcano plot](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/blob/main/code/DESeq2_analysis_volcano.R). <br> Generally, the MA plots and the volcano ones, compare two experimental conditions and see in what way the genes are differentially expressed. <br> _(see References page)_
<br>
<img width="567" height="670" alt="image" src="https://github.com/user-attachments/assets/ed8a1af2-a9a7-4730-9350-2095b0faef18" />
<br>
_Figure 1. MA plot - Each dot represents a gene. If the gene is not differentially expressed between the two conditions, then it's closer to the middle line. Otherwise, genes that are upregulated in have a value of log2FC > 0 and genes that are downregulated, a value of log2FC < 0._ <br>
<img width="562" height="559" alt="image" src="https://github.com/user-attachments/assets/d481900c-2569-4714-a79a-2689a3edc494" />
<br>
_Figure 2. Volcano plot - Genes on the right are upregulated and on the left are the downregulated ones._
<br>
# Biological interpretation
To identify the gene names from the differential expression analysis .csv file, the .tsv file from the annotation of the assembled genome using the Prokka software, had to be used. This step was performed in UPPMAX using an R script, which can be found here: [Rscript interpretation](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/blob/main/code/Interpretation_analysis.R)

### Discussion
Some of the genes that are upregulated in serum conditions are shown below: <br>

|GeneID | baseMean | log2FoldChange | lfcSE | stat | pvalue | padj | ftype | length_bp | gene | EC_number | COG | product|
|-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --|
| PHJJKLOP_00035 | 14175.5994432833 | 4.30818415913793 | 0.0705655514655035 | 61.0522283134714 | 0 | 0 | CDS | 1545 | pbuO |   | COG2252 | Guanine/hypoxanthine permease PbuO|
| PHJJKLOP_00044 | 781.722407750587 | 1.22967196075043 | 0.0894657942843575 | 13.7446045227302 | 5.48720726844464e-43 | 1.89707835585719e-42 | CDS | 648 |   |   |   | hypothetical protein|
| PHJJKLOP_00074 | 22400.7723581867 | 4.36222223682918 | 0.0753582458348727 | 57.886462038777 | 0 | 0 | CDS | 321 |   |   |   | hypothetical protein|
| PHJJKLOP_00085 | 2263.24205320351 | 2.3005823473503 | 0.0740077844277952 | 31.0856805826262 | 3.76105779841014e-212 | 4.3815591628171e-211 | CDS | 471 | crtK-2 |   | COG3476 | Tryptophan-rich protein TspO|
| PHJJKLOP_00087 | 13344.8226507325 | 1.02503703152139 | 0.0685125275619755 | 14.9613080701796 | 1.31417313437072e-50 | 4.99319081764714e-50 | CDS | 201 | cspD |   | COG1278 | Cold shock protein CspD|
| PHJJKLOP_00090 | 413.221459766894 | 1.089208567973 | 0.105623635525804 | 10.3121669932191 | 6.20853643965882e-25 | 1.64353298853568e-24 | CDS | 900 | czcD |   | COG1230 | Cadmium, cobalt and zinc/H(+)-K(+) antiporter|
| PHJJKLOP_00136 | 675.126238235932 | 1.75717875444515 | 0.0911453302485803 | 19.278867602463 | 8.08266086366246e-83 | 4.32906737492046e-82 | CDS | 570 |   |   |   | hypothetical protein|
| PHJJKLOP_00137 | 6358.61043367006 | 1.13465916643028 | 0.0561613991832433 | 20.2035416305801 | 9.11217953242651e-91 | 5.10896358054026e-90 | CDS | 1233 | pepS | 3.4.11.- | COG2309 | Aminopeptidase PepS|
| PHJJKLOP_00146 | 18.3244853407014 | 2.57429543514713 | 0.502824341692821 | 5.11967146713789 | 3.06068377261073e-07 | 5.29386898624871e-07 | CDS | 1026 |   |   |   | hypothetical protein|
|PHJJKLOP_00150 | 47.8277206802427 | 2.39951249741112 | 0.305786720451024 | 7.84701341468307 | 4.26061693310856e-15 | 9.27055748381325e-15 | CDS | 447 |   |   |   | hypothetical protein|

_Table 1. First ten lines of .csv annotated file that contains the upregulated genes in serum._
<br>

Below, the same results from the original paper are shown: <br>

|Synonym | Chromosome/Plasmid | Name | Product | Fold HSerum/BHI RNA-Seqa | q HSerum/BHI RNA-Seqb|
|-- | -- | -- | -- | -- | --|
|EfmE745_01939 | Chromosome | purL | Phosphoribosylformylglycinamidine synthase 2 | 422.56 | 0 |
|EfmE745_01937 | Chromosome | purM | Phosphoribosylformylglycinamidine cyclo-ligase | 322.70 | 0|
|EfmE745_01935 | Chromosome | purH | Bifunctional purine biosynthesis protein PurH | 287.82 | 0|
|EfmE745_01934 | Chromosome | purD | Phosphoribosylamine--glycine ligase | 266.60 | 0|
|EfmE745_01936 | Chromosome | purN | Phosphoribosylglycinamide formyltransferase | 260.33 | 0|
|EfmE745_01881 | Chromosome | - | hypothetical protein | 202.95 | 0|
|EfmE745_01665 | Chromosome | gspA_2 | General stress protein A | 197.50 | 0|
|EfmE745_01664 | Chromosome | gspA_1 | General stress protein A | 196.00 | 0|
|EfmE745_01667 | Chromosome | corA_2 | Magnesium transport protein CorA | 175.33 | 0|
|EfmE745_00732 | Chromosome | chbC | N,N'-diacetylchitobiose permease IIC component | 173.50 | 0|


*Table 2. First ten lines of the file that contains the upregulated genes in serum taken from the additional files of the original paper.*

*Additional file 4. E745 genes that exhibited significant (q&lt;0.001 and fold-change&gt;2) differential expression in human serum, as determined by RNA-Seq.* 


To identify which genes are included in the results of the original paper, I used this R script in Rstudio: [Common genes](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/blob/main/code/Differences_original_project.R)

This shows that 124 genes from my dataset are also identified as upregulated in the original study: <br> <br>

|A/A|Common genes|A/A|Common genes|A/A|Common genes|A/A|Common genes|
|:-:|------------|:-:|------------|:-:|------------|:-:|------------|
|**1**|pbuO|**32**|dapA|**63**|phoR_2|**94**|pyrR|
|**2**|mecA|**33**|dapB|**64**|phoP|**95**|fhs1|
|**3**|spxA_1|**34**|asd|**65**|yfiY|**96**|cysK|
|**4**|cypC|**35**|yclM|**66**|argS|**97**|tkt|
|**5**|adeC|**36**|argR_1|**67**|xpkA_1|**98**|gap_2|
|**6**|prsA_1|**37**|algC|**68**|xpkA_2|**99**|ydhF|
|**7**|licA_1|**38**|ohrB_1|**69**|gdhIV|**100**|purD|
|**8**|thiT|**39**|ydbD|**70**|glcU_2|**101**|purH|
|**9**|mutS_1|**40**|vioD|**71**|ydeA|**102**|purN|
|**10**|purA|**41**|ndk|**72**|pphA|**103**|purM|
|**11**|pox5|**42**|manX_1|**73**|nrdR|**104**|purL|
|**12**|oppD_1|**43**|manX_2|**74**|yidA_3|**105**|purB|
|**13**|yclQ|**44**|nlhH|**75**|gspA_1|**106**|purK|
|**14**|queT_2|**45**|dppE|**76**|gspA_2|**107**|purE|
|**15**|bioY2|**46**|oppB|**77**|yghA|**108**|xpt|
|**16**|msrB|**47**|dppC|**78**|yckB|**109**|yqiK|
|**17**|brnQ_1|**48**|oppD_2|**79**|yecS_2|**110**|yuaF|
|**18**|ctc|**49**|oppF_2|**80**|malL_2|**111**|dcuS_1|
|**19**|adhE|**50**|niaX|**81**|hmpT|**112**|ssuB|
|**20**|kdgA|**51**|mgsA|**82**|pdxK|**113**|folT_2|
|**21**|kdgK|**52**|folT_1|**83**|ysnF|**114**|tuf_2|
|**22**|nnrD|**53**|manX_3|**84**|cmpD|**115**|yvgN|
|**23**|pepA|**54**|pepC|**85**|pyrE|**116**|manP_2|
|**24**|hchA|**55**|yhaX|**86**|pyrDB|**117**|hisK|
|**25**|npr_1|**56**|yrrK|**87**|pyrK_1|**118**|hsdS|
|**26**|dhaK|**57**|gloA|**88**|pyrK_2|**119**|ohrB_2|
|**27**|rbsD|**58**|rpoN1|**89**|carB|**120**|manZ_8|
|**28**|rbsK|**59**|pstB3_1|**90**|carA|**121**|pemK|
|**29**|spxA_2|**60**|ponA_1|**91**|pyrC|**122**|vanX|
|**30**|lysA|**61**|yheH|**92**|pyrB|**123**|ligA_2|
|**31**|dapF|**62**|acyP|**93**|pyrP|**124**|yoeB_2|

_Table 1: This dataset contains the common genes from the results of the original paper and my project._
<br>

The most important genes are the ones that are involved in de novo nucleotide biosynthesis (pyr and pur genes) and the man genes that encode a phosphotransferase system subunit (manZ_8, manP_2, manX_1 manX_2 and manX_3). <br> However, some deviations from the results of the original paper are normal, as I have used different genome assembly, different annotation, and different pipeline in general.
