<!-- uncomment when generating PDF in Atom 
# Submitting Sequencing Data
-->
<!-- comment out when generating PDF in Atom -->
**[PDF version](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Submitting-Sequencing-Data.pdf)**

## 0. Recommended Materials and Reading

Here are some other training materials and other documentation you may find useful:

* [Tutorial slides containing screenshots (Sequencing Model V3---latest)](https://docs.google.com/presentation/d/1dHg9LmThF7vXFYcUDmZ1s0IgmRhIT8qHAGnxkue1TCE/edit#slide=id.g3cef0a6f7b_0_412)
* [Advanced Editing Features](Advanced-Editing-Features)
* [Tips for Submitting Large or Complex Data](Tips-for-Submitting-Large-or-Complex-Data)

## 0.1. Sequencing Metadata model

The following diagram describes the different metadata records for Sequencing data and how they relate to each other.

![Sequencing Data Model V3](wiki_images/submitting-data/Sequencing_Data_Model_V3.png)

Metadata model legend:
* Green boxes are the records directly related to this assay type.
* Yellow boxes indicate links to other assay types (in this case _Specimen_ and _Antibody_, which have their own metadata requirements).

How metadata for sequencing data is organized:

* A **Study** describes high-level objectives and overall design of the experiments. Study-level analysis files may also be associated with it. A Study contains one or more Experiments. 
    * An **Experiment** an experiment is a group of one ore more Replicates with exactly the same experiment methods. Related records include antibodies, custom metadata (optional), and experiment settings.
        * A **Replicate** contains information about bio-samples as well as their biological and technical replicate numbers. Replicates include:
          * All the replicate-specific experimental assays, such as sequencing and analysis files.
          * A link to a **Specimen** record.  
          * For single cell RNA-Seq, you may also add a **Single Cell Metrics** record summarizing the statistics of a replicate.
        
## Overview of the sequencing data submission process


1. [Join (if you haven’t already) the `kidney-writers` access group.]((#1-join-the-kidney-writers-group))
2. [Add Specimen records](#2-add-specimen-records). You will link them to your replicates.
3. Create metadata records associated with sequencing assays:
  - [Create Study records](#3.1-create-study-records)
  - [Create Experiment records](#3.2-create-study-records)
  - [Create Replicate records](#3.3-create-replicate-records)
  - [Create Replicate records](#3.3-create-replicate-records)
4. Upload sequencing and analysis files:
  - [Review the supported file extensions](#4.1-supported-file-extensions)
  - [Upload files through the browser](#4.2-upload-files-through-the-browser)
    OR
  - [Batch upload through our client tools](#4.3-batch-upload-through-our-client-tools)
5. [Submitting and Releasing your Data](#5-submitting-and-releasing-your-data)

## 1. Join the `kidney-writers` group. 
* Join the [kidney-writer group](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about). 
* When you click the [kidney-writer group](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about) link, if you have never used Globus before, you will be given various choices for logging in: via existing credentials (your institution, Google, or ORCID ID) or by creating a new Globus ID. We recommend using an existing credential if that is available. If you decide to use a login with an email different from the one we invited you with - Globus may ask you to link the two emails/accounts. 
* For detailed instruction on how to join different GUDMAP/RBK group, visit [Accessing GUDMAP and RBK Resources](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Accessing-GUDMAP-and-RBK-Resources). If you have _any_ problems, please email [rbk-ops@rebuildingakidney.org](mailto:rbk-ops@rebuildingakidney.org).

Make sure you are logged in before attempting any of the data submissions steps.

### 2. Add Specimen records

For each slide of tissue used in your sequencing experiments, you will need to link it to a corresponding **Specimen** record. Create your Specimen records now and note the RID numbers to make it easier to link them to your Sequencing data later. If the Specimen records are already created, just make a note of their RID numbers. You can find the [full documentation for submitting Specimen data here](Submitting-Specimen-Data), but here's an overview:

1. Create one or more **Specimen** records: use this link to go directly to the form: [For GUDMAP](https://www.gudmap.org/chaise/recordedit/#2/Gene_Expression:Specimen) | [For RBK](https://www.rebuildingakidney.org/chaise/recordedit/#2/Gene_Expression:Specimen). If creating, one or more Specimen records, click the plus (+) button in the upper right to add more forms. Fill in the fields that make sense for your experiment. After you fill in the form(s), click _Submit_. A new Specimend record is created.
2. Add an **Anatomical Source**: This is a metadata field that indicates the anatomical region appearing on the slide as a whole. The field appears on the Specimen record (you can find it in the right Content sidebar) then click `Add` to the right of the field and choose the region.
3. Link additional records: As applicable, scroll down the page or the right sidebar to find the following tables and click `Add`.
    - **Specimen Allele**: Click the "Allele RID" field to search for and select an existing allele in the system. If it doesn't exist, click the plus sign (+) to add the allele.
    - **Mouse Strains Contributing to Specimen**: Search and select the relevant mouse strains. If it doesn't exist, click the plus sign (+) to add the strain information.

### 3. Create metadata records associated with sequencing assays

#### 3.1 Create Study records

1. [Click here to go to directly to the Create Study form](https://www.gudmap.org/chaise/recordedit/#2/RNASeq:Study). You can also go to any Sequencing Study page and click `Create` in the record header (_Search > Sequencing Data > Studies_). 
2. Fill in the fields in the `Study` form. Mandatory fields are indicated by an asterisk (\*), including `Summary` and `Overall Design` of the study. When you are finished, click `Submit`.
3. On the new detail page of the Study, click `Add` to the upper right of the `Study Analysis File` table to add analysis files associated with your study.

#### 3.2 Create Experiment records
  
1. On the detail page of the Study record, click "Experiments" in the Content sidebar or scroll down to the "Experiments" table.
2. Click `Add` on upper right corner of the table and fill in the fields to adequately describe your experiment, then click `Submit`. If you are creating multiple experiments, click the plus (+) button at the upper right corner to add more forms that may be submitted simultaneously.
3. Link additional records. From the Experiment record:
    * Add **Experiment Settings**. Click `Add` on top of the `Experiment Settings` table to enter the details related to the data processing.
    * Add **Antibodies**. Click `Add` on top of the `Antibody` table to link to the antibodies used for cell isolation in the experiment. 

#### 3.3 Create Replicate records

1. While still on the Experiment record, click `Add` for the `Replicate` table and fill out the fields relevant to your replicate. If you are creating multiple replicates, click the plus (+) button at the upper right corner to add more forms that may be submitted simultaneously ([see Multi-create](Advanced-Editing-Features#multi-create)).
2. Click the field for `Specimen RID` to link to one of the **Specimens** [you already created](#add-specimen-records) for the bio-sample. This will pop-up a window where you can search for the specimen and select it. If you did not create one yet, click the plus sign (+) at the upper right corner to [create a new Specimen record](#add-specimen-records).
3. Enter Biological and Technical Replicate Numbers. For example, the first replicate of an experiment will use the number `1` for both Biological and Technical Replicate numbers.
4. The other fields are optional, but fill out the ones that make sense for the replicate and can help others reproduce the experiment. 
4. When you are finished filling out the fields, click `Submit`. Your new Replicate record is created.
5. Link additional records to the Replicate:
    * **Files**: If you are only adding a few data files, scroll down to the **Files** table and click `Add`. To upload multiple files at the same time, you can click the plus sign (+) to add more forms. See [Upload sequencing and analysis files](#upload-sequencing-and-analysis-files) below for more information. If you are uploading many or very large files, we recommend using the batch upload method [also described below](#upload-sequencing-and-analysis-files).
    * **Single Cell Metrics**: For single cell RNASeq data, scroll down to the **Single Cell Metrics** table and click `Add` to include this information.

#### 3.4 Notes about Record Status and Curation Status

* If your record is incomplete, the `Record Status` field will list which information is missing.
* By default, new records will have a `Curation Status` set to "In preparation" (draft mode). The public will not be able to see the records until this status is set to "Release" by the Hub.
* Once your records are ready to submit, change the `Curation Status` to "Submitted". All records that are "Complete" and "Submitted" will be routed to the bio-curator for final review and release. Until the `Curation Status` is marked as "Release", the data will not be visible to the public.
* All records (e.g. Replicates, Specimen, Files) associated with an experiment will have the same `Curation Status` as their Experiment. Once the Experiment is released, all those related records will also be released. 
* Data submitters can control the curation status of a Study and Experiments within a Study; a Study that is released can have both Experiments that are released and ones that are not.  

### 4. Upload sequencing and analysis files

According to the Consortium, the `.fastq` and `.bam` files are mandatory. However, data submitters are encouraged to upload corresponding analysis files if they are available.   

#### 4.1. Supported file extensions

Please follow the file extension convention below: 

| Extension | File Type | Description (will appear in file caption) | mandatory |
|---|---|---|---|
| R1.fastq.gz | FastQ | F reads | mandatory |
| R2.fastq.gz | FastQ | R reads | mandatory for Paired-End |
| bam | bam | alignment | mandatory |
| bed | bed | positive regions | optional |
| bw | bigWig | visualization track | optional |
| rpkm.txt | txt | expression value | optional |
| tpm.txt | txt | expression value | optional |

There are 2 different ways to upload files to our data repository: [Uploading files through the browser](#) or [Batch upload through our client tools](#).

#### 4.2. Upload files through the browser

This method was already covered in the above sections but here it is again:

* Study-level files: On the `Study` detail page, click `Add` to the upper right of the `Study Analysis File` table to add analysis files associated with your study.
* Replicate-level files: On the `Replicate` detail page, click `Add` to the upper right of the `File` table to add sequencing and analysis files associated with a specific replicate. 
    * Normally, users will need to upload the actual files to the Hub. For sequencing files that are archived in other permanent repositories (e.g. GEO), you also have the option to enter a URL to get to the archive. 
    * For human-protected sequencing file stored in dbGaP, please provide a `dbGaP Accession ID`.  
    
This approach is convenient if you only have a few replicates over all. But if you have more than 10, or your files are larger than 5GB, consider the Batch upload method (see below)

#### 4.3. Batch upload through our client tools

This approach is recommended when there are many and/or very large replicate-level files (e.g. bigger than 5 GB) to upload.

You will need to:
1. Install the client tools on your system. There are pre-packaged installers for MacOS and Windows available as well as an installer via pip for Linux desktops or remote servers.
2. Organize your directory structure and use a naming convention for your files (You will need to note the Internal IDs you used in your Studies and Experiments).
3. Run the tool for your files to set up a submission job for the files.

This is a very secure and stable service, but if the job is interrupted, the program will be able to retry submission until success. If the job still fails, you can re run the program and it will be able to tell which files were already successfully uploaded and skip them.

If your directory structure and naming convention are correct, the files will be automatically attached to the correct Replicate records. 

For full instructions, go to [Batch Upload with DERIVA Client Tools](Batch-Upload-with-DERIVA-Client-Tools).

(Note that DERIVA is the underlying software of the Data Browser.)  

## 5. Submitting and Releasing your Data

The _Curation Status_ field controls the visibility of your record and describes where it is in the [Curation Workflow](Curation-Workflow).

By default, new records have a _Curation Status_ of "In Preparation" (ie, draft mode). There is also a status of "PI Review" you may use internally if your lab wants final sign off by your PI or other designated reviewer. 

Once you are finished with your submission, make sure the _Curation Status_ of the Study record and Experiment records is set to "Submitted". This will go into Bio-curator Review. The Bio-curator may ask you for further information to ensure the quality of the submission. 

When the Hub is satisfied all requirements are met, they will change the status to "Release" and at this point the records are now available to the public.

## Data Submission Dashboard
The [monthly data submission dashboard](https://www.gudmap.org/chaise/recordset/#2/Dashboard:Monthly_Submission_Dashboard) is available on the GUDMAP/RBK data browser. 

![Monthly Submission Dashboard](wiki_images/Dashboard.png)

add documentation for effective use of the dashboards

## Frequently Asked Questions

### *Question:* 10X generates fastq files in the form of `*.R1_001.fastq.gz` (e.g. my_single_cell.R1_001.fastq.gz). How do I rename file names in bulk from `*.R1_001.fastq.gz` to `*.R1.fastq.gz`?

_Answer_: You can run the following command on the shell prompt to rename files in bulk. 
```
# to change *.R1_001.fastq.gz to *.R1.fastq.gz
> for file in *.fastq.gz; do mv -v "$file" $(echo "$file" | sed 's/.R1_001.fastq.gz$/.R1.fastq.gz/'); done
``` 


### Question: CellRange software expects the sequencing files to be in the form of `*.R1_001.fastq.gz`. How do I change the file names from `*.R1.fastq.gz` to `*.R1_001.fastq.gz`?

_Answer_: You can run the following command on the shell prompt to rename files in bulk. 
```
# to change *.R1.fastq.gz to *.R1_001.fastq.gz
> for file in *.fastq.gz; do mv -v "$file" $(echo "$file" | sed 's/.R1.fastq.gz$/.R1_001.fastq.gz/'); done
``` 
