<p align="center">
<img width="90%" alt="icons" src="../../05_images/headers_arrows.png">
</p>

# Introduction to Alignment 

<p align="center">
<img width="700" alt="course pipeline" src="https://github.com/jesshill/CSU-2025FA-DSCI-512-001_RNA-Sequencing_Data_Analysis/blob/main/Images/course_pipeline.jpg">
</p>

- We are at the **align reads** to the **reference genome** step.
- Also called **mapping**, this step takes all the high-quality reads that were output from **fastp** and searches for their place of origin within the reference genome.
- We expect that for mRNA-seq these regions should be heavily enriched for **exon** sequences.
- For this reason, RNA-seq aligners need to take into account the fact that many reads may span **exon-exon junctions** where introns were spliced out.

----

## Aligners

- There are many different **alignment programs**, also known as **aligners**, to choose from.
- Typically, different aligners are designed with different strategies and attributes in mind.
- In the past, the choice of aligner had the potential to make a big impact on the results and inferences. More recently, aligner behavior has improved and convergently evolved. The choice of aligner is not likely to make a marked impact on your conclusions.

Here are some examples of aligners you may encounter:

| Aligner | Should I consider it? | Notes  | Reference |
| ------- | --------------------- | ------ | --------- |
| Tophat/Tophat2 | Just no | Out of date; slow; authors of the software dissuade against its use | no |
| STAR | yes | A very popular choice; very fast; extensible with a whole set of software | [STAR Github](https://github.com/alexdobin/STAR) |
| Salmon | yes | A popular choice; fast; lightweight version; accounts for some types of biases | [Salmon](https://salmon.readthedocs.io/en/latest/salmon.html) |
| Hisat2 | yes | A Nishimura lab favorite; very fast; user-friendly | [Hisat2](http://daehwankimlab.github.io/hisat2/main/) |
| Kallisto | yes | Excellent for model organisms with robust reference transcriptomes; Goes straight to tabulating the reads to known transcriptomes; skips some aspects of alignment | [Kallisto](https://pachterlab.github.io/kallisto/) |
| Trinity or SOAPdenovo-Trans | only if your genome isn't sequenced | These are two alignment tools that can be used if you don't have a reference genome | [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) and [SOAPdenovo-Trans](https://github.com/aquaskyline/SOAPdenovo-Trans) |

All of these aligners should be available to install on ALPINE using conda... [bioconda](https://bioconda.github.io/index.html).

----

## We will use HISAT2

- Reference manual:
  - [HISAT2 web-manual](http://daehwankimlab.github.io/hisat2/manual/)

- HISAT2 reference publications:
  - [Origional 2016 HISAT publication](https://www.nature.com/articles/nprot.2016.095)
  - [HISAT: a fast spliced aligner with low memory requirements](https://www.nature.com/articles/nmeth.3317)
  - [The latest 2019 HISAT2 publication](https://www.nature.com/articles/s41587-019-0201-4)


----

## About HISAT2

- **HISAT2** stands for **Hierarchical Indexing for Spliced Alignment of Transcripts**
- The HISAT2's alignment strategy:
  - First, map reads that perfectly match to exons
  - Second, map exon-exon-junction-spanning reads with >15 nt of homology to either exon.
  - Third, go back and map exon-exon-junction-spanning reads with <15 nt of homology
- HISAT2's special attributes
  - HISAT2 is incredibly fast compared to other aligners. How does HISAT2 achieve its speed? HISAT2 splits the genome into chunks and tabulates the contents within each chunk into indexes. The developers analogize this as creating a “table of contents” for the genome. Instead of searching for homology to a given read throughout the genome, the algorithm searches the indexes first and iterates through each genomic possibility.
  - HISAT2 is flexible enough to allow for SNP mismatches. This is important for sequencing human individuals who vary in their genomes at millions of single-nucleotide loci.

<p align="center">
<img width="80%" alt="hisat2" src="../../05_images/hisat2.png">
</p>

## HISAT2 alignment strategy 

- Figure from Kim et al., 2015. HISAT: a fast spliced aligner with low memory requirements. Nature Methods. 12, p357–360.
- First: M reads are mapped first. Completely aligned to a given exon. All unmapped reads are reserved.
- Second: Using the previously unmapped reads, all 2M_gt_15 reads are mapped. These have more than 15 bp of homology within each exon. The unmapped reads are reserved.
- Third: Using the previously unmapped reads, all the remaining small-anchor and “other” models are tried. These contain 1 - 15 bp of homology to each exon, or they span more than two exons.

## How do we use HISAT2? 

1. Install software (done)
2. Prepare the genome (done)
    - Download genome information (.fasta)
    - Build indexes – this is like writing the index to a book
3. Run HISAT2 (with RNAsqueak)
    - Input: FASTQ files (two for each read if you’re doing paired-end)
    - Input: Genome indexes (created above)
4. Get HISAT2 output
    - Output: .bam files – alignment files
    - Output: Log files

Let's explore the part of the RNAsqueak code that executes hisat2:

<p align="center">
<img width="80%" alt="code hisat2" src="../../05_images/hisat2_RNAsqueak.png">
</p>


## Bonus Content...

<details>
  <summary>More detailed alignment instructions: click to expand/collapse</summary>

---

**1. Gather input files and information**
- Here is the HISAT2 usage. It will tell us the input files we need:
  
```
hisat2 [options] -x <hisatpath> -1 <file_1.fastq> -2 <file_2.fastq> -S <outputfilename.sam> 
 
Required input:
  -x </hisatpath/prefix>          # hisatpath is the path to the location of the hisat2 indexes (~/PROJ02_ce11IndexBuild in our case).
                                  # prefix is the name of the hisat2 indexes (ce11, in our case)
                                  # This path and prefix should be in the paths.txt file your wrote earlier
  -1 <file_1.fastq>               # this is the forward .fastq file 
  -2 <file_2.fastq>               # this is the reverse .fastq file
  -S <outputfilename.sam>         # this will be the name of the outputfile

Options:
  --summary-file <summaryfilename.txt>   # Print out a summary
  --no-unal                              # Suppress SAM records for reads that failed to align
  -p <numbers of threads>                # number of cores to use. can automatically be pulled out of the header region using ${SLURM_NTASKS}
```

- For our purposes, we'll used the smaller tester files that we trimmed last time. These should be located in `03_output` and named something like... `EG01_trim_1.fastq` and `EG01_trim_2.fastq`

**2. Ensure the software can be executed**
- We will perform this exercise in the same `PROJ01_GomezOrte` directory as before.
- Navigate to your `02_scripts` sub-directory
- Start a new script called `alignReads.sbatch`
- Copy the following into your script file:   

```
#!/usr/bin/env bash
 
#SBATCH --job-name=hisat2_align 
#SBATCH --nodes=1                        # this script is designed to run on one node
#SBATCH --ntasks=4                       # how many cores you want to use (up to 24)
#SBATCH --time=00:20:00                  # how much time to request
#SBATCH --partition=amilan               # modify this to reflect which queue you want to use
#SBATCH --qos=normal                     # the quality of service for the partition we are using 
#SBATCH --output=log_align_%j.txt        # capture  output in a logfile with %j as jobID
 
# hisat2 command
hisat2
```

- test your code using:

```
$ sbatch alignReads.sbatch
$ squeue -u $USER
$ scheck
$ sa
$ more log_align_<jobID>.txt
```

- The output should be the usage instructions for hisat2. If you see this, hooray! You are able to execute the code.

**3. Write the line of code**

```
#!/usr/bin/env bash
 
#SBATCH --job-name=hisat2_align 
#SBATCH --nodes=1                        # this script is designed to run on one node
#SBATCH --ntasks=4                       # how many cores you want to use (up to 24)
#SBATCH --time=00:20:00                  # how much time to request
#SBATCH --partition=atesting             # modify this to reflect which queue you want to use
#SBATCH --qos=testing                    # the quality of service for the partition we are using 
#SBATCH --output=log_align_%j.txt        # capture  output in a logfile with %j as jobID
 
# hisat2 command line
 
hisat2 \
--summary-file EG01_summary.txt \
--no-unal \
-p ${SLURM_NTASKS} \
-x ../../PROJ02_ce11IndexBuild/ce11 \
-1 ../03_output/EG01_trim_1.fastq \
-2 ../03_output/EG01_trim_2.fastq \
-S ../03_output/EG01.sam \
```

**Tip:** Using backslashes `\` is a convenient way of splitting a single long line of code into multiple lines for easier reading.

**Warning:** When using the backslashes `\`, any space characters AFTER the slash will break the code into two lines

- How do I know if it worked?
  - If your alignment (HISAT2) run worked properly, you should have...
    - An EG01.sam file (in the output directory you specified)
    - An EG01_summary.txt file (in the output directory you specified)
    - Both the EG01_summary.txt file and the log_align_<eID#>.txt file should contain this report:

```
5353080 reads; of these:
  5353080 (100.00%) were paired; of these:
    139102 (2.60%) aligned concordantly 0 times
    5083976 (94.97%) aligned concordantly exactly 1 time
    130002 (2.43%) aligned concordantly >1 times
    ----
    139102 pairs aligned concordantly 0 times; of these:
      3860 (2.77%) aligned discordantly 1 time
    ----
    135242 pairs aligned 0 times concordantly or discordantly; of these:
      270484 mates make up the pairs; of these:
        164324 (60.75%) aligned 0 times
        103378 (38.22%) aligned exactly 1 time
        2782 (1.03%) aligned >1 times
98.47% overall alignment rate
```

---

</details>

Continue on to [Building Indexes](3_4_Building_Indexes.md)
