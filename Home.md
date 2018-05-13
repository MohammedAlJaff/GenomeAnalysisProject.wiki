## Welcome to the GenomeAnalysisProject wiki!

**Objective:**
On this wiki you'll have the preliminary project plan for the Project part of the Course Genome Analysis.
The project involves recreating some of the results obtained by Zhang et in the articel using a subset of their sequencing data (DNA, RNA-seq, TN-seq): 


### Outline of steps:  

    Genome Assembly with PacBio reads. 

    Assembly Evaluation

    Structural and Functional annotation

    Synteny comparison with closely a related genomes

    RNA-Seq reads alignment against assembled genome

    Differential expression analysis between rich medium and heat-inactivated serum conditions. 


***


## Detailed plan: 


**Genome Assembly with PacBio reads:**. 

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
**Assembly Evaluation:**

_Software:_ 
**QUAST** - Evaluatues how good a newly generated genome assembly is. Works with and without a reference genome. In the project we use the sequenced genome of E. facieum as the reference genome to compare our assembled genome with. 

**MUMerplot** uses the output from mummer 3 core sub programs and generates an alignment dot-plot comparing two aligned assembles of the similarities between them.

_Data input:_  

_Data output:_


***

**Structural and Functional annotation:**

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
**Synteny comparison with closely a related genomes:**

_Software:_ **Satsuma(MAYBE)** - Satsuma is a whole-genome synteny alignment program. It takes two genomes, computes alignments, and then keeps only the parts that are orthologous, i.e. following the conserved order and orientation of features, such as protein coding genes, non-coding genes, or neutral sequences. Satsuma does not require any pre-processing, such as repeat masking, since it will automatically detect ambiguous mappings (from http://satsuma.sourceforge.net/)

_Data input:_ 

_Data output:_

***
**RNA-Seq reads alignment against assembled genome:**

_Software:_ **BWA(UPPMAX)**  A bioinformatics package for mapping low-divergent sequences against a reference genome (in our case the PacBio genome assembly). Requires genomes without exon-intron structures. 

_Software:_ **SAMtools(MAYBE)** -  SAMtools provides various utilities for manipulating alignments in the SAM format, including sorting, merging, indexing and generating alignments in a per-position format.

Notes:

- Alignment files in SAM format are extremely heavy, so generating BAM files is strongly recommended.
32

- In the process of obtaining a position-sorted final alignment, it is easy to generate several intermediate and dispensable files of large sizes. To avoid this, make sure that you ​pipe all your SAMtools inputs and outputs in one command to obtain directly a sorted BAM output file when you align your reads against an assembly.


_Data input:_

_Data output:_
***
**Differential expression analysis between rich medium and heat-inactivated serum conditions:** 

_Software:_ **HTSeq(UPPMAX)** - A Python package that will be used for counting reads that map on genomic features.

_Software:_ **DESeq2(UPPMAX & LOCAL)** - An R package included in Bioconductor to estimate variance-mean dependence in the counted reads against gene features under different conditions, and test for differential expression based.

Notes (HISeq):

- BAM alignment files must be previously sorted by position

- The features file (.gff) must not contain nucleotide sequences. You might need to manually remove them to use this tool.

_Data input:_

_Data output:_
***

**Visualization Tools**

_Software:_ **IGV** -  is a visualization tool for interactive exploration of large, integrated genomic datasets useful to analyse different data types (short and long reads and genomic annotation).

_Software:_ **Artemis_Comparison_Tool(ACT)** ​is another visualization tool especially designed for displaying pairwise comparisons between two or more DNA sequences (obtained with BLAST)
_Data input:_

_Data output:_









