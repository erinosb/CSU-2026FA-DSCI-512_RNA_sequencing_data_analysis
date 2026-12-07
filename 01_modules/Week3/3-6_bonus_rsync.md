# Syncing using rsync

Scratch space on ALPINE is deleted every 90 days. If you would like to avoid this, please work in your project space (250 GB limit) or request petabyte storage space (for a fee).

To avoid having your projects disappear in a poof with no warning, it is important to save your work locally.

There are many strategies to do this. We will discuss one strategy. Consult with your lab and/or the ALPINE help people for advice on what would be best for your projects!

1. Write a shell script in a local directory on your computer.
2. Run the shell script anytime you are working on ALPINE. You can run the script in the morning and at night.
3. The script will use rsync. Rsync is a powerful utility for synchronizing and backing up lots of data in complex ways.

**rsync usage:**

The `rsync` utility can be used to synchronize files and directories across two locations. This can often lead to efficiencies in repeat-transfer scenarios, as `rsync` only copies files that are different between the source and target locations (and can even transfer partial files when only part of a file has changed). This can be very useful in reducing the amount of copies you may perform when synchronizing two datasets.

```
rsync -auvz -e 'ssh -p 22' <source> <target> 
rsync -auvz -e 'ssh -p 22' <source> .
```

This command will make a copy of all the data in <source> to <target>.  <source> and <target> can be different locations on the same computer or locations on remote computers (servers, cloud locations, supercomputers, etc).

Let's break it down...

```
rsync   this is the command
-a      archive option. this is a shortcut for many options all bundled into
        one.
        It basically allows you to sync things within directories 
        (recursively) and preserves lots of information about the date of last 
        modification, permissions, etc.
-u      update option. Only move files that have changed since the last rsync.
-v               verbose option. This makes rsync spit out a lot of commentary 
                 on what it is doing.
-z               compress option. This compresses the data during transit.
-e 'ssh -p 22'   This specifies that you want to connect to the remotes server 
                 using secure shell.
<source>         source. This is the summit source directory. In the form: eID\@colostate.edu@login.rc.colorado.edu:/scratch/alpine/location
<target>         This is your local space. I just use a dot. 
                         
Other helpful options:
-n               dry run option. When you add -n, nothing actually is moved or 
                 copied, but it is just a test.
--exclude <filesOrDirs>  an option that allows you to ignore syncing certain files. 
                         This can be useful if there is a giant input folder where 
                         you often unzip and re-zip files.
```

Here is an example script called `rsync_alpine.sh`

```
#!/bin/bash
 
#Pull work from alpine to the local directory
rsync -auvz -e 'ssh -p 22' jesshill\@colostate.edu@login.rc.colorado.edu:/scratch/alpine/jesshill@colostate.edu/DSCI512_RNAseq .
```

- To use it, don't forget to replace my eID with yours!
- When prompted for the password, don't forget to type: password,push

**!!! Exercise:** Make a shell script on your local computer inside the directory where you want to copy/backup your `/scratch/alpine` files.

**!!! Common pitfalls:** 
- Be aware that `directory` and `directory/` with a trailing slash will have different behaviors in rsync. `directory` will move the whole directory. `directory/` with the trailing slash will move only the contents of directory.
- This may be tricker for PC people than for Mac people.
- Match the shebang line to your own configuration by looking up `$ which bash`.

Additional examples: 
```
# Synchronizing from a local workstation to Research Computing
rsync -r <path-to-directory> <username>@dtn.rc.colorado.edu:<target-path>  
```
```
# Synchronizing from Research Computing to a local workstation
rsync -r <username>@dtn.rc.colorado.edu:<path-to-directory> <target-path>  
```

### Moving files using the web-based application Globus

Globus file transfers are typically initiated through an interactive web application (command-line access to Globus is also available). Globus addresses deficiencies in traditional file-transfer mechanisms by automating large data transfers, resuming failed transfers, distributing large transfers across multiple servers, and brokering direct transfers between remote computing centers. Globus performs an MD5-Checksum for transfer verification.

Globus can be used on macOS, Linux, and Windows OS and is CU Boulder Research Computing's **recommended way of transferring data**. 

### Moving files using an sftp (secure file transfer protocol) client

There is FTP and sFTP, whats the difference? The main difference is security! SFTP clients use an encrypted SSH connection to transfer files securely, while FTP (File Transfer Protocol) clients send data, including usernames and passwords, in plain text. This means SFTP is suitable for sensitive data, while FTP is insecure and should be avoided for any confidential information.

To move files to and from ALPINE, you can use an sFTP client like Cyberduck or Filezilla. Both are free (though there is a paid version of Cyberduck, the free works just fine) multi-platform (macOS, windows, linux) clients. 

They are interactive sFTP clients to transfer and edit files on remote servers. 

**Filezilla example**
1. Fill in the hostname, username, and password fields at the top of the application window.
  - Data Transfer Node
    - Host: sftp://dtn.rc.colorado.edu
    - Username: your-rc-username (i.e. jesshill@colostate.edu)
    - Password: your-rc-password,push
2. Press Enter. Accept your Duo 2-Factor notification. If the connection succeeds you will see your CURC filesystem on the “Remote Site” tab.
3. Navigate to the file you would like to transfer in either your local filesystem or your CURC filesystem. Right click the file and click “Upload” or “Download”.

**Cyberduck example**

Cyberduck is available on MacOS and PC. The Cyberduck in the Apple Store costs money, and we don't recommend it. Just obtain the free version from the cyberduck website.

1. Open Cyberduck
2. Click on the **open connection** icon (looks like a world with a plus sign)
3. Fill out the infomration to connect you to ALPINE
    - Connect Using: SFTP
    - Connect to: login.rc.colorado.edu
    - Login: Your full eID@colostate.edu e-mail
    - Password: Try using password,push
    - Port: 22
4. You will be prompted by DUO to authenticate
5. Navigate to the desired folder by clicking the 'Go' menu
6. Select 'Go to folder'
7. Type in the folder destination where you want to upload or download a file (For example: /scratch/alpine/tstark@colostate.edu)
8. Move files
    - From your local computer to ALPINE, just drag and drop them into the destination folders.
    - From ALPINE to your local computer, just select the files, right-click, and select “Download To…”

**TIP:** For mac users, if Cyberduck isnt working, try removing your Cyberduck password from your mac keychain. 

### Secure Copy utility - scp

Can send and fetch data to and from a remote server. 

```
Usage: 
$ scp <sourcefile> <target>  
$ scp <http://address/to/file/file.txt> <.> # downloads files 
$ scp <localfile> <<http://address/to/file/file.txt>  # uploads files 
```

In the following examples, replace `<path-to-file>` with the path of the file you wish to copy, `<username>` with your Research Computing username, and `<target-path>` with the full path to the directory you would like to send the file to.

```
# Copying files from a local workstation to Research Computing
scp <path-to-file> <username>@dtn.rc.colorado.edu:<target-path>   
```
```
# Copying files from Research Computing to a local workstation
scp <username>@dtn.rc.colorado.edu:<path-to-file> <target-path>    
```

### Reference information 

See CURCs [read the docs](https://curc.readthedocs.io/en/latest/compute/data-transfer.html) for more information and examples of usage for different clients! 

---

</details>

## 4. Unzip on your local computer

To decompress the tarball once you obtain it...

```
$ tar -zxvf PROJ01.tar.gz
```

-x means “expand”