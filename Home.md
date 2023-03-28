# Tutorial 

STEMSIM (short-term evolutionary mutations simulator) can generate mutations with various frequency distributions within strains in raw metagenomic sequencing data under a specified nucleotide substitution model. Thus, it provides command-line software to generate simulated datasets to assess methods for detecting short-term evolutionary mutations in metagenomic data.

# 1. Workflow of STEMSIM
![image](https://user-images.githubusercontent.com/24690858/213354789-514b184a-2281-4ce1-a810-22a7188db902.png)

Step1: Simulate longitudinal samples (fastq) of microbial communities by CAMISIM (recommended) according to the given reference genomes (fasta).  
Step2: Align the raw sequencing reads to the genomes where they were simulated from by Bowtie2 to obtain the alignment files (sam/bam).  
Step3: Generate and record the locations of the mutations on reads according to the parameter setting.  
Step4: Modify the original simulated reads according to the read IDs and mutation positions recorded in Step3. The final output are the simulated reads (fastq) with mutations and the information of mutations (e.g. position in the genome and base type).  

## 1.1 Quick start
Example files of the pipeline can be found under the "example_files" folder  
### 1.1.1 Simulate raw reads by CAMISIM (Step1a) or by ART (Step1b)
Step1a: if you want to simulate metagenomic data of complex microbial community by CAMISIM  
Detailed instructions of CAMISIM can be found: https://github.com/CAMI-challenge/CAMISIM/wiki/User-manual#metagenome-simulation  
```
python metagenomesimulation.py {PATH}/CAMISIM_example_config.ini
```

Step1b: if you want to simulate longitudinal raw sequencing reads by ART  
Detailed instructions can be found: https://github.com/CAMI-challenge/CAMISIM/wiki/User-manual#metagenome-simulation  
Below is the example of simulating three longitudinal samples (t0, t1, t2) using the reference {genome1.0_fas}
```
art_illumina -ss HS20 -i {genome1.0_fas} -p -l 100 -f 20 -m 200 -s 10 -o genome1.0_ART_t0
art_illumina -ss HS20 -i {genome1.0_fas} -p -l 100 -f 20 -m 200 -s 10 -o genome1.0_ART_t1
art_illumina -ss HS20 -i {genome1.0_fas} -p -l 100 -f 20 -m 200 -s 10 -o genome1.0_ART_t2
```
### 1.1.2 Generate short-term evolutionary mutations
Step2a (follow Step1a): Under this mode, STEMSIM takes the output directory of CAMISIM as the input directory and generates longitudinal mutations on the simulated raw sequencing data.   
The genome_to_id.tsv file here should be the same as that used by CAMISIM: each line contains a genome_id and an absolute path of fasta separated by Tab (see example genome_to_id.tsv under the example_files folder)
```
python {PATH_stemsim}/stemsim.py -m camisim -f {PATH_to}/config.txt -s test_rep0 --input_from_camisim {OUTPUT_directory_of_CAMISIM} --genome_to_id {PATH_to}/genome_to_id.tsv -o {OUTPUT_directory_stemsim} -l stemsim_test1.log
```
Step2a optional parameters
the absolute path of nonmutated_region_file_list.txt, in which each line stores the genome ID and its corresponding genomic-region file (the genome ID and genomic-region file are separated by Tab). Three formats (.gtf, .gff, and .bed) of genomic-region file are acceptable. For each genome listed, no mutation will be generated in the genomic regions listed in the genomic-region file;
--nonmutated_list {PATH_to}/example_nonmutated_region_file_list.txt 

Step2b: follow Step1b
```
python {PATH_stemsim}/stemsim.py -m reads -f STEMSIM_example_config.txt -s test_rep0 --input_reads genome1.0_ART_t0.fq:genome1.0_ART_t1.fq:genome1.0_ART_t2.fq -o {OUTPUT_directory_stemsim} --reference_genome {genome1.0_fas} --genome_id Genome.1.0 -l stemsim_test1.log
```

Step2b optional parameters
the absolute of genomic-region file (.gtf or .gff or .bed), in which no mutation will be generated for this genome
```
--nonmutated_file example_nonmutated_region_in_Bifidobacterium_breve_12L.gtf 	
```
the absolute path of the directory of SnpEff, where SnpEff.jar is stored
```
-p {SnpEff_diretory}
```
absolute path of ID-matching table, in which each line contains a genome ID and its matching ID in snpEff database.
```
-a {PATH_matching_table}/genomeID_match_snpEff_ID.txt
```

# 2. Parameters in configure file
## 2.1 path to Samtools and Bowtie2  
Samtools and Bowtie2 are two required tools of STEMSIM. You need to add them to the environment or provide the absolute path to them.   
If they have been added to the environment, you do not need to change these two parameters.  
Otherwise, you need to replace "samtools"/"bowtie2" with the absolute path to it.  

```
Samtools_path=samtools  
Bowtie2_path=bowtie2
```

## 2.2 number of longitudinal samples
This parameter is the number of longitudinal samples for each subject in your data.   
Change the default value (4) to the number of longitudinal samples for each subject in your data.  
```
N_longitudinal_samples=4
```  

## 2.3 maximum number of threads for bowtie2  
This parameter is the number of threads for alignment by bowtie2.   
You can change the default value (4) to the number you want.  
```
threads=4
```  

## 2.4 random seed
```
Random_seed=123456
```  

## 2.5 Total number of short-term mutations
You can change the default value (100) to the number of mutations that you want to generate for each genome.  
But this parameter is conflict with the parameter6 (generate mutations proportional to the length of the genome).  
```
Total_mutations=100
```  

## 2.6 Whether using mutation rate instead of a fixed total number of mutations (Must be False or True)
If you want to generate a fixed number of mutations, set it to False;  
If you want to generate mutations according to the length of the genome and mutation rate, set it to True.  
```
Use_mutation_rate=False
```  

## 2.7 Mutation rate across the genome
The parameter will generate mutations proportional to the length of the genome.  
Only works when use_mutation_rate=True; this parameter is disabled by default.  
```
Mutation_rate=5e-5
```  

## 2.8 Substitution model
Reference Website: http://www.bioinf.man.ac.uk/resources/phase/manual/node65.html  
### Substitution model: must choose from JC69, K80, HKY85, TN93, REV  
**JC69**: The Jukes-Cantor model assumes equal base frequencies and equal mutation rates, therefore it does not have any free parameter.  
**K80**: The Kimura model assumes equal base frequencies and accounts for the difference between transitions and transversions with one parameter (alpha_transition is set to 1, only modify alpha_transversion).  
**HKY85**: The HKY85 model does not assume equal base frequencies and accounts for the difference between transitions and transversions with one parameter.  
**TN93**: The TN93 model has four frequency parameters. It accounts for the difference between transitions and transversions and differentiates the two kinds of transitions (purine-purine & pyrimidine-pyrimidine).  
**REV**: The REV model is the most general model for nucleotide substitution subject to the time-reversibility constraint. It has four frequencies and five rate parameters.  
You can change the default model (HKY85) to the model you want to apply.  
```
Substitution_model=HKY85
```  

## 2.9 Model parameters 
### modify the parameters below enclosed in quotation mark ""
```
K80:alpha_transition=alpha4=1.0,alpha_transversion=alpha1=alpha2=alpha3="0.5"  
HKY85:alpha_transition=alpha4=1.0,alpha_transversion=alpha1=alpha2=alpha3=alpha5="0.5"  
TN93:alpha_A-G=alpha_G-A=1.0,alpha_transversion=alpha1=alpha2=alpha3=alpha5="0.5",alpha4="0.5"  
REV:alpha1="0.5",alpha2="0.5",alpha3="0.5",alpha4="0.5",alpha5="0.5"
```  

### Substitution_matrix_Q (for reference only, don't need to modify it)  
Rate of change from allele **_i_** (columns) to allele **_j_** (rows)  

  &emsp;&emsp;&emsp; A &emsp;&emsp;&emsp;&emsp; C &emsp;&emsp;&emsp;&emsp; G &emsp;&emsp;&emsp;&emsp; T  
A &emsp;&emsp; - &emsp;&emsp;&emsp;&emsp; &alpha;1\*pC &emsp;&emsp; pG &emsp;&emsp;&emsp;&ensp; &alpha;2\*pT  
C &emsp;&emsp; &alpha;1\*pA &emsp;&emsp; - &emsp;&emsp;&emsp;&emsp; &alpha;3\*pG &emsp;&emsp; &alpha;4\*pT  
G &emsp;&emsp; pA &emsp;&emsp;&emsp;&nbsp; &alpha;3\*pC &emsp;&emsp; - &emsp;&emsp;&emsp;&emsp;&nbsp; &alpha;5\*pT  
T &emsp;&emsp; &alpha;2\*pA &emsp;&emsp; &alpha;4\*pC &emsp;&emsp; &alpha;5\*pG &emsp;&emsp; -  

## 2.10 Whether using manually fixed longitudinal patterns of mutations, the default is False
If set to True, will use the manually fixed longitudinal patterns of mutations (parameter11).  
By default, it uses the parameter12.  
```
Use_manually_fixed_trajectory=False
```

## 2.11 Manually fixed longitudinal patterns of mutations
The 1st column is the name of the mutation trajectory.  
The 2nd column is the proportion of that trajectory in all generated mutations.  
The 3rd column is the longitudinal proportions of mutations(separated by ",").  
For example (trajectory1), **0.1** means 10% of the total mutations are generated following trajectory1.  
**0,0.2,0.7,1** means that the allele frequencies of the mutated base in four longitudinal samples are 0%, 20%, 70%, and 100% respectively.    
 
### Manually_fixed_trajectory
```
trajectory1	0.1	0,0.2,0.7,1  
trajectory2	0.2	1,0.5,0.2,0  
trajectory3	0.3	0.2,0.3,0.2,0.3  
trajectory4	0.4	0.7,0.6,0.7,0.8  
```
## 2.12 Generate longitudinal trajectory of mutations from the beta distribution
![Beta_distribution_plot](https://user-images.githubusercontent.com/24690858/213282987-b8831682-08b2-4dc7-b71f-ee0b51786d71.png)
The 1st column is the name of the mutation trajectory.  
The 2nd column is the proportion of that trajectory in all generated mutations.  
The 3rd and 4th columns are the parameters (alpha and beta) of the beta distribution.  
The 5th column is the pattern of allele frequency of the mutated base in longitudinal samples (must be **increase** or **decrease** or **random**). **increase** and **decrease** represent the increasing (positive selection) or decreasing (purifying selection) of the mutated base in longitudinal samples. But **random** means the frequencies are randomly assigned to longitudinal samples (neutral selection).  
For example (trajectory1), **0.1** means 10% of the total mutations are generated following trajectory1.  
**0.5** and **0.5** mean that the allele frequencies of the mutated base in four longitudinal samples are randomly selected from the beta distribution (alpha=0.5, beta=0.5). **random** means that this mutation is potentially under the neutral selection (neither positive nor purifying selection).  

### Trajectory_from_beta_distribution  
```
trajectory1	0.1	0.5	0.5	random  
trajectory2	0.2	0.5	1.0	increase  
trajectory3	0.3	1.0	0.5	decrease  
trajectory4	0.4	1.0	1.0	random
```

## 2.13 Whether generate short insertions (Must be False or True)
If you want to generate short insertions, set it to True; otherwise set it to False
```
Generate_short_insertion=True
```

### 2.13.1 Total number of short-insertions
```
Short_insertion_number=10
```

### 2.13.2 Whether using mutation rate instead of a fixed total number of mutations (Must be False or True)
If want to generate fixed number of short insertions, set it to False;
If want to generate short insertions according to the length of genome and mutation rate, set it to True
```
Short_insertion_use_mutation_rate=False
```

### 2.13.3 Mutation rate across the genome, usually around 5e-6
The parameter only works when Short_insertion_use_mutation_rate=True; this paramter is disabled by default
```
Short_insertion_mutation_rate=5e-6
```

### 2.13.4 Generate the length of short insertion from beta distribution
The range of the length of short insertion is from 1 to 10 bp.  
The beta distribution (0\~1) is scaled to 0\~10 to simulate the length of the short indel.  
```
# pattern_name:	alpha:	beta:
Short_insertion_from_beta_distribution
0.5	3
```

## 2.14 Whether generate short deletions (Must be False or True)
If you want to generate short deletions, set it to True; otherwise set it to False
```
Generate_short_deletion=True
```

### 2.14.1 Total number of short-deletions
```
Short_deletion_number=10
```

### 2.14.2 Whether using mutation rate instead of a fixed total number of mutations (Must be False or True)
If want to generate fixed number of short deletions, set it to False;
If want to generate short deletions according to the length of genome and mutation rate, set it to True
```
Short_deletion_use_mutation_rate=False
```

### 2.14.3 Mutation rate across the genome, usually around 5e-6
The parameter only works when Short_deletion_use_mutation_rate=True; this paramter is disabled by default
```
Short_deletion_mutation_rate=5e-6
```

### 2.14.4 Generate the length of short deletion from beta distribution
The range of the length of short deletion is from 1 to 10 bp.
The beta distribution (0\~1) is scaled to 0\~10 to simulate the length of the short indel. 
```
# pattern_name:	alpha:	beta:
Short_deletion_from_beta_distribution
0.5	3
```

## 2.15 Whether generate long insertions (Must be False or True)
If you want to generate long insertions, set it to True; otherwise set it to False
```
Generate_long_insertion=True
```

### 2.15.1 Total number of long insertions
```
Long_insertion_number=3
```

### 2.15.2 Generate the length of long insertion from normal distribution
By default, the mean length of long insertion is from 5000bp, standard deviation is 500bp
```
# pattern_name:	mean:	standard deviation:
Long_insertion_from_normal_distribution
5000	500
```

## 2.16 Whether generate long deletions (Must be False or True)
If you want to generate long deletions, set it to True; otherwise set it to False
```
Generate_long_deletion=True
```

### 2.16.1 Total number of long deletions
```
Long_deletion_number=3
```

### 2.16.2 Generate the length of long deletion from normal distribution
For example, by default, the mean length of long deletion is from 5000bp, standard deviation is 500bp
```
# pattern_name:	mean:	standard deviation:
Long_deletion_from_normal_distribution
5000	500
```

# 3. Output of STEMSim
## 3.1 Raw sequencing files carrying mutations
The main output of STEMSim are raw sequencing files (.fq.gz) similar to the input (simulated raw sequencing reads).  
The only difference is that the output carries the mutations generated by STEMSim in corresponding reads.  
For results under "camisim" model, 
```
subject1_all_pooled_t0_mutated.fq.gz
```
is the combined reads from all reference genomes at time point t0.  

For results under "reads" model, 
```
subject1_Genome1_t0_mutated.fq.gz
```
is the mutated reads from Genome1 at time point t0.

Below are two examples of a single nucleotide variant and a short deletion:  
Example1: “G” to “A” substitution at pos-267372 in three longitudinal samples: the number of allele “G:A” in three samples is [19:1, 17:6, 6:15].
![igv_snapshot_SNV](https://user-images.githubusercontent.com/24690858/227972257-2bce871d-bb23-4aa3-8065-38f7fbfcf973.png)
Example2: “A” to “deletion” deletion at pos-358613 in three longitudinal samples: the number of allele “A:deletion” in three samples is [1:15, 1:18, 22:7].
![igv_snapshot_deletion](https://user-images.githubusercontent.com/24690858/227972397-30540e5b-5312-4140-9567-85cb2446d15f.png)

## 3.2 Detail information of generated mutations (SNV and short InDel) is output in [The Variant Call Format (VCF)]
```
test_rep1_Genome1.0_true_mutation.vcf
```

```
##fileformat=VCFv4.1
##source=STEMSim
##reference=/PATH/Bifidobacterium_breve_12L.fas
##INFO=<ID=DP,Number=1,Type=Integer,Description="Total Depth">
##FORMAT=<ID=GT,Number=1,Type=String,Description="Genotype">
##FORMAT=<ID=DP,Number=1,Type=Integer,Description="Read Depth">
##FORMAT=<ID=AD,Number=R,Type=Integer,Description="Allelic depths for the ref and alt alleles in the order listed">
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	Genome1.0_t0	Genome1.0_t1	Genome1.0_t2
NZ_CP006711.1	20605	.	G	C	100	.	DP=9	GT:DP:AD	1/1:3:0,3	1/1:3:0,3	0/1:3:2,1
NZ_CP006711.1	42926	.	C	CCTCACAT	100	.	DP=9	GT:DP:AD	0/0:6:6,0	./.:0:0,0	0/0:3:3,0
NZ_CP006711.1	51947	.	GCGTTTGCC	G	100	.	DP=10	GT:DP:AD	0/0:6:6,0	0/0:1:1,0	0/1:3:1,2
NZ_CP006711.1	58966	.	G	T	100	.	DP=13	GT:DP:AD	0/1:9:8,1	0/1:3:2,1	1/1:1:0,1
NZ_CP006711.1	59272	.	G	C	100	.	DP=13	GT:DP:AD	1/1:7:0,7	1/1:3:0,3	0/1:3:2,1
NZ_CP006711.1	60298	.	G	T	100	.	DP=12	GT:DP:AD	0/1:8:6,2	0/0:1:1,0	0/1:3:1,2
```

## 3.3 Detail information of generated long insertion/deletion
For each reference genome, there is a file recording the detailed information of mutations.  
```
test_Genome1.1_long_indel_record.txt
```
The 1st column is the name of the chromosome/contig.  
The 2nd and 3rd columns are the start and end positions of the long InDel.  
The 4th column indicates it is a long insertion or long deletion.  
The 5th columns are the proportion of this mutation in longitudinal samples, separated by ",".  
```
#CHROM	Start	End	Type	Longitudinal_proportion
NC_017218.1	220299	225577	long_deletion	0.07377899948547431,0.317540351928076,0.5067655469701166
NC_017218.1	485396	490451	long_insertion	0.990786312276879,0.9736504563581914,0.37841933459703236
NC_017218.1	821162	825616	long_deletion	0.07377899948547431,0.317540351928076,0.5067655469701166
```

## 3.4 PopANI and conANI between pairwise longitudinal samples for each genome
ConANI substitutions are called whenever the consensus base differs, and popANI substitutions are only called when there is no allelic overlap between samples (Olm, M. R., Crits-Christoph, A., Bouma-Gregson, K., Firek, B. A., Morowitz, M. J., & Banfield, J. F. (2021). inStrain profiles population microdiversity from metagenomic data and sensitively detects shared microbial strains. Nature Biotechnology, 39(6), 727-736.). They will be output in the  file like below:
```
Genome1.0_pairwise_ANI_between_longitudinal_samples.txt
```
There are two separate matrices for conANI and popANI. For each matrix, the element at i-th row and j-th col is the pairwise ANI between sample-i and sample-j.
```
conANI	Genome1.0_t0	Genome1.0_t1	Genome1.0_t2
Genome1.0_t0	1.0	0.999958567671022	0.9998703569061009
Genome1.0_t1	0.999958567671022	1.0	0.9999117892350791
Genome1.0_t2	0.9998703569061009	0.9999117892350791	1.0

popANI	Genome1.0_t0	Genome1.0_t1	Genome1.0_t2
Genome1.0_t0	1.0	1.0	1.0
Genome1.0_t1	1.0	1.0	1.0
Genome1.0_t2	1.0	1.0	1.0
```





