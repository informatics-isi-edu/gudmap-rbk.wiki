**NOTE: These instructions will be updated in April**

## Submitting sequencing data (RNA-Seq, ChIP-Seq, ATAC-Seq, scRNA-seq)

### 0. Join the `kidney-writers` group. 
* Join the [kidney-writer group](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about). 
* When you click the [kidney-writer group](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about) link, if you have never used Globus before, you will be given various choices for logging in: via existing credentials (your institution, Google, or ORCID ID) or by creating a new Globus ID. We recommend using an existing credential if that is available. If you decide to use a login with an email different from the one we invited you with - Globus may ask you to link the two emails/accounts. 
* For detailed instruction on how to join different GUDMAP/RBK group, visit [Accessing GUDMAP and RBK Resources](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Accessing-GUDMAP-and-RBK-Resources). If you have _any_ problems, please email [rbk-ops@rebuildingakidney.org](mailto:rbk-ops@rebuildingakidney.org).

### 1. Sequencing data model 
Here is the [sequencing data model](https://docs.google.com/presentation/d/1Ee4seF4fgGMH5OuB_N6npaH_tGfUT7yFKKS64I9vbzE/edit#slide=id.g30b0a47b91_0_0)

### 2. Create metadata associated with sequencing assays using data explorer

* [Create studies](https://www.rebuildingakidney.org/chaise/recordedit/#2/RNASeq:Study). Fill in the detail in the form. Click submit to create a study.
* Create experiments. On the detail page of the study, click `Add` on top of the `Experiment` table to add new experiments. If you don't see any table listed on the page, please click `Show All Related Records` at the upper right corner of the page.
* Create experiment settings. On the detail page of the experiment, click `Add` on top of the `Experiment Settings` table to add the detail related to the data processing process. 
* For mRNA-Seq, CHIP-Seq, ATAC-Seq sequencing data, create replicates. On the detail page of the experiment, click `Add` on top of the `Replicate` table to add new replicates.
* For single cell RNASeq data, create Single Cell Metrics. On the detail page of the experiment, click `Add` on top of the `Single Cell Metrics` table to add new entry.
* Uploading sequencing and analysis files using the "Assay submission" instruction below. 
* Notes:
    * Please make sure that all the relevant records are properly created. `Record Status` associated with your record will inform you whether all mandatory records are "Complete".
    * By default, the curation status associated with individual record is by default set to `In preparation` which allow you to keep refining or editing your records. It will not be released to the public. Once all the records are ready to submit, please change the `Curation Status` to "Submitted". All records that are "Complete" and "Submitted" will be routed to the bio-curator for final review and finally release to the public. Until the `Curation Status` is marked as "Release", the data will not be visible to the public.


### 2. Assay submission
#### Submit files to the HUB using uploader client 
* Install Deriva data upload client tool (instruction to be provided)
* Create a directory as indicated below
* Drop files to the right folder
* Login to the data repository and make sure that everything is uploaded correctly. 

#### Submit files to the HUB using `rsync`, `scp` (deprecated)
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

#### Directory and File naming convention

- **Mass sequencing**:
```
deriva/Seq/<Experiment Internal ID>/<Replicate RID>_<Custom Text>.<File Extension> 
    or
deriva/Seq/<Experiment Internal ID>/<Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.<File Extension> 
```
- **Single Cell RNASeq**:
```
deriva/scRNASeq/<Experiment Internal ID>/<Single Cell Metrics RID>_<Custom Text>.<File Extension> 
```

where
  - `<Study Internal ID>` is what is specified in the study metadata e.g. `NPC_MARIS_RNASeq`
  - `<Experiment Internal ID>` is what is specified in the sample metadata e.g. `mNPC_RNA`
  - `<Replicate RID>` is the replicate RID e.g. `Q-Y500`
  - `<Biological Replicate Number>` is the biological replicate number associated with the replicate e.g. `1`
  - `<Technical Replicate Number>` is the technical replicate number associated with the replicate e.g. `1`
  - `<Single Cell Metrics RID>` is the Single Cell Metrics RID e.g. `Q-Y502`
  - `<Custom Text>` is other metadata associated with the file e.g. `sorted`
  - `<File Extension>` is one of the following file extensions that we current supported

|File Type | File Extension |
|---|---|
| F read fastq | `R1.fastq.gz` |
| R read fastq | `R2.fastq.gz` |
| Alignment bam | `bam` |
| Positive regions | `bed` |
| Visualization track | `bw` |
| Expression value | `txt` |

Note: if the `<Study Internal ID>`, `<Experiment Internal ID>` and `<Replicate RID>` pr `<Biological Replicate Number>` and `<Technical Replicate Number>` are found in the data repository, the files will be uploaded and associated with the specified study, experiment, and replicate. 

#### Directory Structure
```
$userid
  \- deriva
    \- Seq
      \- <Experiment Internal ID> 
        \- <Replicate RID>_<Custom Text>.R1.fastq.gz
        \- <Replicate RID>_<Custom Text>.R2.fastq.gz
        \- <Replicate RID>_<Custom Text>.bam
        \- <Replicate_RID>_<Custom Text>.bed
        \- <Replicate_RID>_<Custom Text>.bw
        \- <Replicate RID>_<Custom Text>.txt
          or 
        \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.R1.fastq.gz
        \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.R2.fastq.gz
        \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.bam
        \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.bed
        \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.bw
        \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.txt
    \- scRNASeq
      \- <Experiment Internal ID>
        \- <Single Cell Metrics RID>_<Custom Text>.R1.fastq.gz
        \- <Single Cell Metrics RID>_<Custom Text>.R2.fastq.gz
        \- <Single Cell Metrics RID>_<Custom Text>.bam
        \- <Single Cell Metrics RID>_<Custom Text>.html
        \- ...
    \- antibodies
    \- gene_expression
```

Examples
```
$userid
  \- deriva
    \- Seq
      \- mNPC_RNA 
        \- 1_1.R1.fastq.gz
        \- 1_1.R2.fastq.gz
        \- 1_1_sorted.bed
        \- 1_1_normalized_profile.bw
        \- 1_1.kpm.txt
        \- ...
      \- mNPC_ATAC
        \- Q-Y5CC.R1.fastq.gz
        \- Q-Y5CC.R2.fastq.gz
        \- Q-Y5CC_sorted.bed
        \- Q-Y5CC_normalized_profile.bw
        \- Q-Y5CC.kpm.txt
        \- ...
    \- scRNASeq
      \- m1_e11_cortex
        \- Q-Y4HT_S1_R1_001.R1.fastq.gz
        \- Q-Y4HT_S1_R1_001.R2.fastq.gz
        \- Q-Y4HT_S1_R1_001.bam
        \- Q-Y4HT_S1_R2_001.R1.fastq.gz
        \- Q-Y4HT_S1_R2_001.R2.fastq.gz
        \- Q-Y4HT_S1_R2_001.bam
        \- ...
```

## 3. Data Submission Dashboard
The [monthly data submission dashboard](https://www.gudmap.org/chaise/recordset/#2/Dashboard:Monthly_Submission_Dashboard) is available on the GUDMAP/RBK data browser. 

![Monthly Submission Dashboard](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/Dashboard.png)
