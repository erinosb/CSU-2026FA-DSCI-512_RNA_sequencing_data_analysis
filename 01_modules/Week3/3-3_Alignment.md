<p align="center">
<img width="90%" alt="icons" src="../../05_images/headers_arrows.png">
</p>

----

# Thursday, December 3, 2026

  * CURC Maintenance warning
  * Code Club - Tomorrow (Friday), 9am - 10am. This room
  * Go back to automation and make sure everyone has all the files


----

# Take the survey:

[RNAsqueak survey](https://forms.gle/rn3muNeh2zugXtW76)


<p align="center">
<img width="40%" alt="icons" src="../../05_images/QR_RNAsqueakSurvey.png">
</p>


----

# Introduction to Alignment 

<p align="center">
<img width="70%" alt="course pipeline" src="../../05_images/our_pipeline_long.png">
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

## What happened during Alignment?

HISAT2 takes as input **.fastq files** and **genome indexes** and produces a **.sam** (Sequence Alignment Map) file as output. There is one .sam file for each pair of paired-end .fastq files. It also gives us a report.

Let's peek in a summary file. It should be located within `03_output/<date>/02_hisat2`:

```
$ more EG01_summary.txt
5353080 reads; of these:
  5353080 (100.00%) were paired; of these:
    139104 (2.60%) aligned concordantly 0 times
    5083972 (94.97%) aligned concordantly exactly 1 time
    130004 (2.43%) aligned concordantly >1 times
    ----
    139104 pairs aligned concordantly 0 times; of these:
      3860 (2.77%) aligned discordantly 1 time
    ----
    135244 pairs aligned 0 times concordantly or discordantly; of these:
      270488 mates make up the pairs; of these:
        164326 (60.75%) aligned 0 times
        103380 (38.22%) aligned exactly 1 time
        2782 (1.03%) aligned >1 times
98.47% overall alignment rate
```

- **Aligned concordantly** - the forward and reverse reads aligned, one with the sense & one with the anti-sense strands.
- **Aligned discordantly** - both the forward and reverse aligned but the stranding doesn't make sense (ie: they're both pointed the same direction).
- **0 times** - either the forward or the reverse strand or both didn't align. Split them up and try again.
- **Multiple alignments** - some pairs map to more than one location. This often happens when there are repetitive regions within a genome. What happens then? HISAT2 keeps track of the primary location which is the location to which the pair maps with the highest possible alignment score. By default, HISAT2 will keep 2 primary alignments. You can change this option with -k. You can also tell HISAT2 to keep secondary alignments with –secondary. Now that our sequence reads are so long (150 bp x 2 = 300 bp) there are typically at least a few nucleotides that can distinguish repetitive reads.

Let's peek in a .sam file. It should be located somewhere in your directory `03_output`:

```
$ more EG01.sam
(2025dsci) [jesshill@colostate.edu 02_hisat2]$ more EG01.sam 
@HD     VN:1.0  SO:unsorted
@SQ     SN:chrI LN:15072434
@SQ     SN:chrII        LN:15279421
@SQ     SN:chrIII       LN:13783801
@SQ     SN:chrIV        LN:17493829
@SQ     SN:chrM LN:13794
@SQ     SN:chrV LN:20924180
@SQ     SN:chrX LN:17718942
@PG     ID:hisat2       PN:hisat2       VN:2.2.1        CL:"/projects/jesshill@colostate.edu/software/anaconda/envs/2025dsci/bin/hisat2-align-s --wrapper basic-0 -x /scratch/summit/erinnish@colostate.edu/DSCI512/PROJ02_ce11IndexBuild/ce11 --summary-file ../03_output/2020-11-19_output/02_hisat2/EG01_summary.txt -p 10 --passthrough --read-lengths 101,92,99,96,91,100,93,90,95,98,97,88,87,94,89,86,81,80,68,46,83,79,76,75,74,73,70,66,65,59,58,53,50,43,41,39,34,32 -1 ../03_output/2020-11-19_output/01_fastp/EG01/EG01_trim_1.fastq -2 ../03_output/2020-11_19_output/01_fastp/EG01/EG01_trim_2.fastq"
SRR5832182.4    99      chrIII  10215997        60      101M    =       10216103        207     GGCGACTCCACGAGCATAAGCTCCGGCGAATTTGCTTTCATTGTTCAAAGCAGCGATAGCGGCGATGAATTGAGCCATTGGATGGAGGTTATCTGGGAAGT   DDDDDHIIIIIIIIIIIIIIIIIIIIIIIHHIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIHIHIIIIIIIIIIIIIIH   AS:i:0 XN:i:0  XM:i:0  XO:i:0  XG:i:0  NM:i:0  MD:Z:101        YS:i:0  YT:Z:CP NH:i:1
SRR5832182.4    147     chrIII  10216103        60      101M    =       10215997        -207 AGCATTCGGACAACGTGGGTTGGAAGATCGGCACGGGCGTTCCATTCTTTTGTGATAGCGGCAGTCTGGGCCTCGGATGGAACATCTCCTGTACACAAAAG FIIIIHIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIHIIIIIIIIDDDDD AS:i:0 XN:i:0  XM:i:0  XO:i:0  XG:i:0  NM:i:0  MD:Z:101        YS:i:0  YT:Z:CP NH:i:1
```

**Yikes! That looks crazy**

- Basically, all you need to remember is that the .sam file will retain the sequence and quality scores of any reads that align to the genome. It will add to that information the location in the genome where the pair of (or individual) read(s) map.
- [.sam format - wikipedia](https://en.wikipedia.org/wiki/SAM_(file_format))
- [.sam lookup FLAG app](https://broadinstitute.github.io/picard/explain-flags.html) - each pair of reads, if mapped, will be given a code called a “FLAG”. Enter the FLAG # in this little app to decipher the code.
- A .bam (Binary Alignment Map) file is a compressed .sam file. Think of it as a zipped file.

> [!WARNING]
> .sam files are huge! They take up a lot of space. .bam files are more compact.

## Bonus Content on hisat2 details and options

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

Continue on to [Tabulation](3-4_Tabulation.md)
