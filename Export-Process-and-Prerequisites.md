On a detail page, available data files may be downloaded individually by clicking each link.

If there are many files or they are very large or if you want to export them to a remote cluster/server, you will need to export via a BDBAG.

This page describes the process and prerequisites for exporting data files via a bag (using the `bdbag` program). To read how to actually export the files, go to [Exporting data as a BDBAG](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Exporting-data-as-a-BDBAG).

# What is a BDBAG?

BDBAG (Big Data Bag) is a program that allows for reliable transfer of a "bag" of digital content - in this context, a group of files that you want to export in bulk instead of clicking various links to download them individually. At this time, it is available as a command-line client (we do plan to release a GUI client in the near future).

This is a convenient method for dealing with many and/or very large files that aren’t practical for downloading via a web browser. It’s also the preferred method if you want to export files to a remote server or cluster.

A BDBAG consists of a hierarchical directory containing the data files and other accompanying metadata files that enable and document the secure transfer of the BDBAG to your chosen location. This provides verification that you have all the files you were trying to export AND that they were not corrupted in the process.

# Overall process

Using our BDBag program generally requires three phases:

1. First, you will need to **use our custom application "DERIVA Authentication Agent" or DERIVA Auth to authenticate with “www.gudmap.org”**. This will require membership in the “kidney-writers” Globus group.

2. Then you need to export a BDBAG file, which is a **description of the data you want to export**.
The resulting file includes details about all of the files from the record (ie, a *manifest*), *but does not yet include the actual files themselves*.

3. Finally, you run the BDBag client (the `bdbag --materialize` command) to export (ie, "materialize") the files.

The files are then downloaded and saved to the directory where you ran the client, categorized by data type in a specific hierarchical layout.

# Prerequisites

The following are some steps to follow and things to consider before exporting files to a BDBAG.

## Consider available storage

Make sure your system has enough space for the data you are downloading as BAGs may be quite large.

## Join the `kidney-writers` Globus group

GUDMAP and RBK use Globus for authentication and authorization. If you have not already done so, please follow the instructions for [Accessing GUDMAP and RBK Resources here](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Accessing-GUDMAP-and-RBK-Resources) and request to join the `kidney-writers` group.

## Download and install DERIVA Client

[DERIVA Client](https://github.com/informatics-isi-edu/deriva-client) is a set of software packages that includes the BDBag command line program (bdbag) for downloading the files and DERIVA Auth for authenticating your downloads. (Note that there are other programs within this package that are useful for data submitters, such as the upload program.)

### Windows and Mac users/those who prefer a more "turnkey" installation

You can download installers [here](https://github.com/informatics-isi-edu/deriva-client-bundle/releases/latest).

### Linux users

DERIVA Client is built on Python and is available via the command "pip install deriva-client". A Python 3.5.4 or greater system installation is required. The latest stable version of Python is recommended.
Please refer to [install instruction](https://github.com/informatics-isi-edu/deriva-client#deriva-client).

To see if `bdbag` is installed correctly or not, run the following command:
```
bdbag --version
```

Once you've installed DERIVA Client and made sure you're in the `kidney-writers` Globus group, you are now ready to go to [Exporting data as a BDBAG](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Exporting-data-as-a-BDBAG).
