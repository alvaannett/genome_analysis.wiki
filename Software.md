This page briefly describes the software that will be used during the project and why it has been chosen. 

# Analysis 1 

### Canu - Genome Assembly 
Canu is an assembler specifically developed for long reads from PacBio or Oxford Nanopore. It accepts compressed FASTQ and FASTA files which suits our purposes and outputs FASTA files. Canu performs correction, trimming and assembly in one pipeline to produce high quality contings. In the correction phase the accuracy of bases are improved, in the trimming phase reads are trimmed by removing low quality sequences and in the assembly phase reads will be organized into consensus contings. In this project we want to assemble a prokaryotic genome from PacBio data and Canu is thus a good choice. 

* https://canu.readthedocs.io/en/latest/

### QUAST, MUMmerplot - Assembly Quality Assessment

It is important to assess the quality of the produced *de novo* assembly since assembler software will always produce an output if the input data is in the right format. To assess the quality of an *de novo* assemblies there are different options. 

QUAST is a software which computes a number of metrics (N50, largest contig, number of contigs etc.) and creates plots based on the assembly and the raw reads. This will aid in assessing if the assembled genome looks reasonable compared to the raw reads. QUAST does not require a reference genome which does not exist for *L. ferriphilum* (before the article). QUAST accepts the assembled genome as compressed FASTA files and PacBio raw reads as compressed FASTQ files. 

* http://quast.sourceforge.net/docs/manual.html

Another way to evaluate the quality of an assembly is to compare it to a genome of a closely related species. MUMmer is a software which can be used to align large sequences such as genomes. The alignment can then be visualized to inspect if the assembly seems reasonable. For *L. ferriphilum* there are reference genomes of closely related species which means that this method can be used.

* http://mummer.sourceforge.net/manual/#1vs1nucmer 
* http://mummer.sourceforge.net/manual/AlignmentTypes.pdf

### Prokka, eggNOGmapper - Annotation 

When a genome has been assembled in a satisfactory way the next step is usually to annotation. In our case we have a prokaryotic genome. Annotation of protein coding sequences traditionally work by identifying gene candidates and then querying a database for matches (usually amino acid sequence level). 

Prokka is a desktop software which annotates prokaryotic genomes. Prokka can predict protein, rRNA and tRNA coding sequneces, signal leader peptides and non coding sequences. It does this by using a number of external prediction tools. Protein coding sequences are searched for first in a optional user provided set of proteins then in a hierarchy of databases. If no mach is found the gene is marked as "hypothetical protein"  Prokka accepts FASTA files from *de novo* assembly software as input and will return a gff file with the annotated genome. 

* https://academic-oup-com.ezproxy.its.uu.se/bioinformatics/article/30/14/2068/2390517

EggNOGGmapper is another tool for genome annotation found online. It searches the eggNOGG data base using orthologous groups and phlogenies to annotate novel genomes. Orthologous genes are more likley to retain similar function than paralogous genes. It can thus be misguiding to only perform homology searches with out considering if a gene is a paralog or an ortholog to the refrence. EggNOGGmapper accepts FASTA files as input. 

* https://github.com/eggnogdb/eggnog-mapper/wiki/eggNOG-mapper-v2
* https://academic-oup-com.ezproxy.its.uu.se/mbe/article/34/8/2115/3782716

# Analysis 2 

### FastQC	

### Trimmomatic	

### BWA 
### Htseq 
### Deseq2
