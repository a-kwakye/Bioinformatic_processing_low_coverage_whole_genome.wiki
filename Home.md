Welcome to the Bioinformatic_processing_low_coverage_whole_genome wiki!

In the following tutorial, I will provide steps for processing low coverage whole genomes using reads prepared by TN5 transposase based library construction. The expected coverage for the samples processed in this tutorial is 1X. The pipeline is used by the Veeramah Lab for most of the work in threespine stickleback, but it can easily be adapted to any study system. Most of the pipeline follow GATK best practices, and can therefore be used for high coverage genomes as well. The Veeramah Lab has another tutorial on processing poolseq whole genomes, also based on GATK best practices and can be found [here](https://jabryan-sb.github.io/SticklebackWGS/)  

# Processing reads 
1. The first step processing the reads is to understand the naming of the reads. This will help in modifying the script to suit your own data, especially in the next step of the pipeline. First make a list of all the reads using [this script](https://github.com/a-kwakye/Bioinformatic_processing_low_coverage_whole_genome/blob/main/sample_list.py)
2. We first remove adapters. If you are unfamiliar with adapters using the AdapterRemoval software

## 
