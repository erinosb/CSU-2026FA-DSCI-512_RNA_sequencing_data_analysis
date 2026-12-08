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
- Know how to read and interpret these plots: 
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

We will use the following slide presentation to explain DESeq2 concepts:

  * [DESeq2 slides](./4-2_DESeq2.pdf)

---

## DESeq2 Exercises

We will use **DESeq2**, an **R package**, that we will run in **RStudio**.

For this, we will do everything on your local computer. You won't need to log into ALPINE.

**Start a project on your laptop**

- Navigate to a directory on your local laptop/desktop using your Finder (Mac) or Explorer (PC)
- Start a DESeq2 project
- Give the project directory a name like `DSCI512_DESeq2`

**Obtain input files**

- Your metadata file: `metadata_gomezOrte.txt`
- Your merged counts.txt file: `2026-<mo>-<da>_merged_counts.txt`
- Move these files to `DSCI512_DESeq2`

> [!NOTE]
> if you DON'T have your own counts file, you can “borrow” an old one from the data directory

- Click [here](../../03_data/)
- To download, navigate to the desired file (counts.txt file and metadata file)
- Hover over the down arrow on the right. It should say **Download raw file**
- Download the file to your `DSCI512_DESeq2` folder

**Download the script**

- Same directory as above

explore the files you have acquired. 

---

## RStudio

- Open the script file in Rstudio
- We will switch over to the DESeq2 script file now.

---- 

## Tips and Tricks - Hacking the code for your exam project

- You may need to change your working directory. There is information on this in the DESeq2 document
- You will need to "hack" parts of this code to work on your Exam Project. Please make sure you re-label plots axes
- The following 3 sections are particularly important to get right when hacking your code:

**DESeq2 Experimental Design**

<p align="center">
<img width="70%" alt="icons" src="../../05_images/DESeq2_screenshot1.png">
</p>

**Factor Levels**

The order of the factor levels will determine which comparisons are performed. You may need to play around with this

<p align="center">
<img width="70%" alt="icons" src="../../05_images/DESeq2_screenshot2.png">
</p>

**Results**

Specify the contrast you want to compare. You may need to ensure that the factor levels were set properly for the comparison you want. You may need to experiment. 

<p align="center">
<img width="70%" alt="icons" src="../../05_images/DESeq2_screenshot3.png">
</p>

----

## Knitr

Press the **Knit** icon (yarn and needles) in the top of the script window to create an output .html file.

<p align="center">
<img width="70%" alt="icons" src="../../05_images/DESeq2_screenshot4.png">
</p>

An example of this file is located here [html_output_example](../../03_data/261207_DESQ2_GomezOrte.html). Download as raw and double click to open it in a **Chrome** browser.


You can create beautiful documents with R that are self-contained reports of your analysis.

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

----


Continue on to [DESeq2 slides](./4-2_DESeq2.pdf)

Continue on to [Genome Browsers](./4-3_Genome_Browsers.md)
