## Welcome to the GenomeAnalysisProject wiki!

**Objective:**
On this wiki you'll have the preliminary project plan for the Project part of the Course Genome Analysis.
The project involves recreating some of the results obtained by Zhang et in the articel using a subset of their sequencing data (DNA, RNA-seq, TN-seq). Below, I present an outline of the project. Each step in the outline has a corresponding page which can be accessed in the side bar. 


**Long story short** 

_Our aim is to find gens in the organism _E.faecium_ that are significantly over and under expressed in human serum conditions._ 

***

### Outline of steps:  

**A1. Genome Assembly with PacBio reads**
_Assemble a working bunch of contigs that will work as our genome from Illumina reads._

**A2. Assembly Evaluation** _Evaluate the quality of the assembled genome to see if things have gone horribly wrong_

**A3. Structural and Functional annotation**
_Predict structural and functional regions in the genome assembly and label these regions, as interesting features, with relevant info if possible._  

**A4. RNA-Seq reads alignment against assembled genome**
_Map RNA-Seq reads to genome assembly and count number of reads that map to each predicted feature._

**A5. Differential expression analysis between rich medium and heat-inactivated serum conditions**
_Use fancy statistics, filtering and sorting to determine features that are over- and under expressed in a differnet environmental condition.   
    
**A6. Synteny comparison with closely a related genomes**
_Compare genome content, structure and content, of our genome assembly with other similar organisms._ 

***

For a brief description of all the software and data(-types) used in this project, please see section A0.


## Software and Data in the project

_Below, I have listed the software that is used in this project, description of the software from the student manual and, the required input data as well as the output for the software where it is proper to state._
*** 

**A1. Genome Assembly with PacBio reads:**. 

_Software:_ **Canu** - A de novo whole-genome shotgun assembler espessially designed for long read sequencing technologies. 

_Data input:_ PacBio reads

_Data output:_

    Sequences saved:
    Contigs       -> 'efaecium.contigs.fasta'
    Unassembled   -> 'efaecium.unassembled.fasta'
    Unitigs       -> 'efaecium.unitigs.fasta'

    Read layouts saved:
    Contigs       -> 'efaecium.contigs.layout'.
    Unitigs       -> 'efaecium.unitigs.layout'.

    Graphs saved:
    Contigs       -> 'efaecium.contigs.gfa'.
    Unitigs       -> 'efaecium.unitigs.gfa'.
***
**A2. Assembly Evaluation:**

_Software:_ 
**QUAST** - Evaluatues how good a newly generated genome assembly is. Works with and without a reference genome. In the project we use the sequenced genome of E. facieum as the reference genome to compare our assembled genome with. 

**MUMerplot** uses the output from mummer 3 core sub programs and generates an alignment dot-plot comparing two aligned assembles of the similarities between them.

_Data input:_  

_Data output:_


***

**Structural and Functional annotation:**

Once we have assembled our genome/metagenome, the next step is to predict what genetic elements it encodes. ​A good complement to our annotation is attaching biological information to our predicted genetic elements, such as the biochemical function they perform, or the biological process they are involved in. ​The best strategy is to use software pipelines that combine several programs in an automated way. Although they are a great starting point, these automatic approaches usually make mistakes and might require of extensive manual curation. (from the student manual)

_Software:_ 
**Prokka** - A software pipeline (ie many programs linked in a ssequences) thats tools to perform structural and functional annoations of prokaryottic genomes. Prokka, both predicts as well as identifies predicted sequences. 

_Data input:_ contig.fasta from the CANU out (pacbio reads assembly)

