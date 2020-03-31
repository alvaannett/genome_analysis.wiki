This page briefly describes the software that will be used during the project and why it has been chosen. Links to software manuals and other resources are included below each section. 

# Analysis 1 

### Genome Assembly - Canu  
Canu is an assembler specifically developed for long reads from PacBio or Oxford Nanopore. It accepts compressed FASTQ and FASTA files which suits our purposes and outputs FASTA files. Canu performs correction, trimming and assembly in one pipeline to produce high quality contings. In the correction phase the accuracy of bases are improved, in the trimming phase reads are trimmed by removing low quality sequences and in the assembly phase reads will be organized into consensus contings. In this project we want to assemble a prokaryotic genome from PacBio data and Canu is thus a good choice. 

* https://canu.readthedocs.io/en/latest/

### Assembly Quality Assessment - QUAST, MUMmerplot

It is important to assess the quality of the produced *de novo* assembly since assembler software will always produce an output if the input data is in the right format. To assess the quality of an *de novo* assemblies there are different options. 

QUAST is a software which computes a number of metrics (N50, largest contig, number of contigs etc.) and creates plots based on the assembly and the raw reads. This will aid in assessing if the assembled genome looks reasonable compared to the raw reads. QUAST does not require a reference genome which did not exist for *L. ferriphilum* before the article was published. We have access to the assembled genome from the article which means that we can get more information form QUAST. QUAST accepts the assembled genome as compressed FASTA files and a reference genome as a FASTA file. 

* http://quast.sourceforge.net/docs/manual.html
* https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3624806/

Another way to evaluate the quality of an assembly is to compare it to a genome of a closely related species. MUMmer is a software which can be used to align large sequences such as genomes. The alignment can then be visualized to inspect if the assembly seems reasonable. We have access to the reference genome assembled in the article which means that we can use MUMmer and MUMmerplot. In this anlysis we will use nucmer to align the draft sequence to our reference genome. 

* http://mummer.sourceforge.net/manual/#1vs1nucmer 
* http://mummer.sourceforge.net/manual/AlignmentTypes.pdf

###  Annotation - Prokka, eggNOGmapper 

When a genome has been assembled in a satisfactory way the next step is usually to annotation. In our case we have a prokaryotic genome. Annotation of protein coding sequences traditionally work by identifying gene candidates and then querying a database for matches (usually amino acid sequence level). 

Prokka is a desktop software which annotates prokaryotic genomes. Prokka can predict protein, rRNA and tRNA coding sequneces, signal leader peptides and non coding sequences. It does this by using a number of external prediction tools. Protein coding sequences are searched for first in a optional user provided set of proteins then in a hierarchy of databases. If no mach is found the gene is marked as "hypothetical protein"  Prokka accepts FASTA files from *de novo* assembly software as input and will return a gff file with the annotated genome. 

* https://academic-oup-com.ezproxy.its.uu.se/bioinformatics/article/30/14/2068/2390517

EggNOGGmapper is another tool for genome annotation found online. It searches the eggNOGG data base using orthologous groups and phlogenies to annotate novel genomes. Orthologous genes are more likley to retain similar function than paralogous genes. It can thus be misguiding to only perform homology searches with out considering if a gene is a paralog or an ortholog to the refrence. EggNOGGmapper accepts FASTA files as input. 

* https://github.com/eggnogdb/eggnog-mapper/wiki/eggNOG-mapper-v2
* https://academic-oup-com.ezproxy.its.uu.se/mbe/article/34/8/2115/3782716

# Analysis 2 

### Quality Controll - FastQC	
FastQC can be used to check the quality of both raw reads and trimmed reads. 

### Reads Preprocessing - Trimmomatic	
Trimmomatic is a software used to trim and crop raw reads from Illumina. Trimmomatic will amongst other things remove illumina adapters, preform trimming based on quality and crop the reads at a specified length. Trimmomatic accepts raw reads as compressed FASTQ files and will return compressed FASTQ files with the clean reads. 

* http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf

### Mapping - BWA 
BWA is used to map RNA seq data to a reference genome. In our case we will use the assembled genome from analysis 1 as the reference. BWA uses FM-index/suffix tree structure for fast querying of the reference genome. BWA is one of the most used RNA seq mappers. It accepts FASTQ files as input and will output a SAM (sequence alignment map) file. To minimize memory use the SAM file will be converted to BAM using SAMtools. 

* http://bio-bwa.sourceforge.net/bwa.shtml
* https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2705234/

### Counting Reads - Htseq 
Htseq is a pythoon framwork which can be used to produce count data. Htseq accepts a BAM file with aligned reads and a gene model (.gff) and counts how many reads overlap each protein coding sequence. It's specifically designed for downstream differential expression analysis by only counting reads that unambiguously map to one gene. This prevents genes with high sequence similarity getting dragged along when another gene is differential expressed. It also has options to count fragments instead of reads to avoid paired end reads being counted twice (we have paired end data). The Htseq-counts script outputs a table with counts for each genomic feature specified in the GFF file. 

* https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4287950/
* https://htseq.readthedocs.io/en/release_0.11.1/count.html

### Differential Gene Expression - Deseq2
Deseq2 is a R package for differential gene expression analysis. 

* https://bioconductor.org/packages/release/bioc/manuals/DESeq2/man/DESeq2.pdf
* https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf

