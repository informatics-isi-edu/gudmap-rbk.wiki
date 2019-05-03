
## 1. Download and install DERIVA Client Tools on the local computer.
The DERIVA Client Tools ([deriva-client](https://github.com/informatics-isi-edu/deriva-client)) are a set of software packages that allow users to interact with DERIVA platform servers.

* Windows and Mac users, please download and install bundle [here](https://github.com/informatics-isi-edu/deriva-client-bundle/releases)


* Linux users, please install deriva-client. A Python 3.5.4 or greater system installation is required. The latest stable version of Python is recommended. 
Please refer to [install instruction](https://github.com/informatics-isi-edu/deriva-client#deriva-client).

following two programs are necessary to exporting data
* deriva-auth: used for logging in to update credential.
* bdbag: used for downloading files.


Users could open the command line and run following to see if bdbag installed correctly or not.
```
bdbag --version
```
if not installed, run following command
```
pip install bdbag
```
## 2. Login using DERIVA Authentication Agent
Open DERIVA Authentication Agent to log in. Run following command in command line or click the "DERIVA Authentication Agent" on Desktop.
```
deriva-auth
```

You could log in server *www.gudmap.org* using different types of accounts through Globus.

<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/login_deriva_auth.PNG" alt="deriva login page" width="800"/>


After login successfully.


<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/login_deriva_success.PNG" alt="deriva login success" width="800"/>


## 3. Export metadata files through [www.gudmap.org](https://www.gudmap.org/chaise/recordset/#2/RNASeq:Study)
Open the record page for a study, e.g. https://www.gudmap.org/chaise/record/#2/RNASeq:Study/RID=16-DW82
then click the Export link towards the upper right part of the screen and choose BAG.


<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/export_bdbag.PNG" alt="export bdbag" width="600"/>


A progress window appears saying that the BAG is being created.

<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/export_progress_bar.PNG" alt="export progress" width="600" />

Then a ZIP file is downloaded to your current directory with the metadata files describing the data (including appropriate MD5 checksums). e.g. Study_16-DW82.zip


If you unzip the file, you could see a bunch of metadata files and folders.
There are CSV files under folder "data". 
There are source files(such as fastq, bam) listed in fetch.txt, and they could be downloaded using bdbag showing the next step.

<img src="https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/export_data/export_unzipped.PNG" alt="export file unzipped" width="800"/>

## 4. Export source files using bdbag
### 4.1 Download source files on the local computer

Open the command line and run following command, which will download all the files listed in "fetch.txt"
```
bdbag "download\path\Study_16-DW82" --resolve-fetch all
```
User could also filter and only download files of limited size.
```
bdbag "download\path\Study_16-DW82" --resolve-fetch all --fetch-filter "length<=623874671"
```
User could also filter and only download fastq files.
```
bdbag --resolve-fetch all "download\path\Study_16-DW82" --fetch-filter filename$*fastq.gz
```

for this example, the downloaded files will show up in folder "./data/asset/"


Here is the detailed instruction on how to use the bdbag command: https://github.com/fair-research/bdbag/blob/master/doc/cli.md#bdbag-command-line-interface-cli

### 4.2 Download source files on the cluster/server
1. Install bdbag on the server
```
pip install bdbag
```
2. Make sure you have logged in using DERIVA Authentication Agent on your local computer.
3. Copy "deriva-cookies.txt" from local to the server under the folder "/home/username/.bdbag"
4. Copy the downloaded and unzipped folder(e.g.Study_16-DW82) to the server
5. Open the command line on the server and Run bdbag commands showing in section 4.1

