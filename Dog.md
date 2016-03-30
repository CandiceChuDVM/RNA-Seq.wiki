Put into background: nohup `your commands` &   
#Download .tar files   
#Unzip all .tar files `tar -xvf .tar`   
List of filenames:   
bigsby1_I23_GAGTGG_R1.fastq.gz   
bigsby1_I23_GAGTGG_R2.fastq.gz   
bigsby2_I25_ACTGAT_R1.fastq.gz   
bigsby2_I25_ACTGAT_R2.fastq.gz   
bigsby3_I27_ATTCCT_R1.fastq.gz   
bigsby3_I27_ATTCCT_R2.fastq.gz   
brach1_I13_AGTCAA_R1.fastq.gz   
brach1_I13_AGTCAA_R2.fastq.gz    
brach2_I14_AGTTCC_R1.fastq.gz   
brach2_I14_AGTTCC_R2.fastq.gz   
brach3_I15_ATGTCA_R1.fastq.gz   
brach3_I15_ATGTCA_R2.fastq.gz   
czar1_I4_TGACCA_R1.fastq.gz   
czar1_I4_TGACCA_R2.fastq.gz   
czar2_I5_ACAGTG_R1.fastq.gz   
czar2_I5_ACAGTG_R2.fastq.gz   
czar3_I6_GCCAAT_R1.fastq.gz   
czar3_I6_GCCAAT_R2.fastq.gz   
santana1_I7_CAGATC_R1.fastq.gz   
santana1_I7_CAGATC_R2.fastq.gz   
santana2_I8_ACTTGA_R1.fastq.gz   
santana2_I8_ACTTGA_R2.fastq.gz   
santana3_I9_GATCAG_R1.fastq.gz   
santana3_I9_GATCAG_R2.fastq.gz   
xadius1_I20_GTGGCC_R1.fastq.gz   
xadius1_I20_GTGGCC_R2.fastq.gz   
xadius2_I21_GTTTCG_R1.fastq.gz   
xadius2_I21_GTTTCG_R2.fastq.gz   
xadius3_I22_CGTACG_R1.fastq.gz   
xadius3_I22_CGTACG_R2.fastq.gz   
xellus1_I10_TAGCTT_R1.fastq.gz   
xellus1_I10_TAGCTT_R2.fastq.gz   
xellus2_I11_GGCTAC_R1.fastq.gz   
xellus2_I11_GGCTAC_R2.fastq.gz   
xellus3_I12_CTTGTA_R1.fastq.gz   
xellus3_I12_CTTGTA_R2.fastq.gz   
xerdo1_I1_ATCACG_R1.fastq.gz   
xerdo1_I1_ATCACG_R2.fastq.gz   
xerdo2_I2_CGATGT_R1.fastq.gz   
xerdo2_I2_CGATGT_R2.fastq.gz   
xerdo3_I3_TTAGGC_R1.fastq.gz   
xerdo3_I3_TTAGGC_R2.fastq.gz   
zeus1_I16_CCGTCC_R1.fastq.gz   
zeus1_I16_CCGTCC_R2.fastq.gz   
zeus2_I18_GTCCGC_R1.fastq.gz   
zeus2_I18_GTCCGC_R2.fastq.gz   
zeus3_I19_GTGAAA_R1.fastq.gz   
zeus3_I19_GTGAAA_R2.fastq.gz   
#To concatenate fastq files   
1. Run cat one by one:  
    $ cat ./DLVR215123Nab-2/bigsby1_I23_GAGTGG_R1.fastq.gz ./DLVR215123Nab-3/bigsby1_I23_GAGTGG_R1.fastq.gz ./DLVR215123Nab-4/bigsby1_I23_GAGTGG_R1.fastq.gz > ./bigsby2_I25_ACTGAT_R2_combined.fastq.gz      
Or  
2. Use python script   
    $ python concat.py   
#Build the index   
##Obtain a genome fasta file and gff file    
fasta: `wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF_000002285.3_CanFam3.1/GCF_000002285.3_CanFam3.1_genomic.fna.gz`
gtt: `wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF_000002285.3_CanFam3.1/GCF_000002285.3_CanFam3.1_genomic.gff.gz`
Gunzip  
##Build HISAT2 index of the genome    
hisat2­build [options]* <reference_in> CanFam3.1   
##Build Bowtie2 index of the genome   
    $ bowtie2-build    
