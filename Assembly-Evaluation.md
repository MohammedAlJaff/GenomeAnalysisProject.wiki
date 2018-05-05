# Assembly Evaluation

## Assembly evaluation w.r.t reference

### Intro & Building ref_genome from Zhang et al
After evaluating the Canu Pacbio assembly, I evaluated the quality of the assembly using QUAST and comparing the assembly with the final complete genome from Zhang et al. All fasta files from Zhang et al (see figure below) were concatonated into a single fasta file labeled ref_genome. 

![](https://github.com/MohammedAlJaff/GenomeAnalysisProject/blob/develop/images/quast/ref_seqs_from_zhang.png)


### Quast Evaluation - Basic stats. 

Most of the stats looked fairly good.

Issue: Im slightly worried about the misassembeled contigts. First, 
Second, I cant seem to clear information about what misassembly actually means which leads to alot of uncertainty weather or not quality of the assembly is passable. 

ASK!

ANS/UPDATE: 


![](https://github.com/MohammedAlJaff/GenomeAnalysisProject/blob/develop/images/quast/stats_quast.png)


![](https://github.com/MohammedAlJaff/GenomeAnalysisProject/blob/develop/images/quast/unaligned_stats.png)

![](https://github.com/MohammedAlJaff/GenomeAnalysisProject/blob/develop/images/quast/missassemblies_stats.png)



 








## Q's To think about:

-What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)


-How does your assembly compare with the reference assembly? What can have caused the differences?


-Why do you think your assembly is better/worse than the public one?


-When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.


-Is this expected?


-Does that mean your assembly is bad? Why?