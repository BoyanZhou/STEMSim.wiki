# Tutorial 

STEMSIM (short-term evolutionary mutations simulator) can generate mutations with various frequency distributions within strains in raw metagenomic sequencing data under a specified nucleotide substitution model. Thus, it provides command-line software to generate simulated datasets to assess methods for detecting short-term evolutionary mutations in metagenomic data.

# Workflow of STEMSIM

![image](https://user-images.githubusercontent.com/24690858/213226924-e1422310-5fbb-44be-96e9-129adec737c5.png)  
Step1: Simulate longitudinal samples (fastq) of microbial communities by CAMISIM (recommended) according to the given reference genomes (fasta).  
Step2: Align the raw sequencing reads to the genomes where they were simulated from by Bowtie2 to obtain the alignment files (sam/bam).  
Step3: Generate and record the locations of the mutations on reads according to the parameter setting.  
Step4: Modify the original simulated reads according to the read IDs and mutation positions recorded in Step3. The final output are the simulated reads (fastq) with mutations and the information of mutations (e.g. position in the genome and base type).  

# Parameters in configure file
## 1. path to Samtools and Bowtie2  
\# Samtools and Bowtie2 are two required tools of STEMSIM. You need to add them to the environment or provide the absolute path to them.   
\# If they have been added to the environment, you do not need to change these two parameters.  
\# Otherwise, you need to replace "samtools"/"bowtie2" with the absolute path to it.  
> Samtools_path=samtools  
> Bowtie2_path=bowtie2

## 2. number of longitudinal samples
\# This parameter is the number of   
\# Change the default value (4) to the number of  
> N_longitudinal_samples=4  

## 3. maximum number of threads for bowtie2  
> threads=4  

## 4. random seed
> Random_seed=123456  

## 5. Total number of short-term mutations
> Total_mutations=100  

## 6. Whether using mutation rate instead of a fixed total number of mutations (Must be False or True)
\# If want to generate fixed number of mutation, set it to False;  
\# If want to generate mutations according to the length of genome and mutation rate, set it to True  

> Use_mutation_rate=False  

## 7. Mutation rate across the genome, usually around 5e-5
\# Only works when use_mutation_rate=True; this paramter is disabled by default  

> Mutation_rate=5e-5  

## 8. Substitution model
\# Reference Website: http://www.bioinf.man.ac.uk/resources/phase/manual/node65.html  
\# rate of change from allele i (columns) to allele j (rows)  
\# Substitution model: must choose from JC69, K80, HKY85, TN93, REV  
\# JC69: The Jukes-Cantor model assumes equal base frequencies and equal mutation rates, therefore it does not have any free parameter.  
\# K80: The Kimura model assumes equal base frequencies and accounts for the difference between transitions and transversions with one parameter (alpha_transition is set to 1, only modify alpha_transversion).  
\# HKY85: The HKY85 model does not assume equal base frequencies and accounts for the difference between transitions and transversions with one parameter.  
\# TN93: The TN93 model has four frequencies parameters. It accounts for the difference between transitions and transversions and differentiates the two kinds of transitions (purine-purine & pyrimidine-pyrimidine).  
\# REV: The REV model is the most general model for nucleotide substitution subject to the time-reversibility constraint. It has four frequencies and five rate parameters.  

>  Substitution_model=HKY85  

## 9. Model paramters (modify the parameters below enclosed in quotation mark "")

>  K80:alpha_transition=alpha4=1.0,alpha_transversion=alpha1=alpha2=alpha3="0.5"  
>  HKY85:alpha_transition=alpha4=1.0,alpha_transversion=alpha1=alpha2=alpha3=alpha5="0.5"  
>  TN93:alpha_A-G=alpha_G-A=1.0,alpha_transversion=alpha1=alpha2=alpha3=alpha5="0.5",alpha4="0.5"  
>  REV:alpha1="0.5",alpha2="0.5",alpha3="0.5",alpha4="0.5",alpha5="0.5"  

Substitution_matrix_Q (for reference only, don't need to modify it)  
>        A$emsp;C $emsp;G               T  
>        A               -   $$\alpha_1$$\*pC   pG  $$alpha_2$$\*pT  
>   C	alpha1*pA	-		alpha3*pG	alpha4*pT  
G	pA		$$alpha$$3*pC	-		alpha5*pT  
>   T	alpha2*pA	alpha4*pC	alpha5*pG	-  

 
## 10. Whether use manually fixed, default is False
\# If set to True, will use the distribution generated from beta distribution  
Use_manually_fixed_trajectory=False

## 11. Manually fixed longitudinal patterns of mutations
\# pattern_name:proportion_in_all_patterns:longitudinal_proportions_of_mutations(separated by ",")  
\# The second col is the proportion of that trajectory in all generated mutations  
Manually_fixed_trajectory
trajectory1	0.1	0,0.2,0.7,1  
trajectory2	0.2	1,0.5,0.2,0  
trajectory3	0.3	0.2,0.3,0.2,0.3  
trajectory4	0.4	0.7,0.6,0.7,0.8  

## 12. Generate longitudinal trajectory of mutations from beta distribution
\# The parameters (alpha and beta) of beta distritution can be changed
\# pattern_name:	proportion_in_all_patterns:	alpha:	beta:	increase (or decrease or random)
Trajectory_from_beta_distribution
trajectory1	0.1	0.5	0.5	random  
trajectory2	0.2	0.5	1.0	increase  
trajectory3	0.3	1.0	0.5	decrease  
trajectory4	0.4	1.0	1.0	random  


