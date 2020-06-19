**How to generate a bulk export "Bag" to download all data for a single record**

A BAG export is available on every Detail page on [www.gudmap.org](https://www.gudmap.org) or [www.rebuildingakidney.org](https://www.rebuildingakidney.org).

This page describes how to export all data files from a Detail page either to your local computer or a remote server.

If you have not already, **start on this page first: [Export Process and Prerequisites](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Export-Process-and-Prerequisites).**

# 1. Authenticate with DERIVA Auth

Open the DERIVA Auth application:

* Windows or Mac: Go to the applications folder, open the "DERIVA Client Tools" folder and double-click the icon for "DERIVA Authentication Agent".
* Linux: Run `deriva-auth`.

The first time you log in, you'll see a mostly-empty window:

<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/login_deriva_auth_2.png" alt="deriva login page" width="800"/>

In the "Server:" field, type in `www.gudmap.org` or `www.rebuildingakidney.org` and click _Enter_ or click the _Add_ button.

You should now see the following screen:

<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/blank-auth.png" alt="deriva login page" width="800"/>

Log in with the credentials you chose when you joined the [`kidney-writers` group](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Accessing-GUDMAP-and-RBK-Resources).

After logging in, you'll see an "Authentication Successful" message.

# 2. Export the BDBAG

To create the initial "BDBAG", go to the Detail page with the data you want, click the *Export* link towards the upper right part of the screen and choose *BDBAG (All)*.

We'll use this study as an example: [https://www.gudmap.org/chaise/record/#2/RNASeq:Study/RID=16-WW2M](https://www.gudmap.org/chaise/record/#2/RNASeq:Study/RID=16-WW2M)

<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/export_bdbag_2.png" alt="export bdbag" width="600"/>

A progress window appears saying that the BDBAG is being created.

<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/export_progress_bar_2.png" alt="export progress" width="600" />

Then a ZIP file downloads to your local environment (for example, your "Downloads" directory) with the metadata files describing the data (including appropriate MD5 checksums). e.g. Study_16-WW2M.zip. This will *not* include the data files.

**Make a note of the path to this file** - it will be the argument for the `bdbag` command you are about to run in the next step.

## Contents of a Bag

If you unzip the file, you will see a list of BDBAG manifest files and folders. The "data" folder contains the exported metadata in the CSV format relevant to the record of your interest, e.g. Study.csv, Experiment.csv, etc.

The actual asset files are listed in the BDBAG manifest and may be downloaded using `bdbag` commands as shown in the next step.

<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/export_unzipped_2.png" alt="export file unzipped" width="800"/>

# 3. Export the data files

The following describe two methods of exporting the data files: to your local computer and to a remote server.

## 3.1 Download files to your local computer

**If you used a Window/Mac installer to install DERIVA Client**, go to the "DERIVA Client Tools" folder on your computer and open "DERIVA Command Line Applications". This will display a special Terminal window to run your BDBag commands.

Run the following command to export (i.e., materialize) the data and download them to the current directory:

```
bdbag download\path\Study_16-WW2M.zip --materialize
```

This program outputs messages as it extracts the bag, looks up the remote addresses of the data files and fetches each file. This program also automatically performs **full validation** of the files after they have been fetched.

The downloaded files are located in the folder "./data/asset/" relevant to the current directory.

You can refine the download options further with the following options.

### To download only files with a particular file extension (e.g. .fastq.gz)...

```
bdbag --resolve-fetch all --fetch-filter filename$*fastq.gz download\path\Study_16-WW2M.zip
```

### To download only the missing files with a particular file extensions (e.g. fastq.gz)...

```
bdbag --resolve-fetch missing --fetch-filter filename$*fastq.gz "download\path\Study_16-WW2M"
```

You would use the option `--resolve-fetch missing` if your download quit before retrieving all of the files.

### To filter and download only files below a specific size...

```
bdbag --resolve-fetch all --fetch-filter "length<=n" "download\path\Study_16-WW2M"
```
where *n* is the size limit in kilobytes. For example, if you only wanted to download files smaller than 500 MB, the above command would be:

```
bdbag --resolve-fetch all --fetch-filter "length<=500000" "download\path\Study_16-WW2M"
```

You may find the complete list of command line options here:

https://github.com/fair-research/bdbag/blob/master/doc/cli.md#bdbag-command-line-interface-cli

## 3.2 Download data files on a remote cluster/server

If you want to export data files to a remote cluster or server, you will still need read the [process and requirements page here] and download the DERIVA Client Tools locally.

A Python 3.5.4 or greater system installation is required to use the client tools. The latest stable version of Python is recommended.

1. On the remote cluster/server, install bdbag using the following command:
```
pip install bdbag
```

2. On your local computer, log in using DERIVA Authentication Agent (as described in section 3.1).

3. Under the local folder `/home/username/.bdbag`, find the "deriva-cookies.txt" file and copy from your local computer to the remote server:

<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/deriva-cookies.png" alt="export file unzipped" width="800"/>

4. Copy the downloaded and unzipped Bag folder (e.g. "Study_16-WW2M") to the remote server.

5. SSH to the remote server and run the bdbag commands from Section 3.1


# Troubleshooting

## If you used DERIVA Auth but are still getting an error that you are not allowed to download data…

Make sure that you logged in to the right server! This is more possible if you are using this procedure on different websites - you want to make sure that you are logging in to the correct website. Make sure to double-check the content of the "Server" field in DERIVA Auth.

## If your bag export failed…

BDBag keeps track of what files were exported. If the transfer is interrupted, it will re-try several times.

If the transfer completely stops, you can rerun the same command with the option `--missing` and it will only get the appropriately missing files.

## If you want to verify you received all of the files in the bag...

Re-run your BDBag command with `--validate full` at the end to confirm the data integrity.
