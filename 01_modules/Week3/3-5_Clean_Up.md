<p align="center">
<img width="90%" alt="icons" src="../../05_images/headers_clean.png">
</p>

# Cleaning up an RNA-seq project on ALPINE

> [!WARNING]
> Scratch space should be used for all compute jobs run on Alpine. This high-performance scratch directory is not backed up, and is not appropriate for long-term storage. **Data will be purged 90 days after their initial creation. Data may be lost at any time due to system needs.**

We want to save our results **locally**: 
1. Run the Clean Up program
2. create a tarball out of the whole project
3. Download your tarball to a local computer
4. Unzip on your local computer

ALPINE maintenance days are on **Wednesdays!**
- Sign up for maintenance notifications

----

## Follow the instructions to Clean Up the Project

[RNAsqueak](https://github.com/erinosb/RNAsqueak)

Copied from there:
## 9. Clean up the project

I included a script that automates the process of compressing files and deleting temp files. This is located in the same directory you cloned from github. This script runs like so...

<p align="center">
<img width="65%" alt="RNAsqueak cleanup" src="../../05_images/RNAsqueak_cleanup.png">
</p>

 - Modify the “Modify this Section” part of of `cleanup_RNAsqueak.sh`
 - Optional: Toggle on the line to compress .fastq files (Lines 71 & 76) of `cleanup_RNAsqueak.sh`

> [!WARNING]
> There is a bug in Line76 that needs to be fixed. Add a `/`s

 - Modify the execute_pipeline.sbatch script to 1) comment out the line that runs the RNAseq_analyzer script, 2) remove the commenting from the line that runs the cleanup script, and 3) add the metadata path to ~Line26
 - It should now look like this:
   
```bash
######################################################
## Execute the RNA-seq_pipeline to run the pipeline ##
######################################################

# Execute this script to analyze samples in your metadata file
#bash analyze_RNAsqueak.sh $SLURM_NTASKS $line 


#############################
# Optional Clean Up Script  #
#############################

## Execute the cleanup script to zip .fastq files and delete extra files
bash cleanup_RNAsqueak.sh $line 

```

Again, run with:

```
$ sbatch --array=0-17 execute_pipeline.sbatch
```

----

## Create a tarball out of the whole project

We can compress your PROJ01_GomezOrte directory into a single file...

**Usage**

```
tar -zcvf <compressed-file-name> <path/to/directory/you/want/to/compress>
```

```
# Options:

 -z use gzip
 -c compress
 -v verbose (print stuff out)
 -f file name is supplied
```

Compress using the following examples to guide you:

```bash
pwd        # make sure you are in DSCI512
ls         # make sure you can see PROJ01_GomezOrte
tar -zcvf PROJ01_GomezOrte.tgz PROJ01_GomezOrte
```

---

## Download your tarball to a local computer

**Option 1**

Right click to download

**Option 2: rsync**

However, if download is disrupted, you'll need to start again.

`rsync` can pick up downloads if they are disrupted. Saves you time. You can build your own sync script and do your syncs periodically and automatically.

Basically:
- Open a terminal on your local computer
  - Mac: terminal
  - PC: putty

`rsync` code will look something like this...

```bash
rsync -auvz -e 'ssh -p 22' <eIDhere>\@colostate.edu@login.rc.colorado.edu:/scratch/alpine/<eIDhere>@colostate.edu/DSCI512/PROJ01_GomezOrte.tgz .
```

> [!TIP] 
> To use it, don't forget to replace <eIDhere> with yours!

> [!TIP]
> Don't forget the final period

> [!TIP]
> When prompted for the password, don't forget to type: password,push

For example: your password, then a comma, then the word push. No spaces. You'll have to say accept on your DUO app on your phone for it to continue

> [!WARNING]
> Be aware that directory and directory/ with a trailing slash will have different behaviors in rsync. directory will move the whole directory. directory/ with the trailing slash will move only the contents of directory.

**Options 3, 4, & 5**

  * [Globus](https://vprservicedesk.freshservice.com/support/solutions/articles/19000108710)
    * Contact your college IT group if you need help with set up
  * [Filezilla](https://filezilla-project.org/) - PC, Mac, Linux versions
  * [Cyberduck](https://cyberduck.io/) - PC, Mac, Linux versions

---

## Unzip on your local computer

To decompress the tarball once you obtain it...

  - double click 
  - OR
  - unzip with tar

```bash
tar -zxvf PROJ01_GomezOrte.tgz
```

-x means “expand”

Continue on to [Bonus Content - rsync](3-6_bonus_rsync.md)
