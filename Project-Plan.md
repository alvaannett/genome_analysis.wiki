## Aim 
*Leptospirillum ferriphilum* is an acidophilic and chemo-lithoautotrophic (meaning that they "make their own food" from chemicals found in minerals) bacteria. *L. ferriphilum* is one of the most prevalent iron oxidizers and it can survive solely on oxidizing Fe2+ to Fe3+. It is found in acidic and metal-rich environments such as mine drainage and acid rock.  *L. ferriphilums* special niche means that it can be used in biomining where living organisms extract metals from solid material. Biomining is considered more environmentally friendly than regular leaching and *L. ferriphilum* is thus of great interest. Even though it is an important species much is still unknown about how *L. ferriphilum* is adapted to its environment. Interesting aspects include metal resistance, oxidative stress and maintaining a neutral pH within the cell in acidic environments. Mapping the genome, transcriptome and proteome of *L. ferriphilum* is the first step of gaining greater understanding of the physiological processes involved in such adaption. This could among other things help improve the efficiency of biomining (Johnson 2014, Christel *et al.* 2018). 

The their article, Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species *Leptospirillum ferriphilum*, Christel *et al.* (2018) presents the first high quality, functionally annotated full reference genome for *L. ferriphilum*. In addition to this the genome was also analysed in combination with transcriptome and proteome data to map different biological processes and metabolic pathways. A differential gene expression and protein concentration analysis was also performed between *L. ferriphilum* grown in continuous culture and bioleaching culture. 

The aim of this project is to recreate some of the analysis performed by Christel *et al.* (2018).   

## Methods 
The analysis is divided in two parts. Firstly the genome will be assembled from long reads obtained by whole genome sequencing using PacBio. Secondly transcriptomics and differential gene expression analysis will be performed on mRNA-seq data obtained by the Illumina TruSeq Stranded total RNA kit. For the second analysis two treatments are considered (continuous and bioleaching culture) as mentioned in the introduction  

### Analysis 1 (Genome Assembly) 
**Data:** WGS 
| Analysis 	| Task                                             	| Software     	| Expected Running Time 	|
|----------	|--------------------------------------------------	|--------------	|-----------------------	|
| 1.1      	| Quality control of raw reads + Genome assembly   	| Canu         	| ~ 11,5 h (2 cores)    	|
| 1.2      	| Assembly quality assessment                      	| QUAST        	| < 15 min (1 core)     	|
| 1.3      	| Assembly quality assessment                      	| MUMmerplot   	| < 5 min (1 core)      	|
| 1.4      	| Structural and functional annotation             	| Prokka       	| < 5 min (2 cores)     	|
| 1.5      	| Structural and functional annotation             	| eggNOGmapper 	| ~ 1 h (HMM algorithm) 	|
| 1.6      	| Synteny comparison with a closely related genome 	| blastn       	|                       	|  

### Analysis 2 (Transcriptomics and Differential Gene Expression) 
**Data:** RNA-Seq 
| Analysis 	| Task                           	| Software           	| Expected Running time       	|
|----------	|--------------------------------	|--------------------	|-----------------------------	|
| 2.1      	| Quality control of raw reads   	| FastQC             	|                             	|
| 2.2      	| Trimming                       	| Trimmomatic        	| ~ 15 min per file (2 cores) 	|
| 2.3      	| Quality control after trimming 	| FastQC             	|                             	|
| 2.4      	| Mapping transcriptome          	| BWA                	| ~ 5 h (2 cores)             	|
| 2.5      	| Counting RNA-seq reads         	| Htseq              	| ~ 8 h                       	|
| 2.6      	| Differential Gene Expression   	| Deseq2 (R library) 	|                             	|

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
 