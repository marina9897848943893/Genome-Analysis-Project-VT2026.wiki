# Genome assembly with Nanopore and Illumina reads
### 1. Which assembly is more suitable for downstream analyses? Why?
While both Illumina-Nanopore and PacBio assemblies produce genome sizes within the expected range and show no signs of contamination based on GC content distribution, their levels of contiguity and completeness differ substantially. <br>
The Illumina–Nanopore assembly is more fragmented, as indicated by its higher number of contigs, lower N50 value, and uneven coverage, which may affect the reliability of further downstream analyses. <br>
In contrast, the PacBio assembly demonstrates superior performance across all important assembly metrics, including contiguity and completeness, indicating a near-complete genome assembly. <br>
All in all, the PacBio assembly is the most reliable and highest-quality assembly. Therefore, all subsequent analyses will be performed exclusively using PacBio sequence reads.

### 2. What is the size of the largest contig of each assembly?
As can be seen in the reports, the largest contig of the Illumina-Nanopore assembly consists of 840748 bases, while the PacBio one of 2775136 bases.

### 3. Which assembly do you think is more accurate?
As mentioned above, the PacBio assembly is the most reliable and highest-quality assembly, which is why all subsequent analyses were performed exclusively using PacBio sequence reads.

### 4. Compare total assembly length to known/expected genome size. 
The total assembly length using Illumina and Nanopore is 3134737 bases, while using PacBio is 3155800 bases. On the other hand, the expected genome size of _E. faecium_ is 3.2 Mb. Therefore, both assemblies fall really close to the expected one.

# Assembly evaluation extra methods (BUSCO and Mummerplot/ACT)
### 1. Which BUSCO dataset did you use in your analysis and why?
Since the organism of interest is bacterium, I have used the ```-l bacteria_odb10``` dataset. It’s the recommended dataset for bacterial genome completeness checks.

### 2. Identify one BUSCO gene marked as “Fragmented”. Why do you think it was marked as fragmented?
The fragmented BUSCO genes can be found by:
```bash
$ grep "Fragmented" full_table.tsv
```
| Busco id     | Status|  Sequence    |    Gene Start  |    Gene End  |      Strand | Score  | Length | OrthoDB url   |  Description|
|-|-|-|-|-|-|-|-|-|-|
|1346419at2|Fragmented |     tig00000001     |1270337| 1269786 |-    |   175.0 |  154    | https://v10-1.orthodb.org/?query=1346419at2 |Flavoprotein|
|1990650at2 |     Fragmented |     tig00000001 |    49375|   49115   |-|       79.8 |   60    |  https://v10-1.orthodb.org/?query=1990650at2| Ribosomal silencing factor RsfS|

The fragmented BUSCOs from genome assembly assessments are only partially recovered in the assembly. This might be because these genes are just too divergent or have very complex gene structures, thus making them very hard to locate and predict in full _(for references see BUSCO manual)_.


### 3. Identify one BUSCO gene marked as “Multi-copy.” How many copies are present, and what is the function of this gene?
There are no genes marked as "Multi-copy", but there are genes marked as "Duplicates". Namely by 'Duplicated" BUSCO means that it has found more than one copy of a gene that should normally be single‑copy. And these are:
```bash
$ grep "Duplicated" full_table.tsv
```
| Busco id     | Status|  Sequence    |    Gene Start  |    Gene End  |      Strand | Score  | Length | OrthoDB url   |  Description|
|-|-|-|-|-|-|-|-|-|-|
|504464at2 |      Duplicated  |    tig00000001 |    689026 | 687461 | -   |    303.9  | 233  |   https://v10-1.orthodb.org/?query=504464at2 | GMP synthase|
|504464at2  |     Duplicated   |   tig00000002  |   123289 | 124902 | +    |   301.6  | 233   |  https://v10-1.orthodb.org/?query=504464at2  |GMP synthase|
|1419877at2  |    Duplicated    |  tig00000001   |  1776989| 1778014 |+    |   277.4  | 260   |  https://v10-1.orthodb.org/?query=1419877at2 |glycerol-3-phosphate dehydrogenase|
|1419877at2   |   Duplicated    |  tig00000001    | 1552761 |1553780 |+     |  267.4   |260  |   https://v10-1.orthodb.org/?query=1419877at2 |glycerol-3-phosphate dehydrogenase|

As can be seen from the above table, there are two genes that are marked as duplicates, that each show up twice. The first one is a GMP synthase, which is an enzyme that converts xanthosine monophosphate to guanosine monophosphate. The second one is a glycerol-3-phosphate dehydrogenase, and is main role is to convert glycerol-3-phosphate to dihydroxyacetone phosphate.

