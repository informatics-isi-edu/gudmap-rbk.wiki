We have deployed an export feature, which is an alpha version, that you can use to export a folder of metadata and file manifest associated with a study.


You can login and go to the gudmap site.


On the upper right corner, there is an export menu. Please click export, and select the BDBAG option. This feature will allow you to download a zip file in the BagIt format.

To fetch the files, you will need to install out client tool....



Since the fastq files are protected, you will need to obtain a credential before you can download the file. To do this..

..


Then you can use the bdbag command line to fetch the file.

* Run the following command line to fetch only the fastq files

`bdbag --fetch-filter 'filename$*fastq.gz' --materialize  Study_W-RAHW.zip`

* If there is a network error which causes some files to be missing, you can run the following command on the directory that has the unziped bag

`bdbag --fetch-filter 'filename$*fastq.gz' -resolve-fetch missing Study_W-RAHW`

Here is the detailed instruction on how to use the bdbag command: https://github.com/fair-research/bdbag/blob/master/doc/cli.md#bdbag-command-line-interface-cli


