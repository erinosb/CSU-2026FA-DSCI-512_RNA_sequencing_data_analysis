<p align="center">
<img width="90%" alt="icons" src="../../05_images/headers_tab.png">
</p>

# Tabulation Using featureCounts

Let's log into alpine and make sure we have the following!

- Navigate to [https://ondemand-rmacc.rc.colorado.edu/](https://ondemand-rmacc.rc.colorado.edu/)
- Login, to JupyterLab
  - **Interactive Sessions** --> **Jupyter Sessions** --> **Launch**
- Load environment and navigate to the course directory

```bash
module load anaconda
conda activate 2026dsci
cd /scratch/alpine/<eID@colostate.edu>
cd DSCI512
```

- Next, navigate into your project folder, and the latest output folder.

Do you have the following? 

```
$ pwd
/scratch/alpine/jesshill@colostate.edu/2025_DSCI512/PROJ01_GomezOrte/03_output
$ ls 2025-12-09_output/03_feature/
EG01_counts.txt          EG04_counts.txt          EG07_counts.txt          EG10_counts.txt          EG13_counts.txt          EG16_counts.txt
EG01_counts.txt.summary  EG04_counts.txt.summary  EG07_counts.txt.summary  EG10_counts.txt.summary  EG13_counts.txt.summary  EG16_counts.txt.summary
EG02_counts.txt          EG05_counts.txt          EG08_counts.txt          EG11_counts.txt          EG14_counts.txt          EG17_counts.txt
EG02_counts.txt.summary  EG05_counts.txt.summary  EG08_counts.txt.summary  EG11_counts.txt.summary  EG14_counts.txt.summary  EG17_counts.txt.summary
EG03_counts.txt          EG06_counts.txt          EG09_counts.txt          EG12_counts.txt          EG15_counts.txt          EG18_counts.txt
EG03_counts.txt.summary  EG06_counts.txt.summary  EG09_counts.txt.summary  EG12_counts.txt.summary  EG15_counts.txt.summary  EG18_counts.txt.summary
```

Once you have your output files, let's save our logfiles into their own directory...

```
# Navigate to your scripts folder:
$ pwd
/scratch/alpine/<eID@colostate.edu>/DSCI512/PROJ01_GomezOrte/02_scripts
$ ls
$ mkdir 261202_logfiles
$ mv *.out 261202_logfiles
$ ls
```

----

## References

- [FeatureCounts online manual](https://subread.sourceforge.net/featureCounts.html)
- [FeatureCounts publication](https://pubmed.ncbi.nlm.nih.gov/24227677/) (Liao et al., Bioinformatics, Volume 30, Issue 7, 1 April 2014, Pages 923–930.)

----

## Intro to tabulation with featureCounts

**Course Pipeline**

<p align="center">
<img width="70%" alt="course pipeline" src="../../05_images/our_pipeline_long.png">
</p>

The next step in our pipeline is to **tabulate the number of reads that map to each gene using featureCounts**.

**featureCounts** simply counts the number of reads that fall within the limits of each “feature”.

:hammer_and_wrench: **EXERCISE:** How would you design a read-counting program to assign reads to different features? What would you consider to be a “feature”? Would it be an exon, a gene, or a transcript?

<p align="center">
<img width="70%" alt="htseq problem" src="../../05_images/htseq_problem.jpg">
</p>

How would you assign reads to features?

----


## The featureCounts approach

**featureCounts** solves this problem by only counting reads if they can uniquely be mapped to a single gene.

featureCounts has two levels of feature organization. **meta-features** are genes. **features** are exons. Each gene has multiple exons. Each exon is associated with only one gene.

> “We recommend that reads or fragments overlapping more than one gene are not counted for RNA-seq experiments because any single fragment must originate from only one of the target genes but the identity of the true target gene cannot be confidently determined.” Liao et al., 2014.

The featureCounts algorithm takes the following input and gives you the following output...

**featureCounts input:**

- .bam/.sam files. Also known as an alignment file.
- a .gtf/.gff annotation file for your genome

**featureCounts output:**

a counts.txt file containing count data for the entire experiment
a summary file for the entire experiment

What will the counts file look like?

- The counts file merges multiple .sam files into one counts.txt file:

```
GeneID     Chr     Start   End     Strand  Length  EG01.sam  EG02.sam.  EG03.sam 
Gene1      chrI    1234    1345    +       1324     0         0          0 
Gene2      chrI    2345    3456    +       2345     2345      1021       3452 
Gene3      chrI    5456    8467    +       1234     234       134        234 
```

- Note, these counts files are **digital**
- The reads per gene are not normalized. If you ordered or received more sequencing for one sample, the gene will have more reads associated with it for that sample.
- The reads per gene will need to be **normalized to account for read depth**. We will do this later in DESeq2.
- Just know that at this stage, you can't **eyeball** to see whether some gene is over-expressed in some sample.

**featureCounts Usage:**

- Obtain some .sam files to tabulate
- Obtain a .gtf file
- Write the featureCounts line of code
- Execute featureCounts using the pipeline

```
USAGE:
featureCounts [options] input_file1.sam
 
OPTIONS:
     -p                     # paired-end sequencing   #Default is for single-end
     -T <number>            # number of threads (use ${SLURM_NTASKS})
     -a <annotation_file>   # this will be your .gtf file (use the path link you wrote down)
     -o <output_file.txt>   # choose an output file name (../03_output/GomezOrte_feature_counts.txt)
```

**RNAsqueak featureCounts call**

<p align="center">
<img width="60%" alt="download" src="../../05_images/featureCounts_RNAsqueak.png">
</p>

**Questions:** 
- What is the featureCounts output? Where is it? Explore the output.
- How many reads were successfully mapped? How many alignments were unsuccessfully assigned to a gene? How long did it take?

-----

## One last task - Merge the Feature Counts files 

One last thing to do is to merge the featureCounts output files together into a single file that the DESeq2 R software can use.

To do this... 

- Navigate to our 02_scripts folder and locate the small script called `merge_counts_files.sh`.
- Open `merge_counts_files.sh` in a text editor
- Edit the section called `MODIFY THIS SECTION` to fit your output folder date and your metadata file.
- Set the date to the date you ran the analyzer script!!! 

```bash
#!/usr/bin/env bash
 
#!/usr/bin/env bash

################################################
# PROGRAM:
# merge_counts_files.sh
#
# DESCRIPTION:
# Run this at the end to merge all your counts files together
#
# AUTHOR:
# Erin Osborne Nishimura
#
# START DATE:
# November 19,2024
#
#
# Usage statement: 
# bash merge_counts_files.sh

########################
# MODIFY THIS SECTION
########################

#Select the proper date for the output file you'd like to merge:
day=`date +%Y-%m-%d`
#OR
#day='2024-11-20'


# Select the metadata file. Replace <metadata.txt> with your metadata path and file. 
# Mine looks like: metadata="../01_input/metadata_gomezOrte.txt"

metadata="<yourmetadatafile.txt>"

########################
# MERGE FILES
########################
```

- Next, run the code with a quick shell line... 

```bash
bash merge_counts_files.sh
```

- Check within the 03_featureCounts subdirectory that there is now a merged file called `2026-<mo>>-<day>_merged_counts.txt`
- Download the merged file to your local computer...

<p align="center">
<img width="40%" alt="download" src="../../05_images/download_counts.png">
</p>

- Download your metadata file to your local computer, too. 

Continue on to [Project Clean Up](3-5_Clean_Up.md)
