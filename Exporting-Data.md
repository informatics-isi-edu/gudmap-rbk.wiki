
**On this page:**
* [1. Export options](#1-export-options)
* [2. Export the BDBAG](#2-export-the-bdbag)
  * [2.1 What is a BDBAG?](#21-what-is-a-bdbag)
  * [2.2 Create the BDBAG](#22-create-the-bdbag)
  * [2.3 Contents of a BDBAG](#23-contents-of-a-bdbag)
* [3. Download the data files](#3-download-the-data-files)
  * [3.1 Join the `kidney-writers` Globus group](#31-join-the-kidney-writers-globus-group)
  * [3.2 Download and install DERIVA Client](#32-download-and-install-deriva-client)
  * [3.3 Authenticate with DERIVA Auth](#33-authenticate-with-deriva-auth)
  * [3.4 Download the data files](#34-download-the-data-files)
    * [3.4.1 Download to your local computer](#341-download-to-your-local-computer)
    * [3.4.2 Download to a remote cluster/server](#342-download-to-a-remote-clusterserver)
* [4. Troubleshooting](#4-troubleshooting)
  * [4.1 If you used DERIVA Auth but are still getting an error that you are not allowed to download data](#41-if-you-used-deriva-auth-but-are-still-getting-an-error-that-you-are-not-allowed-to-download-data)
  * [4.2 If your BDBAG export failed](#42-if-your-bdbag-export-failed)
  * [4.3 If you want to verify you received all of the files in the BDBAG](#43-if-you-want-to-verify-you-received-all-of-the-files-in-the-bdbag)

## 1. Export Options

Available data files displayed on a page may be downloaded individually by clicking the link (indicated by the download icon): 
  <br />
  <br />
<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/download-link.png" alt="export button" width="750"/>
  <br />
  <br />
The "Export" button offers many more options:
  <br />
  <br />
<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/export-button-new.png" alt="export button" width="750"/>
  <br />
  <br />

* **search results (csv)**: Available on every search or detail page, this option downloads a CSV file of the metadata displayed for the search results or detail page. For search results, it will include metadata for all of the results, not just those visible on the current page.
* **BAG/BDBAG/BDBAG (All)/BDBAG (metadata and all files)**: Available on all detail pages, clicking this options downloads a file with metadata and information about the files that are used with our tool (see below) to export the files to your desired location (locally or on a remote server). This is recommended for many files or very large files.
* **GEO Excel**: Available on Study detail pages only (under Sequencing and Metabolomics links). Exports an Excel spreadsheet with metadata suitable for uploading to GEO.
* **GEO BDBAG (GEO excel and sequencing files)**: Available on Study detail pages only (under Sequencing and Metabolomics links). Exports an Excel spreadsheet with metadata and BDBAG (to be used with our tool, see below) suitable for uploading to GEO.

**To use the "BDBAG" or "GEO BDBAG" option, follow the instructions on the rest of the page.**

## 2. Export the BDBAG

### 2.1 What is a BDBAG?

**BDBAG (Big Data Bag)** is a program that allows for reliable transfer of a "bag" of digital content - in this context, a group of files that you want to export in bulk. At this time, it is available as a command-line client (we do plan to release a GUI client in the near future).

A BDBAG consists of a hierarchical directory containing the data files and other accompanying metadata files that enable and document the **secure** transfer of the BDBAG to your chosen location. This provides **verification** that you have all the files you were trying to export AND that they were not corrupted in the process.

### 2.2 Create the BDBAG

To create the initial "BDBAG", go to the detail page with the data you want, click the *Export* button towards the upper right part of the screen and choose *BDBAG*.

We'll use this study as an example: [https://www.gudmap.org/chaise/record/#2/RNASeq:Study/RID=16-WW2M](https://www.gudmap.org/chaise/record/#2/RNASeq:Study/RID=16-WW2M)
  <br/>
  <br/>
<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/export_bdbag_2.png" alt="export bdbag" width="750"/>
  <br/>
  <br/>
A progress window appears saying that the BDBAG is being created.
  <br/>
  <br/>
<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/export_progress_bar_2.png" alt="export progress" width="750" />
  <br/>
  <br/>
Then a ZIP file downloads to your local environment with the metadata files describing the data (including appropriate MD5 checksums), e.g. `Study_16-WW2M.zip`. This will *not* include the actual data files themselves.

**Make a note of the path to this file** - it will be used in the `bdbag` command to fetch the files.

### 2.3 Contents of a BDBAG

If you unzip the file, you will see a list of BDBAG manifest files and folders. The "data" folder contains the exported metadata in the CSV format relevant to the record of your interest, e.g. Study.csv, Experiment.csv, etc.

The actual asset files are listed in the BDBAG manifest and may be downloaded using `bdbag` commands as shown in the next step.
  <br/>
  <br/>
<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/export_unzipped_2.png" alt="export file unzipped" width="750"/>
  <br/>
  <br/>
## 3. Download the data files

Once you are in the correct authentication group and have installed the software package, you'll be able to use the exported BDBAG to download the data files to a destination.

### 3.1 Join the `kidney-writers` Globus group

GUDMAP and RBK use Globus for authentication and authorization. If you have not already done so, please follow the instructions for [Accessing GUDMAP and RBK Resources here](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Accessing-GUDMAP-and-RBK-Resources) and request to join the `kidney-writers` group.

### 3.2 Download and install DERIVA Client

[DERIVA Client](https://github.com/informatics-isi-edu/deriva-client) is a set of software packages that includes the BDBag command line program (`bdbag`) for downloading the files and DERIVA Auth for authenticating your downloads. (Note that there are other programs within this package that are useful for data submitters, such as the upload program.)

* Windows and Mac users or those who prefer a more "turnkey" installation: installers are available [here](https://github.com/informatics-isi-edu/deriva-client-bundle/releases/latest).
* Linux users: DERIVA Client is built on Python and is available via the command `pip install deriva-client`. A Python 3.5.4 or greater system installation is required. The latest stable version of Python is recommended. Detailed installation instructions are available [here](https://github.com/informatics-isi-edu/deriva-client#deriva-client).

### 3.3 Authenticate with DERIVA Auth

Open the DERIVA Auth application:

* Windows or Mac: Go to the applications folder, open the "DERIVA Client Tools" folder and double-click the icon for "DERIVA Authentication Agent".
* Linux: Run `deriva-auth`.

The first time you log in, you'll see a mostly-empty window:
  <br/>
  <br/>
<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/login_deriva_auth_2.png" alt="deriva login page" width="750"/>
  <br/>
  <br/>
In the "Server:" field, type in `www.gudmap.org` or `www.rebuildingakidney.org` and click _Enter_ or click the _Add_ button.

You should now see the following screen:
  <br/>
  <br/>
<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/blank-auth.png" alt="deriva login page" width="750"/>
  <br/>
  <br/>
Log in with the credentials you chose when you joined the [`kidney-writers` group](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Accessing-GUDMAP-and-RBK-Resources).

After logging in, you'll see an "Authentication Successful" message:
  <br/>
  <br/>
<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/login_deriva_success.PNG" alt="deriva login page" width="750"/>
  <br/>
  <br/>

### 3.4 Download the data files

The following describe two methods of downloading the data files: to your local computer and to a remote server.

#### 3.4.1 Download to your local computer

**If you used a Window/Mac installer to install DERIVA Client**, go to the "DERIVA Client Tools" folder on your computer and open "DERIVA Command Line Applications". This will display a special Terminal window to run your BDBag commands.

Run the following command to export (i.e., materialize) the data and download them to the current directory:

```
bdbag download\path\to\Study_16-WW2M.zip --materialize
```

This program outputs messages as it extracts the bag, looks up the remote addresses of the data files and downloads each file. This program also automatically performs **full validation** of the files after they have been downloaded.

The downloaded files are located in the folder `./data/asset/` relevant to the current directory.

You may refine the download options further with the following options.

##### To download only files with a particular file extension (e.g. .fastq.gz)...

```
bdbag --resolve-fetch all --fetch-filter filename$*fastq.gz download\path\Study_16-WW2M.zip
```

##### To download only the missing files with a particular file extensions (e.g. fastq.gz)...

```
bdbag --resolve-fetch missing --fetch-filter filename$*fastq.gz "download\path\Study_16-WW2M"
```

You would use the option `--resolve-fetch missing` if your download quit before retrieving all of the files.

##### To filter and download only files below a specific size...

```
bdbag --resolve-fetch all --fetch-filter "length<=n" "download\path\Study_16-WW2M"
```
where *n* is the size limit in kilobytes. For example, if you only wanted to download files smaller than 500 MB, the above command would be:

```
bdbag --resolve-fetch all --fetch-filter "length<=500000" "download\path\Study_16-WW2M"
```

You may find the complete list of command line options here:

https://github.com/fair-research/bdbag/blob/master/doc/cli.md#bdbag-command-line-interface-cli

#### 3.4.2 Download to a remote cluster/server

If you want to download data files to a remote cluster or server, you will need to install the DERIVA Client tools on the remote environment as well as locally. The following instructions assume you have already installed DERIVA Client locally (as described in [3.2 Download and install DERIVA Client](#32-download-and-install-deriva-client)).

A Python 3.5.4 or greater system installation is required to use the client tools. The latest stable version of Python is recommended.

1. On the remote cluster/server, install `bdbag` using the following command:
```
pip install bdbag
```

2. On your local computer, log in using DERIVA Auth (as described in [2.3 Authenticate with DERIVA Auth](#)).

3. Under the local folder `/home/username/.bdbag`, find the `deriva-cookies.txt` file and copy from your local computer to the remote server:

<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/deriva-cookies.png" alt="export file unzipped" width="800"/>

4. Copy the downloaded and unzipped BDBag folder (e.g. "Study_16-WW2M") to the remote server.

5. SSH to the remote server and run the `bdbag` commands from [3.4.1 Download to your local computer](#341-download-to-your-local-computer).


## 4. Troubleshooting

### 4.1 If you used DERIVA Auth but are still getting an error that you are not allowed to download data

Make sure that you logged in to the right server! This is more possible if you are using this procedure on different websites - you want to make sure that you are logging in to the correct website. Make sure to double-check the content of the "Server" field in DERIVA Auth.

### 4.2 If your BDBAG export failed

BDBag keeps track of what files were exported. If the transfer is interrupted, it will re-try several times.

If the transfer completely stops, you can rerun the same command with the option `--missing` and it will only get the appropriately missing files.

### 4.3 If you want to verify you received all of the files in the BDBAG

Re-run your BDBag command with `--validate full` at the end to confirm the data integrity.