_Data output:_

    Output files:
    efaecium.log - Contains all the output that Prokka produced during its run. This is a record of what settings you used, even if the --quiet option was enabled.

    efaecium.fna - Nucleotide FASTA file of the input contig sequences.

    efaecium.gff - This is the master annotation in GFF3 format, containing both sequences and annotations. It can be viewed directly in Artemis or IGV.

    efaecium.ffn - Nucleotide FASTA file of all the prediction transcripts (CDS, rRNA, tRNA, tmRNA, misc_RNA)

    
    efaecium.tbl - Feature Table file, used by "tbl2asn" to create the .sqn file.
    
    efaecium.faa - Protein FASTA file of the translated CDS sequences.
    
    efaecium.fsa - Nucleotide FASTA file of the input contig sequences, used by "tbl2asn" to create the .sqn file. It is mostly the same as the .fna file, but with extra Sequin tags in the sequence description lines.
    
    efaecium.tsv - Tab-separated file of all features: locus_tag,ftype,len_bp,gene,EC_number,COG,product

    efaecium.txt - Statistics relating to the annotated features found.

    efaecium.sqn - An ASN1 format "Sequin" file for submission to Genbank. It needs to be edited to set the correct taxonomy, authors, related publication etc.

    efaecium.gbk - This is a standard Genbank file derived from the master .gff. If the input to prokka was a multi-FASTA, then this will be a multi-Genbank, with one record for each sequence.

    efaecium.err - Unacceptable annotations - the NCBI discrepancy report.

***

**A4. RNA-Seq reads alignment against assembled genome:**

Aligning reads against a reference can be something you want to do either to determine the reads coverage, to improve or correct an assembly, or to account for differential expression of certain genes, among others. (from the student manual)

_Software:_ **BWA(UPPMAX)**  A bioinformatics package for mapping low-divergent sequences against a reference genome (in our case the PacBio genome assembly). Requires genomes without exon-intron structures. 

_Software:_ **SAMtools(MAYBE)** -  SAMtools provides various utilities for manipulating alignments in the SAM format, including sorting, merging, indexing and generating alignments in a per-position format.

Notes:

- Alignment files in SAM format are extremely heavy, so generating BAM files is strongly recommended.
32

- In the process of obtaining a position-sorted final alignment, it is easy to generate several intermediate and dispensable files of large sizes. To avoid this, make sure that you ​pipe all your SAMtools inputs and outputs in one command to obtain directly a sorted BAM output file when you align your reads against an assembly.


_Data input:_ Illumina RNA-Seq pair-end reads reads 
   
    trim_paired_ERRXXXXX_pass_1.fastq.gz	
    trim_paired_ERRXXXXX_pass_2.fastq.gz

_Data output:_ BAM files
 
    bwa_rna_CONDITION_X_repY_.bam

***
**A5. Differential expression analysis between rich medium and heat-inactivated serum conditions:** 

After mapping RNA reads to a reference, we want to know how many reads map to different genomic features (i. e. genes) or to a specific contigs which is important because we are looking at the expression of particular genes and doing a differential expression analysis. (from the student manual)

To compare gene expression between samples, first, we need to count the amount of reads that maps against each gene, and then we determine the differences between them. Once you have the count table with the number of reads mapped to each gene we can run the differential expression analysis on it: 


_Software:_ **HTSeq(UPPMAX)** - A Python package that will be used for counting reads that map on genomic features.

_Software:_ **DESeq2(UPPMAX & LOCAL & GALAXY)** - An R package included in Bioconductor to estimate variance-mean dependence in the counted reads against gene features under different conditions, and test for differential expression based.

Notes (HISeq):

- BAM alignment files must be previously sorted by position

- The features file (.gff) must not contain nucleotide sequences. You might need to manually remove them to use this tool.

_Data input:_ BAM-files for a given replicate + .gff file 

    bwa_rna_CONDITION_X_repY_.bam
    efaecium.gff 
   

_Data output:_ tab delimited file

    htseq_bhi123_serum23.txt

***

**A6. Synteny comparison with closely a related genomes:**

_Software:_ **Satsuma(MAYBE)** - Satsuma is a whole-genome synteny alignment program. It takes two genomes, computes alignments, and then keeps only the parts that are orthologous, i.e. following the conserved order and orientation of features, such as protein coding genes, non-coding genes, or neutral sequences. Satsuma does not require any pre-processing, such as repeat masking, since it will automatically detect ambiguous mappings (from http://satsuma.sourceforge.net/)

***

**Visualization Tools**

Sometimes we will need to visually analyse and inspect genome features (annotation, genome comparisons, mapping reads, etc). Here are a couple of tools that will be useful for that purpose.(from the student manual)

_Software:_ **IGV** -  is a visualization tool for interactive exploration of large, integrated genomic datasets useful to analyse different data types (short and long reads and genomic annotation).

_Software:_ **Artemis_Comparison_Tool(ACT)** ​is another visualization tool especially designed for displaying pairwise comparisons between two or more DNA sequences (obtained with BLAST)









