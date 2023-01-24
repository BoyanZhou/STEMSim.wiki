# Tutorial 

STEMSIM (short-term evolutionary mutations simulator) can generate mutations with various frequency distributions within strains in raw metagenomic sequencing data under a specified nucleotide substitution model. Thus, it provides command-line software to generate simulated datasets to assess methods for detecting short-term evolutionary mutations in metagenomic data.

# Workflow of STEMSIM
![image](https://user-images.githubusercontent.com/24690858/213354789-514b184a-2281-4ce1-a810-22a7188db902.png)

Step1: Simulate longitudinal samples (fastq) of microbial communities by CAMISIM (recommended) according to the given reference genomes (fasta).  
Step2: Align the raw sequencing reads to the genomes where they were simulated from by Bowtie2 to obtain the alignment files (sam/bam).  
Step3: Generate and record the locations of the mutations on reads according to the parameter setting.  
Step4: Modify the original simulated reads according to the read IDs and mutation positions recorded in Step3. The final output are the simulated reads (fastq) with mutations and the information of mutations (e.g. position in the genome and base type).  

# Parameters in configure file
## 1. path to Samtools and Bowtie2  
Samtools and Bowtie2 are two required tools of STEMSIM. You need to add them to the environment or provide the absolute path to them.   
If they have been added to the environment, you do not need to change these two parameters.  
Otherwise, you need to replace "samtools"/"bowtie2" with the absolute path to it.  

```
Samtools_path=samtools  
Bowtie2_path=bowtie2
```

## 2. number of longitudinal samples
This parameter is the number of longitudinal samples for each subject in your data.   
Change the default value (4) to the number of longitudinal samples for each subject in your data.  
```
N_longitudinal_samples=4
```  

## 3. maximum number of threads for bowtie2  
This parameter is the number of threads for alignment by bowtie2.   
You can change the default value (4) to the number you want.  
```
threads=4
```  

## 4. random seed
```
Random_seed=123456
```  

## 5. Total number of short-term mutations
You can change the default value (100) to the number of mutations that you want to generate for each genome.  
But this parameter is conflict with the parameter6 (generate mutations proportional to the length of the genome).  
```
Total_mutations=100
```  

## 6. Whether using mutation rate instead of a fixed total number of mutations (Must be False or True)
If you want to generate a fixed number of mutations, set it to False;  
If you want to generate mutations according to the length of the genome and mutation rate, set it to True.  
```
Use_mutation_rate=False
```  

## 7. Mutation rate across the genome
The parameter will generate mutations proportional to the length of the genome.  
Only works when use_mutation_rate=True; this parameter is disabled by default.  
```
Mutation_rate=5e-5
```  

## 8. Substitution model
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

## 9. Model parameters 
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

## 10. Whether using manually fixed longitudinal patterns of mutations, the default is False
If set to True, will use the manually fixed longitudinal patterns of mutations (parameter11).  
By default, it uses the parameter12.  
```
Use_manually_fixed_trajectory=False
```

## 11. Manually fixed longitudinal patterns of mutations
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
## 12. Generate longitudinal trajectory of mutations from the beta distribution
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

# Output of STEMSim
## 1. Raw sequencing files carrying mutations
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

## 2. Detail information of generated mutations in each genome
```
subject1_Genome1_true_mutation.txt
```
For each reference genome, there is a file recording the detailed information of mutations.  
The 1st column is the position of the mutation in the genome.  
The 2nd and 3rd columns are the reference base and mutated base.  
The 4th and 5th columns are the read counts of the reference base and mutated base in three longitudinal samples.  
```
5669	T	G	1:2:0	7:0:0
15634	G	T	2:4:1	3:1:0
89913	C	T	3:1:3	3:0:6
93156	T	G	1:1:2	2:1:1
182524	T	G	3:1:1	5:1:0
198641	T	C	1:0:1	9:0:0
```


