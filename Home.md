Welcome to the GenomeAnalysisProject wiki!

On this wiki you'll have the preliminary project plan for the Project part of the Course Genome Analysis.
The project involves recreating some of the results obtained by Zhang et in the articel: 


Objectives:
: 



Data used: 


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

_Software:_ Canu - A de novo whole-genome shotgun assembler espessially designed for long read sequencing technologies. 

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
** **

_Data input:_

_Data output:_
***
**Synteny comparison with closely a related genomes:**

_Software:_

_Data input:_

_Data output:_
***
**RNA-Seq reads alignment against assembled genome:**

_Software:_

_Data input:_

_Data output:_
***
**Differential expression analysis between rich medium and heat-inactivated serum conditions:** 

_Software:_

_Data input:_

_Data output:_
***











