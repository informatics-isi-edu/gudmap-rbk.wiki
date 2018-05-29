**NOTE: These instructions will be updated in April**

## Submitting sequencing data (RNA-Seq, ChIP-Seq, ATAC-Seq, scRNA-seq)

### 0. Join the `kidney-writers` group. 
* Join the [kidney-writer group](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about). 
* When you click the [kidney-writer group](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about) link, if you have never used Globus before, you will be given various choices for logging in: via existing credentials (your institution, Google, or ORCID ID) or by creating a new Globus ID. We recommend using an existing credential if that is available. If you decide to use a login with an email different from the one we invited you with - Globus may ask you to link the two emails/accounts. 
* For detailed instruction on how to join different GUDMAP/RBK group, visit [Accessing GUDMAP and RBK Resources](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Accessing-GUDMAP-and-RBK-Resources). If you have _any_ problems, please email [rbk-ops@rebuildingakidney.org](mailto:rbk-ops@rebuildingakidney.org).


### 1. Create metadata using data explorer
* [Create studies](https://www.rebuildingakidney.org/chaise/recordedit/#2/RNASeq:Study). Fill in the detail in the form. Click submit to create a study.
* Create experiments. On the detail page of the study, click `Add` on top of the `Experiment` table to add new experiments. If you don't see any table listed on the page, please click `Show All Related Records` at the upper right corner of the page.
* Create experiment settings. On the detail page of the experiment, click `Add` on top of the `Experiment Settings` table to add the detail related to the data processing process. 
* Create replicates. On the detail page of the experiment, click `Add` on top of the `Replicate` table to add new replicates. 
* Important notes:
    * Please make sure that all the relevant records are properly created. `Record Status` associated with your record will inform you whether all mandatory records are "Complete".
    * By default, the curation status associated with individual record is by default set to `In preparation` which allow you to keep refining or editing your records. It will not be released to the public. Once all the records are ready to submit, please change the `Curation Status` to "Submitted". All records that are "Complete" and "Submitted" will be routed to the bio-curator for final review and finally release to the public. Until the `Curation Status` is marked as "Release", the data will not be visible to the public.


### 2. Assay submission
#### Submit files to the HUB using `rsync`, `scp`
* Get an account with the hub. 
  - Generate ssh keys. The instruction on how to generate ssh keys can be found [here](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Access-our-server#generate-ssh-keys).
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
deriva/seq/<experiment_internal_id>/<replicate_rid>_<custom>.<file_extension> 
or
deriva/seq/<experiment_internal_id>/<biological_replicate_number>_<technical_replicate_number>_<custom>.<file_extension> or

```

where
  - `<study_internal_id>` **or** `<study_accession_id>` is what is specified in the study metadata e.g. `NPC_MARIS_RNASeq` **or** `RBKUSC20160727STU1`. You can place the file in either of those directories.
  - `<sample_internal_id>` is what is specified in the sample metadata e.g. `mNPC_RNA`
  - `<replicate_rid>` is the replicate RID e.g. `Q-Y500`
  - `<biological_replicate_number>` is the biological replicate number associated with the replicate e.g. `1`
  - `<technical_replicate_number>` is the technical replicate number associated with the replicate e.g. `1`
  - `<custom>` is other metadata associated with the file e.g. `sorted`
  - `<file_extension>` is one of the following file extensions that we current supported

|File Type | File Extension |
|---|---|
| F read fastq | `R1.fastq.gz` |
| R read fastq | `R2.fastq.gz` |
| Alignment bam | `bam` |
| Positive regions | `bed` |
| Visualization track | `bw` |
| Expression value | `txt` |

Note: if the `<study_internal_id>`, `<sample_internal_id>` and `<replicate_number>` are found in the data repository, the files will be uploaded and associated with the specified study, experiment, and replicate. 


#### Directory Structure
```
$userid
  \- rnaseq
    \- <experiment_internal_id> 
      \- <biological_replicate_number>_<technical_replicate_number>_<custom>.R1.fastq.gz
      \- <biological_replicate_number>_<technical_replicate_number>_<custom>.R2.fastq.gz
      \- <biological_replicate_number>_<technical_replicate_number>_<custom>.bam
      \- <biological_replicate_number>_<technical_replicate_number>_<custom>.bed
      \- <biological_replicate_number>_<technical_replicate_number>_<custom>.bw
      \- <biological_replicate_number>_<technical_replicate_number>_<custom>.txt
    \- mNPC_RNA 
      \- 1_1.R1.fastq.gz
      \- 1_1.R2.fastq.gz
      \- 1_1_sorted.bed
      \- 1_1_normalized_profile.bw
      \- 1_1.kpm.txt
      \- ...
    \- NPC_MARIS_RNASeq or RBKUSC20160727STU1
      \- ...
  \- sc_rnaseq
    \- <study_internal_id> or <study_accession_id>
      \- <sample_internal_id>[#<custom>].R1.fastq.gz
      \- <sample_internal_id>[#<custom>].R2.fastq.gz
      \- <sample_internal_id>[#<custom>].bed
      \- <sample_internal_id>[#<custom>].bw
      \- <sample_internal_id>[#<custom>].txt
  \- antibodies
  \- gene_expression
```

### 3. Data Submission Dashboard
|Lab | Asset type | To-date-total | To-date-pending | This-month-total | This-month-pending |
|---|---|---|---|---|---|
| Andrew McManhon | RNASeq-Study  | 3  | 0 | 1 | 0 |
| Andrew McManhon | RNASeq-Sample | 35 | 2 | 2 | 2 |
| Andrew McManhon | RNASeq-Files | 291 | 276 | 0 | 276 |
