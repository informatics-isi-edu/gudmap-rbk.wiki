<sub>[<- Back to Documentation Home](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/)</sub>

This page provides instructions for adding histological (H&E) images to the GUDMAP/RBK Data Explorer.

Below are also links to other training and help materials available.

If you have any questions or feedback, please send them to your consortium's help email: [help@gudmap.org](mailto:help@gudmap.org) or [help@rebuildingakidney.org](mailto:help@rebuildingakidney.org)

* Submitting Histological Images documentation (below)
* [Webinar Slides](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/slides/GUDMAP-RBK-12122017-data_submission_workshop-he.pptx?raw=true)
* [Webinar Replay (18:40)](https://youtu.be/fY9wQmn4KE0)
* Tutorial Videos (Coming Soon)


## Submitting Histological Images (GUDMAP)

### 0. Join the `kidney-writers` group. 
If you haven't already done so, go to this link to join the group: [https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about)

You can find more details about this process at [Accessing GUDMAP and RBK Resources](Accessing-GUDMAP-and-RBK-Resources).

### 1. Create metadata using data explorer
* [Create slides](https://www.rebuildingakidney.org/chaise/recordedit/#2/Histological_Images:HE_Slide)
* In the `Name` field enter the name of the file (w/o its extension) you will upload by means of the `iobox`. 
* Optional, provide values for the other fields. 
* Click the `Submit Data` button.

### 2. Assay submission
#### Submit files to the HUB using `rsync`, `scp`
* Get an account with the hub. 
  - Generate ssh keys. The instruction on how to generate ssh keys can be found [here](https://github.com/informatics-isi-edu/rbk-public/wiki/Access-our-server#generate-ssh-keys).
  - Send an account creation request along with preferred userid and the public key (generated from the previous step) to help@rebuildingakidney.org.
* Upload files to `data-staging.isrd.isi.edu`. Please follow the file naming convention below.
  * To sync up a directory, use the `rsync` command. 
```
# Copy the directory <local_dir> to ~/<destination_dir>
# rsync -rvz <local_dir> <userid>@data-staging.isrd.isi.edu:~/<destination_dir>
rsync -rvz /home/rbkcc/NPC_stability  rbkcc@data-staging.isrd.isi.edu:~/rbkcc/rnaseq

# Copy all files under <local_dir> and place them under ~/<destination_dir>
# rsync -rvz <local_dir>/* <userid>@data-staging.isrd.isi.edu:~/<destination_dir>
rsync -rvz /home/rbkcc/NPC_stability/*  rbkcc@data-staging.isrd.isi.edu:~/rbkcc/rnaseq/NPC_stability

# Copy files that fit a pattern such as *.bam from <local_dir> to ~/<destination_dir>
# rsync -tvz <local_dir>/*.bam <userid>@data-staging.isrd.isi.edu:~/<destination_dir>
rsync -rvz /home/rbkcc/NPC_stability/*.bam  rbkcc@data-staging.isrd.isi.edu:~/rbkcc/rnaseq/NPC_stability

```

  * To upload a particular file.  
```
# rsync -vz <local_path>/<original file> <userid>@data-staging.isrd.isi.edu:~/<userid>/<destination dir>/
rsync -vz /home/rbkcc/mNPC_RNA#1.R1.fastq.gz  rbkcc@data-staging.isrd.isi.edu:~/rbkcc/rnaseq/NPC_stability/mNPC_RNA#1.R1.fastq.gz

```
#### File naming convention
```
gudmap/<file_name>.<file_extension>

```

where
  - `<file_name>` should match the value you provided through the Data Explorer in the `Name` field.
  - `<file_extension>` is one of the following file extensions that we current support:

| File Extension |
|---|
| `czi` |
| `svs` |

Note: if the `<file_name>` is found in the data explorer, the files will be uploaded and associated with the specified slides. 
#### Directory Structure
```
$userid
  \- gudmap
    \- <file_name>.<file_extension>
    \- ...




