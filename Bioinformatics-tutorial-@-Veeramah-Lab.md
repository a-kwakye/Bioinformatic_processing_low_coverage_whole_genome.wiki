In the following tutorial, I will provide steps for processing low coverage whole genomes using reads prepared by TN5 transposase based library construction. The expected coverage for the samples processed in this tutorial is 1X. The pipeline is used by the Veeramah Lab at Stony Brook University for some of the work on threespine stickleback, but it can easily be adapted to any study system. Most of the pipeline follow GATK best practices, and can therefore be used for high coverage genomes as well. The Veeramah Lab has another tutorial on processing poolseq whole genomes, also based on GATK best practices and can be found [here](https://jabryan-sb.github.io/SticklebackWGS/).  

# Adapter removal and mapping of reads 

1. The first step in processing the reads is understanding the naming of the reads. This will help in modifying the script to suit your own data, especially in the next step of the pipeline. First make a list of all the reads using [this script](https://github.com/a-kwakye/Bioinformatic_processing_low_coverage_whole_genome/blob/main/sample_list.py).

2. We remove adapters using the software AdapterRemoval. The software requires two files --file1 and --file2, which are the two reads that you usually get from paired-end sequencing. In the example case used for this tutorial, these files end with L1_1.fq.gz and L1_2.fq.gz respectively.

3. After removing the adapters, we map the reads to the reference genome using bwa with options: bwa mem -M -t 1. We pipe the sam file produced by bwa to samtools to create a bam file. Multiple bam files are created: the bam file ending in PE_bam contains reads with paired mates; ME_bam contains those with only single read (singletons). Those ending in MEt_bam are discarded and are not used downstream.  

##### I have combined the adapter removal steps and bwa mapping steps as one script [here](https://github.com/a-kwakye/Bioinformatic_processing_low_coverage_whole_genome/blob/main/TN5_library_adapter_removal_mapping_MP.py)


# Processing bams 
1. The next step is to add readgroups to the bams using picard AddOrReplaceReadGroups command. 

2. Then we mark duplicates using picard MarkDuplicates. Note that we do not receive these duplicates by setting the option REMOVE_DUPLICATES=FALSE

#####  We perform the above processing for PE_bams and ME_bams separately 

3. We then merge them together using samtools merge.

4. We use samtools flagstat to output the mapping and processing statistics

#### All the processing steps have been put under one shell script that can be found [here](https://github.com/a-kwakye/Bioinformatic_processing_low_coverage_whole_genome/blob/main/processing_bams.sh), and has been multiprocessed using [this script](https://github.com/a-kwakye/Bioinformatic_processing_low_coverage_whole_genome/blob/main/TN5_library_processing_bams_MP.py). A script for submitting a slurm job can be found [here](https://github.com/a-kwakye/Bioinformatic_processing_low_coverage_whole_genome/blob/main/TN5_processing_bams_slurm.sb)

# Base Quality Score Recalibration (BQSR)
A crucial step in the pipeline due to the low coverage nature of the sequences, which means we utilize approximate genotype likelihoods in most of the analyses we do using this data. Approximating genotype likelihoods rely heavily on accurate error approximations. You can read more about BQSR [here](https://gatk.broadinstitute.org/hc/en-us/articles/360035890531-Base-Quality-Score-Recalibration-BQSR)

The BQSR step requires known variable sites. We use a set of known sites previously identified in Roberts Kingman et. al 2021, and if you are working on Stony Brook's seawulf, the absolute path at the beginning of the BQSR script attached [here](https://github.com/a-kwakye/Bioinformatic_processing_low_coverage_whole_genome/blob/main/TN5_BQSR.py) should work fine, as it directs to the Veeramah Lab shared space. After the BQSR steps, there's an R script to plot the stats, such as quality scores before and after the recalibration, which can be found [here](https://github.com/a-kwakye/Bioinformatic_processing_low_coverage_whole_genome/blob/main/BQSR.R). [Here](https://github.com/a-kwakye/Bioinformatic_processing_low_coverage_whole_genome/blob/main/TN5_bqsr.sb) is a template of the slurm job. 

After recalibration, sort and index the resulting bam file and it will be ready for conducting your analyses. 







