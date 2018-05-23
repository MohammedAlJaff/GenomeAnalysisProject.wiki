# 4 Maj 

- Ran quast genome eval on pac_bio assembly configs w.o reference. Output files in dir quast_pacbio_assembly_eval.

- Talked with Ina, she said that it would be a good idea to run above again but with the final genome assembly from Zhang et al as a reference.

- Managed to download and concat the chromo and plasmid seqs from Zhang et al into a single fasta file. Output files placed in dir quast_eval_with_ref. 

- Stumbled on an issue with quast eval w. reference genome: I have a lot of misassembled contigs (+ translocations & transisitions). I wonder if this actually matters because we ultimately want the genome there not for itself but to maps tna and rna seq reads too. I have to ask the lab assistants. 


***

# 9 may
- Download and locally install MUMmer 3.

# 10 may 

- issues with mummer 3: can't find a way to open either .gp or .ps scripts

- BIG ISSUE: My Pacbio assembly is gone! Dont know what to do. Re-submitting the pacbio assembly
- BIG ISSUE: In addidtion, my git objects file is huge. Github does not accept it meaning i can not push from rackham. Attempting to clear this.......

# 12 may

- New genome pacbio assembly done and complete output has been rsynced to local machine. 

- Performed genome annotation with the pacbio contig assembly. 
got the following out putfiles:
[20:25:20] Output files:
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.log
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.fna
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.gff
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.ffn
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.tbl
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.faa
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.fsa
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.tsv
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.txt
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.sqn
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.gbk
[20:25:20] /home/mohamma/genome_analysis/genome_analysis_project_data/prokka_annotation_raw_output/efaecium.err

# 13 may

- Downloaded IGV
- Currently writing Prokka section in wiki....

# 14 may 

- Final(-ish) metadata file in numbers format....(convert to normal csv....maybe) 


# 16 may 

- indexed "ref genome" which is in our case is the fontig.fasta from canu.

# 22 may

- HTSEQ table looks good. 
- Imported htseq table into galaxy web suit and split columns into sperate datsets. (needed for below step). 
NOTE: unfortunatly, due to lack of time, only replicate 2 and 3 for the srum condition was used. This was so becuace the preprocessing/trimming of the raw rna reads was never done. IE: reads from bhi conditon replicatees 1 2 and 3 as well as serum condition 2 and 3 were used for the differential gene expression analysis. 

- Deqes2 analysis on htseq table. Instead of using R locally, the Deseq2 moodule in the web app Galaxy was used due to lack of time. Output was a file with 5 columns (gne_id, baseMean, log fold change, p-value, )


- Downloaded Matlab with relevant tool packages. 

- Volcanoplot with MATLAB failed. Was unable to efficiently make a volcano plot with data labels deside each data point.  

- Managed to figure out how to perform synteny comparisons using pairwise blast runs. Much easier than i thought. Basically, set genome1.fasta as the guery and genome2.fasta as the reference/target sequence. 
- Performed an initial synteny run using a with my contigs against the E. faecium reference genome found in Blast (NCBI web app version). And viewed it in ACT. (will preform)



 