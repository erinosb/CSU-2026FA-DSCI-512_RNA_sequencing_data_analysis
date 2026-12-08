<p align="center">
<img width="90%" alt="icons" src="../../05_images/headers_plots.png">
</p>

# Tuesday, December 8, 2026

# Differential expression analysis with DESeq2

## Learning objectives

- Learn about DESeq2 and **what it does**.
- Know the **five steps** of what DESeq2 does.
- Understand that DESeq2 does not use a Poisson distribution to model the spread of the data. Instead it uses a **negative binomial distribution** because RNA-seq data naturally is **overdispersed**.
- Understand why **multiple testing correction** is required and that the **Benjamini-Hochberg Correction** is the type that is used by DESeq2.
- Know how to read and interpret three types of plots. 
  - [Distance matrix plot](https://en.wikipedia.org/wiki/Distance_matrix)
  - [PCA Plot](https://en.wikipedia.org/wiki/Principal_component_analysis)
  - [MA-plot](https://en.wikipedia.org/wiki/MA_plot)
  - [Volcano plot](https://en.wikipedia.org/wiki/Volcano_plot_(statistics))
  - [Heatmaps and hierarchical clustering](http://www.opiniomics.org/you-probably-dont-understand-heatmaps/)

----

## References

Most of the commands in the .R script we'll use today are verbatim taken from the Vignette:

- [http://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html](http://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html)
- Most recent vignettes are always linked to the [DESeq2 webpage](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) under “Documentation”;
- Tip: Download your own copy of the instructions because it is difficult to locate older versions.

---

## Differential Expression Analysis with DESeq2

We will first introduce DESeq2 through the next powerpoint lecture: [Differential Expression Analysis with DESeq2]()

---

## DESeq2 Exercises

we will use **DESeq2**, an **R package**, that we will run in **RStudio**.


## Exercise - Analyze Gomez-Orté Dataset in R using DESeq2

For this, we will do everything on your local computer. You won't need to log into ALPINE.

**Start a project on your laptop**

- Navigate to a directory on your local laptop/desktop using your Finder (Mac) or Explorer (PC)
- Start a DESeq2 project
- Give the project directory a name like DSCI512_DESeq2

**Initiate some sub-directories**

- `01_input`
- `02_scripts`
- `03_output`

Download these input files from ALPINE:

- Your metadata file:
  - `~/01_input/metadata_gomezOrte.txt`
- Your merged counts.txt file:
  - `~/DSCI512/PROJ01_GomezOrte/03_output/<DATE>_output/03_feature/2025-<mo>-<da>_merged_counts.txt`

NOTE: if you DON'T have your own counts file, you can “borrow” an old one from [here]()

**Download script**

- Same directory as above
- Download both the old and new scripts for good measure, though the old script has some aspects that are not currently functional, so you should really just work from the new script. Place the script(s) in your `02_scripts` directory.


explore the files you have acquired. 

**Where did these files come from? What will you need for your final exam project?**

- You'll need your `metadata.txt` file. Located on ALPINE under `01_input`
- You'll need your `counts.txt` file. This is the output from featureCounts. It is saved as... `~/03_output/<DATE>_output/03_feature/counts.txt`
- You'll hack a copy of this same DESeq2 script to suit your needs.

## RStudio

- Open the script file in Rstudio
- We will switch over to the DESeq2 script file now.


### Citations

Please cite all the software you use in your RNA-seq data analysis in any published works:

- fastp, hisat2, featureCounts, samtools, etc.
- Please cite R: [citing R](https://ropensci.org/blog/2021/11/16/how-to-cite-r-and-r-packages/)
- Please cite all R packages you used
- Please acknowledge and cite ALPINE in your published works: [citing ALPINE](https://www.colorado.edu/rc/resources/citations)

## Extra stuff 

**knitr and beautiful output**

you can create beautiful documents with R that are self-contained reports of your analysis.

- Start a new document in Rstudio. Instead of initiating an .R document, initiate an .Rmd document (R markdown).
- Example Rmarkdown code:
  - [https://gist.github.com/jeromyanglim/2716336](https://gist.github.com/jeromyanglim/2716336)
  - [https://rmarkdown.rstudio.com/gallery.html](https://rmarkdown.rstudio.com/gallery.html)
- [knitr in a knutshell](https://kbroman.org/knitr_knutshell/pages/Rmarkdown.html)
- The .Rmd file generates the .html report (.pdf) reports are also possible.
  - [R Markdown cheat sheet](https://rmarkdown.rstudio.com/lesson-15.HTML)
  - [https://rmarkdown.rstudio.com/lesson-1.html](https://rmarkdown.rstudio.com/lesson-1.html)

**Reproducible research**

Creating beautiful reports is part of the Reproducible research approach.

- [Reproducible research guide](https://geanders.github.io/RProgrammingForResearch/reproducible-research-1.html)

## Recommended future training series

- If you are going to continue to learn R, I highly recommend the Hadley Wickham R packages that make up **tidyverse** especially the **dplyr** package. These packages make coding in R so much more relaxing and enjoyable. [tidyverse](https://tidyverse.org/)
- You have access to DataCamp until the end of January. There are more R learning tools there. If you join the Bioinformatics club, you can continue to have access to Datacamp for as long as they let us.
- [Cookies and Coding (R series)](https://libguides.colostate.edu/coding-cookies)
- [Check here for next semester's ALPINE training (installation, parallelization, etc)](https://www.colorado.edu/rc/events)
- [ALPINE past training materials](https://github.com/ResearchComputing)

## Final Advice

If something isn't working, don't get bogged down, just e-mail someone:
- coding buddies, collaborators
- [Bioinformatics Club](https://ramlink.campuslabs.com/engage/organization/bioinformatics)
- rc-help@colorado.edu
- SRA toolkit people
- NCBI GEO people
- UCSC Genome people

Continue on to [DESeq2 slides](https://github.com/jesshill/CSU-2025FA-DSCI-512-001_RNA-Sequencing_Data_Analysis/blob/main/Modules/Week_4/4_3_241203_deseq2_slides.pdf)
