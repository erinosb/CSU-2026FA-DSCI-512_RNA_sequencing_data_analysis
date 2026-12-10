
# Bonus Content - Merging BigWig files

One thing I like to do is to merge my replicates together into a single .bw file that can be uploaded to a genome browser. This removes a lot of noise and creates lovely data. 

For the class, I had you download pre-made `_merge.bw` files, but this bonus content will explain how you can do this on your own.

<p align="center">
<img width="70%" alt="igv_screenshot" src="../../05_images/IGV_screenshot.png">
</p>

----

## What you'll need

**Software**

- [bigwigmerge](https://bioconda.github.io/recipes/ucsc-bigwigmerge/README.html)
- [bedgraphtobigwig](https://bioconda.github.io/recipes/ucsc-bedgraphtobigwig/README.html)

**The script**

  - The script is `merge_bws.sh` and you can copy and paste it from below.

**Input**

  - **.sizes file.** a file with the chromosomes listed and their sizes
    - Copy and paste from below or generate your own from info on NCBI Genomes
  - **.bw files.** You generated these in your output
   - Note - the .bw files generated from **RNASqueak** are normalized by default because I ran their generation with the option `--normalizeUsing CPM `. Please make sure you normalize your .bw files prior to merging.

**Output**

  - **_merged.bw.** A single combined .bw file for each condition combination

-----

## Download the software

You can do this on your local computer or on ALPINE

If you use conda, use the following commands:

```bash
conda install -c conda-forge -c bioconda ucsc-bigwigmerge
conda install -c conda-forge -c bioconda ucsc-bedgraphtobigwig
```

---

## Obtain the input - .sizes file

Obtain the length of each chromosome

 - Return to the [NCBI Genomes page](https://www.ncbi.nlm.nih.gov/home/genomes/)
 - Search for your organism
 - Download the chromosomes info
 - Create a file from this that contains just the chromosome name and its length (no headers)

*I used the following command line command to do this:*

```bash
cut -f 8,10 sequence_report.tsv | grep -v "Seq length" > celegans_chrom.sizes
```

*The resulting file looks like:*


```bash
NC_003279.8     15072434
NC_003280.10    15279421
NC_003281.10    13783801
NC_003282.8     17493829
NC_003283.11    20924180
NC_003284.9     17718942
NC_001328.1     13794
```

:hammer_and_wrench: **Exercise**. Copy and paste the above text into a file called `celegans_chrom.sizes`

-----

## Obtain the .bw files

These you can find these in your output:

```bash
~/PROJ/03_output/2026-<mo>-<da>_output/04_samtools
```

They are listed as <name>_sort.bw

----

## Obtain the script

Here is the script called `merge_bws.sh`. You can run it locally with bash or convert it to an `.sbatch` script and run it on alpine with sbatch.

```bash
#!/bin/bash
 
# Use bigwigMerge
# Usage: bigWigMerge in1.bw in2.bw .. inN.bw out.bedGraph
# This just adds up each .bw file together. 
 
bigWigMerge EG01_sort.bw EG02_sort.bw EG03_sort.bw Ecoli_15.bedGraph
bigWigMerge EG04_sort.bw EG05_sort.bw EG06_sort.bw Ecoli_20.bedGraph
bigWigMerge EG07_sort.bw EG08_sort.bw EG09_sort.bw Ecoli_25.bedGraph
bigWigMerge EG10_sort.bw EG11_sort.bw EG12_sort.bw Bsubtilis_15.bedGraph
bigWigMerge EG13_sort.bw EG14_sort.bw EG15_sort.bw Bsubtilis_20.bedGraph
bigWigMerge EG16_sort.bw EG17_sort.bw EG18_sort.bw Bsubtilis_25.bedGraph
 
 
 
# Use bedgraphtobigwig
# Usage: bedGraphToBigWig in.bedGraph chrom.sizes out.bw
# Because bigWigMerge outputs its added big files into a file called a bedGraph, you need to convert it back to a bigWig file again:
 
bedGraphToBigWig Ecoli_15.bedGraph celegans_chrom.sizes Ecoli_15_merged.bw
bedGraphToBigWig Ecoli_20.bedGraph celegans_chrom.sizes Ecoli_20_merged.bw
bedGraphToBigWig Ecoli_25.bedGraph celegans_chrom.sizes Ecoli_25_merged.bw
bedGraphToBigWig Bsubtilis_15.bedGraph celegans_chrom.sizes Bsubtilis_15_merged.bw
bedGraphToBigWig Bsubtilis_20.bedGraph celegans_chrom.sizes Bsubtilis_20_merged.bw
bedGraphToBigWig Bsubtilis_25.bedGraph celegans_chrom.sizes Bsubtilis_25_merged.bw
```

----

## Run it

```bash
$ bash merge_bws.sh
```

What you should now see are 12 new files called the following: 

```bash
Ecoli_15.bedGraph
Ecoli_20.bedGraph
Ecoli_25.bedGraph
Bsubtilis_15.bedGraph
Bsubtilis_20.bedGraph
Bsubtilis_25.bedGraph
Ecoli_15_merged.bw
Ecoli_20_merged.bw
Ecoli_25_merged.bw
Bsubtilis_15_merged.bw
Bsubtilis_20_merged.bw
Bsubtilis_25_merged.bw
```

----

## Use it

You can now take your six `_merged.bw` files that have your replicates merged together by diet and temperature and upload them either to IGV or UCSC genome browser. 

## Improve on it

How could you automate this script to take your metadata file as input and merge samples based on your condition columns?

Return to [Week4](../Week4/)

