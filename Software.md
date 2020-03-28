This page briefly describes the software that will be used during the project and why it has been chosen. 

# Analysis 1 

### Canu - Genome Assembly 
Canu is an assembler specifically developed for long reads from PacBio or Oxford Nanopore. It accepts compressed FASTQ and FASTA files which suits our purposes and outputs FASTA files. Canu performs correction, trimming and assembly in one pipeline to produce high quality contings. In the correction phase the accuracy of bases are improved, in the trimming phase reads are trimmed by removing low quality sequences and in the assembly phase reads will be organized into consensus contings. In this project we want to assemble a prokaryotic genome from PacBio data and Canu is thus a good choice. 

See: https://canu.readthedocs.io/en/latest/

### QUAST, MUMmerplot - Assembly Quality Assessment

It is important to assess the quality of the produced *de novo* assembly since assembler software will always produce an output if the input data is in the right format. To assess the quality of an *de novo* assemblies there are different software options. 

QUAST is such a software which computes a number of metrics and creates plots based on the assembly and the raw reads. This will aid in assessing if the assembled genome looks reasonable compared to the raw reads. QUAST does not require a reference genome which does not exist for *L. ferriphilum*. QUAST accepts the assembled genome as compressed FASTA files and PacBio raw reads as compressed FASTQ files. 

See: http://quast.sourceforge.net/docs/manual.html

MUMmperplot is another software which can be used to assess the quality of a genome assembly. It requires 

See: http://mummer.sourceforge.net/manual/#1vs1nucmer



### Prokka, eggNOGmapper - Annotation 

### blastn - Homology Search  

# Analysis 2 

### FastQC	

### Trimmomatic	

### BWA 
### Htseq 
### Deseq2
