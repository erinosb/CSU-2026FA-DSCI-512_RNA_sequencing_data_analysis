<p align="center">
<img width="90%" alt="icons" src="../../05_images/headers_pipes.jpg">
</p>

# Automation

We will use the pipeline [RNAsqueak](https://github.com/erinosb/RNAsqueak) to automate our RNA-seq data analysis. It includes quality control, alignment, tabulation, and format conversion for paired-end, short read RNA-seq projects and is processed as an array job (meaning samples will be run/processed in parallel, which makes it much faster). 

  - Follow the link: [RNAsqueak](https://github.com/erinosb/RNAsqueak)
  - Let's explore the pipeline 
  - Explore the installation instructions

----

## RNAsqueak - Installation

:hammer_and_wrench: **Exercise:** Follow the detailed instructions for installation of RNAsqueak here: [Installation](https://github.com/erinosb/RNAsqueak#installation)

----

## RNAsqueak - Execution

Let's explore the steps to follow: [Instructions](https://github.com/erinosb/RNAsqueak#instructions---how-to-modify--run-this-pipeline)

Luckily, we have done many of these steps:

  1. ~~Set up a directory structure~~ **DONE**
  2. ~~Ensure you have fastq files in your 01_input folder~~ **DONE**
  3. ~~Create a metadata file~~ **DONE**
  4. ~~Gather the genome files you'll need~~ **DONE**
     - ~~Download your genome (.fasta files)~~ **DONE**
     - ~~Build an index out of your genome (.ht2 files)~~ **DONE**
     - ~~Download (or obtain) an annotation file (.gtf or .gff)~~ **DONE**
  5. Modify the execute script
  6. Modify the analyzer script
     - Point it to the genome, index, .gtf, input folder, and .fastq files
  7. Run the scripts
  8. Merge the counts files
  9. Clean up the project

Today, we will work through steps 5, 6, and 7.

Work through the description of each task here:

  * [Modify the execute script](https://github.com/erinosb/RNAsqueak#5-modify-the-execute-script)
  * [Modify the analyzer script](https://github.com/erinosb/RNAsqueak#6-modify-the-analyzer-script)
  * [Run the scripts](https://github.com/erinosb/RNAsqueak#7-run-the-scripts)

## Explanation - how it works



Continue on to [Alignment](3_3_Alignment.md)
