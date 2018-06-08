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
* Uploading sequencing and analysis files using the [Uploading Sequencing Data Files](Uploading-Sequencing-Data-Files) instructions.
* Notes:
    * Please make sure that all the relevant records are properly created. `Record Status` associated with your record will inform you whether all mandatory records are "Complete".
    * By default, the curation status associated with individual record is by default set to `In preparation` which allow you to keep refining or editing your records. It will not be released to the public. Once all the records are ready to submit, please change the `Curation Status` to "Submitted". All records that are "Complete" and "Submitted" will be routed to the bio-curator for final review and finally release to the public. Until the `Curation Status` is marked as "Release", the data will not be visible to the public.


## 3. Data Submission Dashboard
The [monthly data submission dashboard](https://www.gudmap.org/chaise/recordset/#2/Dashboard:Monthly_Submission_Dashboard) is available on the GUDMAP/RBK data browser. 

![Monthly Submission Dashboard](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/Dashboard.png)