mkdir CanFam3.1   
bowtie2-build CanFam3.1/CanFam3.1.fna CanFam3.1/CanFam3.1   
(The bowtie2 index files are in .bt2 format)   
##TopHat   
TopHat  
-r/--mate-inner-dist: the length of insert  
--mate-std-dev: deviation of inserted  
-G/--GTF: annotation file (GTF/GFF3)  
--library-type: illumina is unstranded 
    $ tophat -p 32 -G GCF_000002285.3_CanFam3.1_genomic.gff -o ../thout bowtie2index \ bigsby1_I23_GAGTGG_R1_combined.fastq.gz,\
bigsby2_I25_ACTGAT_R1_combined.fastq.gz,\
bigsby3_I27_ATTCCT_R1_combined.fastq.gz,\
brach1_I13_AGTCAA_R1_combined.fastq.gz,\
brach2_I14_AGTTCC_R1_combined.fastq.gz,\
brach3_I15_ATGTCA_R1_combined.fastq.gz,\
czar1_I4_TGACCA_R1_combined.fastq.gz,\
czar2_I5_ACAGTG_R1_combined.fastq.gz,\
czar3_I6_GCCAAT_R1_combined.fastq.gz,\
santana1_I7_CAGATC_R1_combined.fastq.gz,\
santana2_I8_ACTTGA_R1_combined.fastq.gz,\
santana3_I9_GATCAG_R1_combined.fastq.gz,\
xadius1_I20_GTGGCC_R1_combined.fastq.gz,\
xadius2_I21_GTTTCG_R1_combined.fastq.gz,\
xadius3_I22_CGTACG_R1_combined.fastq.gz,\
xellus1_I10_TAGCTT_R1_combined.fastq.gz,\
xellus2_I11_GGCTAC_R1_combined.fastq.gz,\
xellus3_I12_CTTGTA_R1_combined.fastq.gz,\
xerdo1_I1_ATCACG_R1_combined.fastq.gz,\
xerdo2_I2_CGATGT_R1_combined.fastq.gz,\
xerdo3_I3_TTAGGC_R1_combined.fastq.gz,\
zeus1_I16_CCGTCC_R1_combined.fastq.gz,\
zeus2_I18_GTCCGC_R1_combined.fastq.gz,\
zeus3_I19_GTGAAA_R1_combined.fastq.gz,\
 bigsby1_I23_GAGTGG_R2_combined.fastq.gz,\
bigsby2_I25_ACTGAT_R2_combined.fastq.gz,\
bigsby3_I27_ATTCCT_R2_combined.fastq.gz,\
brach1_I13_AGTCAA_R2_combined.fastq.gz,\
brach2_I14_AGTTCC_R2_combined.fastq.gz,\
brach3_I15_ATGTCA_R2_combined.fastq.gz,\
czar1_I4_TGACCA_R2_combined.fastq.gz,\
czar2_I5_ACAGTG_R2_combined.fastq.gz,\
czar3_I6_GCCAAT_R2_combined.fastq.gz,\
santana1_I7_CAGATC_R2_combined.fastq.gz,\
santana2_I8_ACTTGA_R2_combined.fastq.gz,\
santana3_I9_GATCAG_R2_combined.fastq.gz,\
xadius1_I20_GTGGCC_R2_combined.fastq.gz,\
xadius2_I21_GTTTCG_R2_combined.fastq.gz,\
xadius3_I22_CGTACG_R2_combined.fastq.gz,\
xellus1_I10_TAGCTT_R2_combined.fastq.gz,\
xellus2_I11_GGCTAC_R2_combined.fastq.gz,\
xellus3_I12_CTTGTA_R2_combined.fastq.gz,\
xerdo1_I1_ATCACG_R2_combined.fastq.gz,\
xerdo2_I2_CGATGT_R2_combined.fastq.gz,\
xerdo3_I3_TTAGGC_R2_combined.fastq.gz,\
zeus1_I16_CCGTCC_R2_combined.fastq.gz,\
zeus2_I18_GTCCGC_R2_combined.fastq.gz,\
zeus3_I19_GTGAAA_R2_combined.fastq.gz,\  
&> log &