## Generating genotype likelihood 

We use beagle 4.0 (https://faculty.washington.edu/browning/beagle/b4_0.html) for the imputation of the low coverage data mainly because it takes in genotype likelihoods. 

We therefore simply use GATK  HaplotypeCaller to create a multi-sample VCF using the following command:

java -Xmx90g -jar /gpfs/software/Anaconda2/opt/gatk-3.7/GenomeAnalysisTK.jar \
-T HaplotypeCaller \
-I  bams.list \
-R /gpfs/scratch/akwakye/OTHERS/ref_gasAcu1-4/gasAcu1-4.fa \
-nct 60 \
-L sites.list \
-o CH_15_M85_WL_22_23_24

The sites.list is a list of 6million polymorphic sites across the genome 


## Running beagle 4.0 

Beagle 