### 4. How did you filter the alignments for your synteny plot?
For the synteny plots using MUMmerplot, I used both a relaxed filter ```delta-filter -i 70 -l 1000``` and a 1-1 strict one ```delta-filter -1```, to be able to explore different levels of sequence similarity.

### 5. What type of rearrangements can you see in your synteny plot?
This approach resulted in the following two dotplots: <br>
<img width="600" height="600" alt="assembled_vs_reference_relaxed" src="https://github.com/user-attachments/assets/ffde270a-4859-48d3-92e7-4c4f8dc037ca" />
<br>
_Figure 1. Resulting dotplot of the comparison between E. faecium assembled contigs and E. faecium reference genome with the relaxed filtering_
<br>

<img width="600" height="600" alt="assembled_vs_reference_1to1" src="https://github.com/user-attachments/assets/ccf23086-9420-4d20-b8dc-5fb4ea76eb33" />

_Figure 2. Resulting dotplot of the comparison between E. faecium assembled contigs and E. faecium reference genome with the 1-1 filtering_ 
<br>

Every dot or line represents a region of similarity between the two sequences. <br>
The comparison using relaxed filtering resulted in scattered alignment patterns with a couple of continuous diagonal lines, which suggest conserved aligned regions. The scatterdots are likely due to the fragmented assembly of the _E. faecium_ contigs. <br>
In contrast, the 1‑to‑1 filter resulted in a few diagonal lines, which indicate that the query sequence aligns in the same order/orientation as the reference one. <br>
Together, the two plots show that the overall structure of the assembly is highly consistent with the reference. <br>
_(see References page)_

# Annotation refinement
Unfortunately due to time constraints, I decided to skip the annotation refinement questions, even though I did the corresponding analysis using EggNOGmapper software. The analysis can be viewed here: [Orthology-based functional genome annotation of PacBio assembly](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/wiki/Annotation)


# Plasmid identification
### 1. Based on your BLAST results, how many total plasmids did you identify in your E. faecium (canu) assembly? Assemblers sometimes break a single true plasmid into multiple smaller contigs. Did you find evidence of a single plasmid being fragmented across multiple contigs in your assembly? If yes: Choose one specific case study. State the exact tig numbers involved, and explain the analyses that you performed to prove these separate contigs actually belong to the same plasmid. Provide screenshots of your results to support your explanation.
To identify which the plasmids that each of the contigs of my assembly correspond to, I used BLAST, after separating the contigs into individual FASTA files and excluding the first and longest contig, as it represents the chromosome. Then, each remaining contig was analyzed using the BLAST tool to identify the plasmid sequences. For each BLAST result, the top hit (i.e., the one with the highest sequence similarity) that also had "Enterococcus faecium strain E745" as its species name, was selected to determine the corresponding plasmid using the NCBI GenBank database _(see corresponding wiki page [Plasmid Identification](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/wiki/Plasmid-Identification) for more info)_. 

The identified plasmids were the following:
|Contig name|Accession number|Corresponding plasmid|
|-----------|----------------|---------------------|
|tig00000001|-|Chromosome|
|tig00000002|CP014530.1|Enterococcus faecium strain E745 plasmid pl1, complete sequence|
|tig00000003|CP014534.1|Enterococcus faecium strain E745 plasmid pl5, complete sequence|
|tig00000004|CP014530.1|Enterococcus faecium strain E745 plasmid pl1, complete sequence|
|tig00000005|CP014531.1|Enterococcus faecium strain E745 plasmid pl2, complete sequence|
|tig00000006|CP014534.1|Enterococcus faecium strain E745 plasmid pl5, complete sequence|
|tig00000007|CP014533.1|Enterococcus faecium strain E745 plasmid pl4, complete sequence|
|tig00000009|CP014535.1|Enterococcus faecium strain E745 plasmid pl6, complete sequence|
|tig00000010|CP014532.1|Enterococcus faecium strain E745 plasmid pl3, complete sequence|
|tig00000011|CP014532.1|Enterococcus faecium strain E745 plasmid pl3, complete sequence|

Each of the plasmids identified in the original study are also successfully found in my assembly as well. However, some contigs were aligned to the same plasmids, which is an indication of a small fragmentation in the assembly (which also might have impact the difference in the contig number between the original study and what I have found). For example ```tig00000002``` and ```tig00000004``` both correspond to the plasmid1, and ```tig00000010``` and ```tig00000011``` to the plasmid3. <br>
The reason for this might be that they assembled the genome using PacBio reads and then also using Nanopore and Illumina reads for polishing and detecting certain gaps, while I used PacBio reads alone.

