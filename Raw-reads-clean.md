**This step of the workflow is to clean up raw data, which includes trimming for quality, removing adapters, merging overlapping reads, removing duplicates and reads sourced from contamination.**
 
***
**Paired end reads:**

**Command and options**:

    (seqCap) kebi@NachmanAnalysis:~$ seqCap cleanpe
    Usage: seqCap cleanpe  [options]
    
    Options:
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
-f     DIR      Path to the folder of raw fastq files
-o     DIR      Path to the results folder 
-c     FILE     Contaminant file
-m     FLOAT    percent similarity to contaminant file to
                consider a read to be a contaminant
                [0.90]
-R     INT      1=remove duplicates; 0 = keep all duplicates [1] 
                Note: for DGE analysis using RNAseq data, keeping 
                or removing duplicates is still on debate. 
-k     INT      Number of threads needed for bowtie2 alignment 
                (remove contamination), pigz (compress files),
                trimmomatic (trimming adapters and low qual), read 
                error correction (for de novo assemblies) [4]
-h     INT      Trimmomatic trimming length cutoff [36]
-q     INT      Quality trimming threhold [20]
-d     CHAR     The particular library that you like to process, 
                if "all" is specified, all libraries in the folder
                (-f) will be processed sequenctially [all]
-M     INT      Also keep unmerged overlapping PE reads? 
                1 = yes (for DGE)
                0 = no (for SNP calling) [0]
-g     FLOAT    Maximum allowed ratio between the number of 
                mismatched base pairs and the overlap length [0.1]
-z              If z is supplied, use fastQC to evaluate 
                cleaned sequence reads [null]

#### The above assumes trimming Truseq adapters only
#### For trimming Nextera PE transposase adapters
-n              If n is supplied assuming trimming Nextera PE transposase Adapters ONLY [null]

####  Error correction is only recommended for de novo assemblies  ####
####  DO NOT run error correction for alignment based analyses ####

-N     INT      error correction
                0 = no error correction -- default
                1 = using bfc (when number of reads is < 30 million)
                2 = using Rcorrector (when number of reads is >= 30 million)
                [0]
-G     INT      if N=1 approx genome size (k/m/g allowed)
                for transcriptomic data set this to 50m [50m] 

#### rescale qualty scores for museum DNA:
-A              Sequence are from museum samples [null]
-B     FILE     a reference genome for alignment (for popgen projects)
-C     FOLDER   a folder with individual assemblies as references 
                (for phylogenetic projects)
-D     INT      Maximum alignment score acceptable for the best alignment. 
                Recommend use 150-180  
                (roughly 5-6 mismatches are allowed per read) [180].
-S              save DNA damage stats report? [null]                                

Note: 1) do not do error correction (-N/-T) for museum DNA samples!

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

