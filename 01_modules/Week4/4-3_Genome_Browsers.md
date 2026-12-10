<p align="center">
<img width="90%" alt="icons" src="../../05_images/headers_dna.png">
</p>


# Thursday, December 10, 2026

  * Come to Study Session - Friday 9am - 10am, AZ E210
  * If you need to make up any quizzes, come to Study Session or e-mail or Teams Chat me to coordinate
  * Final Exam Project is due Tuesday December 15, 2026 - midnight
  * Please have your _counts.txt file complete by Sunday December 13 evening at the latest
  * Maintenance for ALPINE will start Monday December 14 - Tuesday December 15


> [!IMPORTANT]
> Complete your ALPINE work before the shut down on Monday

> [!NOTE]
> What if nothing works? Please get in touch with me if you are struggling with your RNA-seq data processing on ALPINE. You can often still do Questions 1, 2, and 5. To complete Questions 3 & 4, contact me and I will send you a new `counts.txt` file to use. 

## Learning objectives for today

  * Please see the prior DESeq2 learning objectives 
  *Know how to read and interpret these plots: 
    * [Distance matrix plot](https://en.wikipedia.org/wiki/Distance_matrix)
    * [PCA Plot](https://en.wikipedia.org/wiki/Principal_component_analysis)
    * [MA-plot](https://en.wikipedia.org/wiki/MA_plot)
    * [Volcano plot](https://en.wikipedia.org/wiki/Volcano_plot_(statistics))
    * [Heatmaps and hierarchical clustering](http://www.opiniomics.org/you-probably-dont-understand-heatmaps/)
 * Learning objectives for IGV - there is no expectation to learn this. It is all additional content

----

# Genome Browsers

Genome browsers are software that allow you to display RNA-seq or other genomics data on a scroll-able, sortable app or web browser.

<p align="center">
<img width="70%" alt="igv_screenshot" src="../../05_images/IGV_screenshot.png">
</p>

*Data from the entire genome is accessible*

> [!TIP]
> Best Practice. Get in the habit of looking at key genes individually on the genome browser. This will give you an intuitive feel for your results. 

There are many genome browsers available:

**IGV - Integrative Genomics Viewer**. 

    * [IGV Web format](https://igv.org/app/)
    * [IGV Desktop Application](https://igv.org/)
    * Supported by NIH and NCI and other Cancer Initiatives
    * Free to use
    * Please cite

**UCSC Genome browser**

  * [UCSC Genome Browser](https://genome.ucsc.edu/)
  * Website at University of California, Santa Cruz
  * Nice, slick, well supported
  * Not all genomes available
  * Requires you place your files on your own public-facing, http site. You will need IT help to start this

**Golden Helix**

  * [Golden Helix](https://www.goldenhelix.com/platform/genomebrowse)
  * Relatively new. Free and paid versions

**Galaxy** and **CLC Genomics Workbench** also have browsers available as part of these for-purchase software packages.

----

# Visualizing data using the IGV Web App

## Prepping .bw files for upload

- Merge the .bw files together to combine replicates into a single file. [Merge bw instructions](./4-4_bonus_merge_bw.md)
- For today, I will provide these files for you.

## Exercise 

**Obtain the data** 

- Download this compressed directory of merged bigwig files, our original genome sequence, and the .gtf file we used:
- [IGV demo](https://www.dropbox.com/scl/fi/jcesc62iegs5pypyd1b4z/igv_demo.tgz?rlkey=o2m59f9m98i1h2e15ore4pg0z&st=1jp7rc96&dl=0)
  - Click on the link
  - Download with the down area
  - Skip sign up and go to download only

**Go to IVG-Web** 

- Navigate to [IGV App](https://igv.org/app/)
- The human genome is loaded by default. To switch to *C. elegans*, let's go to the **Genome** menu tab.
- Select **Local file**, navigate to your IGV-demo directory, select the genome sequence file `GCF_000002985.6_WBcel235_genomic.fna`

<p align="center">
<img width="40%" alt="igv load" src="../../05_images/IGV_1.png">
</p>

**Upload your annotation track** 

- To add new tracks, go to **Tracks** and **Local File**...
  - Select the .gtf file

**Customize the look and feel**

1. Demonstrate clicking on a given chromosome 
2. Demonstrate searching for a given gene
3. Demonstrate "collapsing" the annotation using **Gear/Settings** --> **Collapse**

<p align="center">
<img width="70%" alt="igv load" src="../../05_images/igv_areas.png">
</p>

**Upload the .bw sample tracks**

- To add new tracks, go to **Tracks** and **Local File**...
  - Select all your _merged.bw files

**Customize the look and feel** 

- **Group Autoscale**
- The most important thing is to link your tracks so they scale their y-axes together. This allows you to compare their heights. If you don't do this, the default is to set the “tallest” point in each track of the given field of view to the max height.
- Click on **Select Tracks**. It's a button on the top right.
- Click on all square boxes to the left of each .bw track
- Click on the gear icon (settings icon) to the right of ANY one of the .bw tracks.
- Click on **Group Autoscale**
- Unselect **Select Tracks**

<p align="center">
<img width="700" alt="igv screenshot 2" src="https://github.com/jesshill/CSU-2025FA-DSCI-512-001_RNA-Sequencing_Data_Analysis/blob/main/Images/IGV-screenshot2.png">
</p>

**Change the colors**

- Click on **Select Tracks**
- Click on all square boxes to the left of all the **B. Subtilis** samples
- Click on the gear icon (settings icon) to the right of any *B. Subtilis* sample.
- Click on **Set track color**.
- A color box will pop up but sometimes it is lower down and you'll need to scroll down to find it.
- Pick a color.
- Unselect **Select Tracks**

**Change the order**

- If you hover over the “tab” or “flap” looking icon to the right of any track, it will turn a darker grey
- Drag and drop this tab to move the track up or down.
- Arrange your tracks how you prefer

<p align="center">
<img width="700" alt="igv screenshot 3" src="https://github.com/jesshill/CSU-2025FA-DSCI-512-001_RNA-Sequencing_Data_Analysis/blob/main/Images/IGV-screenshot3.png">
</p>

**Navigate the browser**

- Check out cool genes
- In the box that contains the chromosome name and coordinates, you can type in elements you want to search for.
- Try typing in: cpr-4, clec-47, zip-10, swt-6, asp-6
- Zoom in or out using the - to + scale on the far top right
- Scootch the browser using drag and drop behavior

<p align="center">
<img width="700" alt="igv screenshot 4" src="https://github.com/jesshill/CSU-2025FA-DSCI-512-001_RNA-Sequencing_Data_Analysis/blob/main/Images/IGV-screenshot4.png">
</p>

**Try downloading an image file:**

- Click on **Save Image**
- Save a picture (.png) or vector (.svg) file.

----

# Additional Resources

## Loading .bam files

You can also load .bam files to the genome browser and this can also be interesting.

**Upload the .bw sample tracks**

- To add new tracks, go to **Tracks** and **Local File**...
  - Select **file_sort.bam** and its matched **file_sort.bam.bai** 

> [!WARNING]
> .bam files can't easily be scaled so avoid using their heights for expression comparison. Instead, you can use these file types to investigate exon-exon junctions, sequence direction, and mutations.

<p align="center">
<img width="70%" alt="igv bam" src="../../05_images/IGV_bam.png">
</p>