### 2. Based on your (canu) assembly output, which specific contigs did you identify as circular plasmids? Please list their exact tig numbers and provide a screenshot of your terminal showing the circularity evidence.
Circular evidence can be found if ```suggestCircular=yes```.
```bash
$ grep '>' E.faeciumE745.contigs.fasta
>tig00000001 len=2775136 reads=12700 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=4950-2769875
>tig00000002 len=218569 reads=697 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-218569
>tig00000003 len=28879 reads=49 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-28879
>tig00000004 len=14734 reads=7 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-14734
>tig00000005 len=40013 reads=154 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=5972-38394
>tig00000006 len=15016 reads=18 class=contig suggestRepeat=no suggestBubble=yes suggestCircular=no trim=0-15016
>tig00000007 len=16122 reads=10 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=2493-13248
>tig00000009 len=24834 reads=30 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-24834
>tig00000010 len=15455 reads=17 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=2295-11613
>tig00000011 len=7042 reads=1 class=contig suggestRepeat=yes suggestBubble=no suggestCircular=no trim=0-7042
```
Therefore, the contigs ```tig00000001```, ```tig00000005```, ```tig00000007``` and ```tig00000010``` show circular evidence _(for references see Canu manual)_.

### 3. Select one of the circular contigs that you identified as a plasmid in Q2. Run a BLAST search against Enterococcus faecium using the sequence from that specific contig. In your top 10 hits, is the E745 strain present? Provide a screenshot of your BLAST results showing the top hits and clearly state which tig number you chose to search.
The contig ```tig00000001``` is excluded for this search, as it is the entire chromosome of the _E. faecium_. And since I used UPPMAX environment to complete this search, I cannot provide a screenshot from BLAST NCBI website, but the top 10 hits of contig ```tig00000005``` are the following:
```bash
$ head -n 10 tig00000005_blast.txt
```
| qseqid      | sseqid                                   | pident   | length | mismatch | gapopen | qstart | qend  | sstart | send  | evalue | bitscore | stitle |
|-------------|-------------------------------------------|----------|--------|----------|---------|--------|-------|--------|-------|--------|----------|--------|
| tig00000005 | gi\|1072836838\|gb\|CP014531.1\| | 99.978   | 26733  | 0        | 5       | 13285  | 40013 | 32423  | 5693  | 0.0    | 49328    | Enterococcus faecium strain E745 plasmid pl2, complete sequence |
| tig00000005 | gi\|1072836838\|gb\|CP014531.1\| | 99.940   | 13286  | 1        | 6       | 1      | 13284 | 13281  | 1     | 0.0    | 24484    | Enterococcus faecium strain E745 plasmid pl2, complete sequence |
| tig00000005 | gi\|1072836838\|gb\|CP014531.1\| | 100.000  | 811    | 0        | 0       | 29521  | 30331 | 4680   | 5490  | 0.0    | 1498     | Enterococcus faecium strain E745 plasmid pl2, complete sequence |
| tig00000005 | gi\|1072836838\|gb\|CP014531.1\| | 99.877   | 814    | 1        | 0       | 7792   | 8605  | 15375  | 16188 | 0.0    | 1498     | Enterococcus faecium strain E745 plasmid pl2, complete sequence |
| tig00000005 | gi\|1072836838\|gb\|CP014531.1\| | 100.000  | 811    | 0        | 0       | 24537  | 25347 | 16187  | 15377 | 0.0    | 1498     | Enterococcus faecium strain E745 plasmid pl2, complete sequence |
| tig00000005 | gi\|1072836838\|gb\|CP014531.1\| | 100.000  | 811    | 0        | 0       | 29522  | 30332 | 21172  | 20362 | 0.0    | 1498     | Enterococcus faecium strain E745 plasmid pl2, complete sequence |
| tig00000005 | gi\|1072836838\|gb\|CP014531.1\| | 100.000  | 810    | 0        | 0       | 24537  | 25346 | 4681   | 5490  | 0.0    | 1496     | Enterococcus faecium strain E745 plasmid pl2, complete sequence |
| tig00000005 | gi\|1072836838\|gb\|CP014531.1\| | 99.877   | 813    | 1        | 0       | 24537  | 25349 | 11222  | 10410 | 0.0    | 1496     | Enterococcus faecium strain E745 plasmid pl2, complete sequence |
| tig00000005 | gi\|1072836838\|gb\|CP014531.1\| | 99.877   | 813    | 1        | 0       | 34487  | 35299 | 21172  | 20360 | 0.0    | 1496     | Enterococcus faecium strain E745 plasmid pl2, complete sequence |
| tig00000005 | gi\|1072836838\|gb\|CP014531.1\| | 99.877   | 813    | 1        | 0       | 2063   | 2875  | 21172  | 20360 | 0.0    | 1496     | Enterococcus faecium strain E745 plasmid pl2, complete sequence |

