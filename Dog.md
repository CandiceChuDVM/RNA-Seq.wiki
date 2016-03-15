#TopHat  
-r/--mate-inner-dist: the length of insert  
--mate-std-dev: deviation of inserted  
-G/--GTF: annotation file (GTF/GFF3)  
--library-type: illumina is unstranded 

##First
Download fastq files
Cat R1_001.fa.gz R1_002.fa.gz> R1_combined.fa.gz  
Obtain a genome fasta file and gff file
Gunzip 
Build Bowtie2 index of the genome   
    $ bowtie2-build .fa bowtie2genome    
(The bowtie2 index files are in .bt2 format)