## Welcome to the GenomeAnalysisProject wiki!

**Objective:**
On this wiki you'll have the preliminary project plan for the Project part of the Course Genome Analysis.
The project involves recreating some of the results obtained by Zhang et in the articel using a subset of their sequencing data (DNA, RNA-seq, TN-seq). Below, I present an outline of the project. Each step in the outline has a corresponding page which can be accessed in the side bar. 



[Zhang et al.: _RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum_](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9)


**Long story short** 

_Our aim is to find genes in the organism _E.faecium_ that are significantly over and under expressed in human serum conditions._ 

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
