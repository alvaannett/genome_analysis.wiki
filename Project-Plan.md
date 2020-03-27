## Aim 
*Leptospirillum ferriphilum* is an acidophilic and chemo-lithoautotrophic (meaning that they "make their own food" from chemicals found in minerals) bacteria. *L. ferriphilum* is one of the most prevalent iron oxidizers and it can survive solely on oxidizing Fe2+ to Fe3+. It is found in acidic and metal-rich environments such as mine drainage and acid rock.  *L. ferriphilums* special niche means that it can be used in biomining where living organisms extract metals from solid material. Biomining is considered more environmentally friendly than regular leaching and *L. ferriphilum* is thus of great interest. Even though it is an important species much is still unknown about how *L. ferriphilum* is adapted to its environment. Interesting aspects include metal resistance, oxidative stress and maintaining a neutral pH within the cell in acidic environments. Mapping the genome, transcriptome and proteome of *L. ferriphilum* is the first step of gaining greater understanding of the physiological processes involved in such adaption. This could among other things help improve the efficiency of biomining (Johnson 2014, Christel *et al.* 2018). 

The their article, Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species *Leptospirillum ferriphilum*, Christel *et al.* (2018) presents the first high quality, functionally annotated full reference genome for *L. ferriphilum*. In addition to this the genome was also analysed in combination with transcriptome and proteome data to map different biological processes and metabolic pathways. A differential gene expression and protein concentration analysis was also performed between *L. ferriphilum* grown in continuous culture and bioleaching culture. 

The aim of this project is to recreate some of the analysis performed by Christel *et al.* (2018).   

## Methods 
The analysis is divided in two parts. Firstly the genome will be assembled from long reads obtained by whole genome sequencing using PacBio. Secondly transcriptomics and differential gene expression analysis will be performed on mRNA-seq data obtained by the Illumina TruSeq Stranded total RNA kit. For the second analysis two treatments are considered (continuous and bioleaching culture) as mentioned in the introduction  

### Analysis 1 (Genome Assembly) 
**Data:** WGS 
- Quality control of raw reads using **FastQC**  
- Genome assembly using **Canu** (designed for *de-novo* long read WGS) 
- Assembly quality assessment using **QUAST** (works without reference genome which we do not have) 
- Structural and functional annotation using **Prokka** and/or **Maker2** (works for prokaryotic genomes)  
- Synteny comparison with a closely related genome (**blastn** to find closely related genome, different ways to perform synteny...)   

### Analysis 2 (Transcriptomics and Differential Gene Expression) 
**Data:** RNA-Seq 
- Quality control of raw reads using **FastQC** 
- Trimming using **Trimmomatic**
- Quality control after trimming using **FastQC** 
- Mapping and counting RNA-seq reads
- Differential gene expression analysis 

## Workflow  

## Timeplan
| Week 	| Task                                                         	|
|------	|--------------------------------------------------------------	|
| 13   	| Research topic, understand article and work on project plan. 	|
| 14   	|                                                              	|
| 15   	|                                                              	|
| 16   	|                                                              	|
| 17   	|                                                              	|
| 18   	|                                                              	|
| 19   	|                                                              	|
| 20   	|                                                              	|
| 21   	|                                                              	|

## References
Christel S, Herold M, Bellenberg S, El Hajjami M, Buetti-Dinh A, Pivkin IV, Sand W, Wilmes P, Poetsch A, Dopson M. 2018. Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT. Applied and Environmental Microbiology, doi 10.1128/AEM.02091-17.

Johnson DB. 2014. Biomining—biotechnologies for extracting and recovering metals from ores and waste materials. Current Opinion in Biotechnology 30: 24–31.
 