***
### 2020-03-30 
* Genome assembly with Canu have been submitted to UPPMAX. Bach code that was submitted can be found in *code/WGS/01_assembly_canu.sh*. The six files provided in *DNA_raw_reads* where used as input.  

* Since time is limited we have been provided with trimmed reads for the full data set. However I will preform quality control and trimming on part of the data to try this part of the analysis. I have chosen to do this on one sample from continuous culture and one sample from bioleaching culture. The sample name and treatment can be seen below. I have run FastQC on these samples (forward and reverse). Code for this can be found in *code/RNA/01_quality_raw_reads_fastqc.sh*

| Sample Name 	| Treatment   	|
|-------------	|-------------	|
| ERR2036629  	| Continous   	|
| ERR2117290  	| Bioleaching 	|

* I have tried running things on UPPMAX both in interactive mode and by submitting a job to the queue!
***
### 2020-03-31 
* The first genome assembly is done. I will spend some time today understanding the output from both Canu and FastQC which I ran yesterday for two of the samples. I will also check the quality of the assembly with QUAST and MUMmer. 

* QUAST was run on the assembly using the provided reference genome. The code for this analysis can be found in *code/WGS/02_quality_quast.sh*. 

* Assembled genome was aligned with the provided reference using nucmer. The code for this can be found in *code/WGS/03_quality_align_nucmer*.  
***