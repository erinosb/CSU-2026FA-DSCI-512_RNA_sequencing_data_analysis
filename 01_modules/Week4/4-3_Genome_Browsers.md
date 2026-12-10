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



# Genome Browsers

Genome browsers are software that allow you to display RNA-seq or other genomics data. There are many genome browsers available to you to use.

A commonly used one is **UCSC Genome browser**, a website. Sadly, UCSC Genome browser doesn't have all genomes available. Using UCSC Genome browser requires a **public-facing, HTTP-viewable file space**. There are a few options for this, which include:
- [Galaxy](https://usegalaxy.org/): Maximum size limit is 50 GB (uncompressed). 250 GB of storage is available per Galaxy account. 
- [CyVerse Discovery Environment](https://de.cyverse.org/): 5 GB of space for free, but can be relatively slow to display. Offers a paid subscription service to expand space.
- [Github](https://github.com/): files limited to 100MB, but very fast.
- [Figshare](https://figshare.com/): not limited and fast, but every file needs to be uploaded individually and cannot be changed. Optimal for very stable links, e.g. in publications.
- [DropBox](https://www.dropbox.com/): 2 GB free on their BasicFree plan. Many other paid dropbox plans are available with much more space.

If you or your lab is interested in setting up something specific for your lab, you should contact your IT folks (i.e., CNS-IT for the College of Natural Sciences).

Another option is **IGV - Integrative Genomics Viewer**. IGV comes in a web app form and a downloadable form. The downloadable form has more customization options. We will walk through the web app form of IGV to give you a sense of how to use the software.

[IGV](https://igv.org/)

## Visualizing data using the IGV Web App

### Prepping .bw files for upload

- Merge the .bw files togehter using the instructions and script provided [here](https://github.com/jesshill/CSU-2025FA-DSCI-512-001_RNA-Sequencing_Data_Analysis/blob/main/Data/merge_bw_script.md)
  - You will have to install 2 more tools for this script to run! 
- Now download your replicate merged .bw files.
- Place the merged files in an http-viewable location (i.e., [Galaxy server](https://usegalaxy.org/))

### Exercise 

**Obtain the data** 

- Download this compressed directory of merged bigwig files and our original .gtf file: 
- Uncompress by double-clicking.

**Go to IVG-Web** 

- Navigate to [IGV App](https://igv.org/app/)
- The human genome is loaded by default. To switch to *C. elegans*, let's go to the **Genome** menu tab.
- Typically, would recommend selecting **Local file** and having you upload the exact fasta file and .gtf file that you used for your RNA-seq analysis. In the interest of time and because we downloaded everything from UCSC, we can do select **UCSC GenArk**...

<p align="center">
<img width="700" alt="igv screenshot" src="https://github.com/jesshill/CSU-2025FA-DSCI-512-001_RNA-Sequencing_Data_Analysis/blob/main/Images/IGV-screenshot.png">
</p>

- Search for “elegans” and pick the one for “roundworm”.

**Upload your tracks** 

- To add new tracks, go to **Tracks** and **Local File**...
  - Select ALL your files:
    - all the _merged.bw files
    - the .gtf file

**Customize the look and feel** 

- **Group Autoscale**
- The most important thing is to link your tracks so they scale their y-axes together. This allows you to compare their heights. If you don't do this, the default is to set the “tallest” point in the field of view to the max height.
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

## Bonus Take-Home Content 

### Visualizing data using UCSC Genome Browser

Info can be found here: [UCSC Genome Browser User's Guide](https://genome.ucsc.edu/goldenpath/help/hgTracksHelp.html)

### Visualizing data using IGV

IGV (Integrated Genome Viewer) is a stand-alone, downloadable program you can use to browse your RNA-seq generated genomics files.

[https://igv.org/doc/desktop/](https://igv.org/doc/desktop/)

#### Prepping .bw files for upload 

As part of the `RNAseq_analyzer.sh` pipeline, there are steps to convert .sam files to sorted .bam files and to generate .bam index files.

- **file.sam –> file.bam** This compresses the .sam file into a binary file
- **file.bam –> file_sort.bam** This sorts the .bam file by chromosome location
- **file_sort.bam.bai** This makes a simple indexing reference file for the sorted .bam file
- **file.bam –> file.bw** This creates a bigwig file

These files can be downloaded from your location on ALPINE (direct download, rsync, or cyberduck). They can then be opened with IGV.

### IGV Exercise

- From the drop-down menu, select `C. elegans (ce11)`
- Download `EG01_sort.bam` and `EGO01_sort.bam.bai`. You can do this by navigating to these files in the file structure, **right-clicking** on them, and selecting **Download**.
- In IGV: From **File**, select **Load from File**
- Within elect your **EGO01_sort.bam** file, making sure that the file **EGO01_sort.bam.bai** is located in the same directory.
- Repeat the process for one or two other samples.

**A cautionary note about .bam files and scaling**

You can not compare the heights of any genome browser plots until you have normalized their heights. This is because the height of each plot is proportional to the number of fragments that were sequenced overall. Until you normalize, .bam files from samples that were sequenced to 50 million reads will look twice as tall as those sequenced to 25 million reads.

**To normalize the samples:**

- Go to **View**
- Go to **Preferences**
- Go to **Tracks**
- Go to **Normalize Coverage Data**
- Click on **Normalize Coverage Data**
- Navigate to the **SAVE** box that is typically not visible at the bottom of the window.
- Click **SAVE**

**To remove autoscaling**

- Right click on the header for the track called **sample01_sort.bam Coverage**
- Unclick **autoscale**
- Click on **Set Data Range...**
- Select the desired height

**Exercise**

- Play around with the browser.
- Check out cool genes: gst-7, nex-1,
- Read about interesting genes you find.

