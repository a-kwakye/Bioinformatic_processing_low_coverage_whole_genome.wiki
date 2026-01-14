##  Generating genotype likelihood 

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

Beagle 4.0 is run on each chromosome. We therefore separate the vcf from gatk into separate chromosomes using the following command 

`for chr in $(bcftools query -f '%CHROM\n' CH_15_M85_WL_22_23_24.vcf.gz | sort -u); do`
    `tabix -h CH_15_M85_WL_22_23_24.vcf.gz "$chr" \`
        `| bgzip -c > CH_15_M85_WL_22_23_24_${chr}.vcf.gz`
`done`

We then run beagle as follows: 

`java -Xmx90G -jar beagle.r1399.jar \`
`gl=/gpfs/scratch/akwakye/Warfle_22_23_24/Imputation/CH_15_M85_WL_22_23_24_chrXVI.vcf.gz \`
`ref=/gpfs/scratch/akwakye/AIM_1/imputation_stickleback_TN5/beagle_phased_MAR_FW/unfiltered/GA_WGS_170_recalibrated_Snps6mil_chrXVI.phased.vcf.gz \`
`impute=True \`
`out=CH_15_M85_WL_22_23_24_chrXVI_imputed`



## Post beagle imputation 

After imputation, we can then re-assemble all the chromosomes into one VCF and then separate the individual VCF for further analyses. 

One particular instant we use the imputed vcf for is to estimate the genotype of the individuals at known freshwater adaptive alleles, such as in Figure 1 of [this paper](https://www.biorxiv.org/content/10.1101/2025.03.25.642177v1.full ). You can use [this script](https://github.com/a-kwakye/Rare-Jackpot-Individuals-Drive-Rapid-Adaptation-in-Threespine-Stickleback/blob/main/Calling_haplotypes_from_vcf.py) to estimate the genotypes at freshwater adaptive alleles 