Indeed, the _E. faecium_ E745 strain is present in the first ten hits!

### 4. Looking at the E745 strain hit from the BLAST search you just performed, what is the exact Accession Number and the Percentage Identity? Provide a screenshot that displays both of these values for your specific hit.
Looking at the top percentage identity ```pident```, which in this case is hit number 3, the exact percentage identify is in fact 100% and the accession number is included under ```sseqid```, namely ```CP014531.1```.

| qseqid      | sseqid                                   | pident   | length | mismatch | gapopen | qstart | qend  | sstart | send  | evalue | bitscore | stitle |
|-------------|-------------------------------------------|----------|--------|----------|---------|--------|-------|--------|-------|--------|----------|--------|
| tig00000005 | gi\|1072836838\|gb\|CP014531.1\| | 100.000  | 811    | 0        | 0       | 29521  | 30331 | 4680   | 5490  | 0.0    | 1498     | Enterococcus faecium strain E745 plasmid pl2, complete sequence |



# Evaluating antibiotic resistance potential
### 1. How many antibiotics is the strain predicted to be resistant to? And sensitive?
From the output of ResFinder, the resistance is shown by a red box, whereas the sensititvity by an orange one: <br>

<img width="950" height="400" alt="image" src="https://github.com/user-attachments/assets/fe3226c9-4fc0-47d6-9fb0-252907325234" />
<br> _Figure 3. A screenshot from the ResFinder page that shows the resistance of E. faecium to specific antibiotics, where the red box indicates more resistance to that specific class._
<br> Thus, the _E. faecium_ E745 strain exhibits resistance to the following antibiotics, as summarized in the table alongside the results reported in the original study.

|Antimicrobial|Class|Original study|
|-------------|-----|--------------|
|vancomycin|glycopeptide|✓|
|teicoplanin|glycopeptide|✗|
|gentamicin|aminoglycoside|✓ (Paper states that _" E. faecium acquired resistance to multiple antibiotics, including-lactams, aminoglycosides"_ - doesn't specify aminoglycosides)|
|tobramycin|aminoglycoside|✓ (Paper states that _" E. faecium acquired resistance to multiple antibiotics, including-lactams, aminoglycosides"_ - doesn't specify aminoglycosides)|
|dibekacin|aminoglycoside|✓ (Paper states that _" E. faecium acquired resistance to multiple antibiotics, including-lactams, aminoglycosides"_ - doesn't specify aminoglycosides)|
|netilmicin|aminoglycoside|✓ (Paper states that _" E. faecium acquired resistance to multiple antibiotics, including-lactams, aminoglycosides"_ - doesn't specify aminoglycosides)|
|sisomicin|macrolide|✗|
|erythromycin|macrolide|✗|
|telithromycin|streptogramin b|✗|
|quinupristin|streptogramin b|✗|
|pristinamycin ia|streptogramin b|✗|
|virginiamycin s|streptogramin b|✗|


All in all, the resistance profile predicted by ResFinder is largely consistent with the findings reported in the original study. In particular, resistance to aminoglycosides and glycopeptides (specifically vancomycin) was identified in both analyses. Howver, the original study also reported resistance to β-lactam antibiotics, but no corresponding resistance genes were identified by ResFinder _(for more information take a look at the corresponding wiki page [Antibiotic resistance](https://github.com/marina9897848943893/Genome-Analysis-Project-VT2026/wiki/Antibiotic-Resistance).

### 2. Which mutation in the gene gyrA confers resistance to nalidixic acid and ciprofloxacin? And in the gene parC?
My results showed no resistance to nalidixic acid and ciprofloxacin. <br>
The genes that confer resistance based on my results are the following: <br>
<img width="736" height="518" alt="image" src="https://github.com/user-attachments/assets/4b7e6748-2272-475e-81f7-b8c871ca7c44" />
_Figure 4. A screenshot from the ResFinder page that shows the resistant genes of E. faecium_ <br>
The acquired differences might be due to the different assembly or even pipeline used.

### 3. Which mapping method uses ResFinder?
ResFinder uses BLASTn alignment of the input genome/contigs (can even be partial) against a curated database of known antimicrobial resistance genes, to be able to identify acquired antimicrobial resistance genes _(see References page)_.

### 4. Why is it important to evaluate the antibiotic resistance potential of a bacterial strain?
The increasing emergence of antimicrobial resistance, is one of the most important health threats globally. Therefore, the ability to determine the resistant bacterial isolates and resistance genes, can prove invaluable inunderstanding the evolution and the underlying mechanisms behind the development of antimicrobial resistance. Additionally, it can also aid in designing the appropriate and individualized treatment _(see References page)_.

