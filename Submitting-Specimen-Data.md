<!-- uncomment when generating PDF in Atom 
# Submitting Specimen and Imaging Data (H&E, IF, ISH, etc)
-->
<!-- comment out when generating PDF in Atom -->
**[PDF version](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Submitting-Specimen-Data.pdf)**


<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Submitting Specimen and Imaging Data (H&E, IF, ISH, etc)](#submitting-specimen-and-imaging-data-he-if-ish-etc)
	- [Overview of data submission process](#overview-of-data-submission-process)
	- [1. Join the kidney-writers group.](#1-join-the-kidney-writers-group)
	- [2. Create a *Specimen* record](#2-create-a-specimen-record)
		- [Tips for navigating the base Specimen record](#tips-for-navigating-the-base-specimen-record)
	- [3. Add Anatomical Source](#3-add-anatomical-source)
	- [What type of imaging data are you submitting?](#what-type-of-imaging-data-are-you-submitting)
	- [4. Add Image Records (all imaging/specimen data)](#4-add-image-records-all-imagingspecimen-data)
		- [Batch Add Image Records](#batch-add-image-records)
	- [5. Add Antibody record (for IHC and Histology if you used an antibody to stain the slide)](#5-add-antibody-record-for-ihc-and-histology-if-you-used-an-antibody-to-stain-the-slide)
	- [6. Add Specimen Probe Association (for ISH)](#6-add-specimen-probe-association-for-ish)
	- [7. Add Specimen Expression record (for ISH)](#7-add-specimen-expression-record-for-ish)
	- [9. Submit to the Hub](#9-submit-to-the-hub)
	- [Processing CZI files](#processing-czi-files)
	- [Viewing 3D Images](#viewing-3d-images)

<!-- /TOC -->

This page provides instructions for adding specimen and imaging data (such as histology, immunohistochemical, in situ hybridization images, etc) to the GUDMAP/RBK Data Explorer.

If you have any questions or feedback, please send them to your consortium's help email: [help@gudmap.org](mailto:help@gudmap.org) or [help@rebuildingakidney.org](mailto:help@rebuildingakidney.org).

## Overview of data submission process

The following are the basic steps you’ll take to add specimen and imaging data. Note that you will see many other possible fields/tables you can add and the more information you provide, the more discoverable is your data.

The following are the minimum requirements:

1. Join (if you haven’t already) the kidney-writers access group.

2. Create a Specimen record - this is the base metadata record that all related data and tables will link to.

3. Add an Anatomical source - this is a metadata field that indicates the related anatomical region.

4. Add Image records.

5. Add an Antibody record (for IHC and H&E data if you used an antibody to stain the slide.

6. Add Specimen Probe Association record (for ISH data)

7. Add Specimen Expression record (for ISH data)

8. Review internally and then submit to the Hub when you’re finished using the *Curation Status* field.

Here are the details for each step.

## 1. Join the kidney-writers group.

* Join the [kidney-writer group](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about) by [clicking on this link](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about).

* When you click the [kidney-writer group](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about) link, if you have never used Globus before, you will be given various choices for logging in: via existing credentials (your institution, Google, or ORCID ID) or by creating a new Globus ID. 
We recommend using an existing credential if that is available. 

* For detailed instruction on how to join different GUDMAP/RBK group, visit [Accessing GUDMAP and RBK Resources](Accessing-GUDMAP-and-RBK-Resources). If you have *any* problems, please email [help@gudmap.org](mailto:help@gudmap.org) or [help@rebuildingakidney.org](mailto:help@rebuildingakidney.org).

## 2. Create a *Specimen* record

The first thing you’ll do is create the base metadata record which describes the Specimen dataset. 

Once you create this, then you’ll add the Specimen data (ie, upload image files) and link it to this record.

1. Go to a _Specimen_ data page and log in (this link will change): _Search > Gene Expression > Specimens_ or [click this link](https://www.gudmap.org/chaise/recordset/#2/Gene_Expression:Specimen/*::facets::N4IghgdgJiBcDaoDOB7ArgJwMYFM6JHQBcAjdafEAcRwhwH0BRADwAcMckkBLFCEADQgAyqxxZuAW1r0AglzABPegBVFY+gDMA1jkUgAugF8hAOTDTDQrAAsU3XEkoAJbkiIoANigDm+oQCSws6CIAHOAMKGRsZAA@sort(Stage_Ordinal,RID)).

2. Log in and then click + **Create** in the header.

![image alt text](specimen-imgs/image_0.png)

3. Fill out the form fields. 

There are a few fields that are required or you may not save the form (these are indicated with the red asterisk *). 

However, we recommend filling in as many fields as possible. **The more fields you fill out the more ways users can find your data**. For example, if you include the species and age stage, then this data will show up for Specimen searches for that specific species and age stage.

Required fields - click the dropdown field and choose the appropriate value:

* **Species**: *Homo sapiens*, *Mus musculus*, *Danio renio*, *Pan troglodytes*

* **Assay type**: The imaging related types are *IHC*, *ISH*, *Histology*, and *TG* (Transgenic Line).

* **Stage**: A list of Theiler stages (preferred). If you cannot provide the Theiler stage, there is also the **Chronological Age** field where you can type in the age.

* How the sample was prepared:

    * **Preparation**

    * **Fixation**

    * **Embedding**

* **Curation Status**: Your relevant choices are *In Preparation* (ie, draft mode), *PI Review* (whatever your internal final level of review is), and *Submitted* (when you are finished and ready to send to the Hub for further curation before we release it). For more information, see 

* **Principal Investigator**: Choose the appropriate Principal Investigator. If your PI is not on the list, click the plus sign just to the top right of the list to create a new record for them.

* **Consortium**: GUDMAP, RBK, KPMP or External

These fields may not be required but are useful:

* **Internal ID**: A useful field for your own lab’s tracking purposes.

* Information about the organism:

    * **Strain**

    * **Wild Type**

    * **Phenotype**

    * **Sex**

    * **Passage**

    * **Cell Line**

* Descriptive fields:

    * **Upload Notes**

    * **Probe Usage Notes**

* **Parent Specimen:** If you want to indicate the parent specimen, you’ll need to create a specimen record for the parent. Then you can choose it in this field.

* **Representative Image**: This is an optional thumbnail of the image. If you do not add one, the system will automatically render a thumbnail from the first image record.

Once you have filled out the fields, click the **Submit** button at the top of the form. 

<div class="page-break"></div>

### Tips for navigating the base Specimen record 

* The Contents sidebar (on the right) is a table of contents of all associated records for the Specimen.

* The default is to show all possible records that you could link to the Specimen. To hide the empty ones, click "Hide Empty Records" in the header.

## 3. Add Anatomical Source

On the new base Specimen record, you can now indicate the Anatomical Source. Among the top rows of the record, look for "Anatomical Source". To the right of this field, click the **Add** button. Start typing a term and choose your term from the list, then click **Submit**.

![image alt text](specimen-imgs/image_1.png)

## What type of imaging data are you submitting?

The way you finish submitting this data depends upon the type of data you are submitting. Consult the table below for the minimum amount of records you need to add.

<table>
  <tr>
    <td>If you are submitting:</td>
    <td>You need to add:</td>
  </tr>
  <tr>
    <td>Histological data</td>
    <td>Add an Image record for each slide image.
If you used an antibody to stain the slide, you’ll need to add a Specimen Antibody. </td>
  </tr>
  <tr>
    <td>Immunohistochemical (IHC)</td>
    <td>Add an Image record for each image.
Add Specimen Antibody record for each related antibodies.</td>
  </tr>
  <tr>
    <td>In Situ Hybridization (ISH)</td>
    <td>Add an Image record for each slide record, and then add a Probe record and appropriate Specimen Expression (scored expression regions).</td>
  </tr>
</table>

<div class="page-break"></div>

## 4. Add Image Records (all imaging/specimen data)

For each image, you will need to add an Image record. 

From your base Specimen record, scroll down and find the *Images* table. There you’ll click the **Add** link.

![image alt text](specimen-imgs/image_2.png)

This will open the Create Record page for your image.

![image alt text](specimen-imgs/image_3.png)

Fill out the fields on this form. Use the **Original File URL** field to upload your image file and click Submit to save the record.

<div class="page-break"></div>

### Batch Add Image Records

If uploading more than one image record, you can click the plus sign (+) to open multiple records. 

![image alt text](specimen-imgs/image_4.png)

![image alt text](specimen-imgs/image_5.png)

Tip: If you are using similar field values - fill in the values of the field before you click the plus sign and those values will propagate to the duplicate record forms.

If you decide you do not want that one of the records, just click the x icon to delete. A popup window will ask you to confirm you want to delete the record.

![image alt text](specimen-imgs/image_6.png)

When you are finished, click **Submit** to save the record.

## 5. Add Antibody record (for IHC and Histology if you used an antibody to stain the slide)

Go to the *Specimen Antibody* table and click **Add** to add an antibody. 

![image alt text](specimen-imgs/image_7.png)

The *Create Record* form for the Specimen Antibody appears. 

![image alt text](specimen-imgs/image_8.png)

Many of the fields on this page are automatically generated. The important thing to fill out her is the *Antibody RID* to indicate the antibody company. Click the field to see a list of companies.

![image alt text](specimen-imgs/image_9.png)

If you do not see the antibody company listed, click the plus (+) sign to add it.

![image alt text](specimen-imgs/image_10.png)

<div class="page-break"></div>

## 6. Add Specimen Probe Association (for ISH)

You’ll need to populate the *Specimen Probe Association* table. In the following screenshot, two tables are highlighted. Specimen Probe Association is where you will associate the probe(s) with the data. The *Probe* table will display details of the probe(s) you chose - you do not manually add anything to this table.

Of course, to add a record to the Specimen Probe Association table, you’ll click the **Add** link.

![image alt text](specimen-imgs/image_11.png)

Here is how it looks after adding a probe to the Specimen Association Table:

![image alt text](specimen-imgs/image_12.png)

## 7. Add Specimen Expression record (for ISH)

For In Situ Hybridization data, you’ll also add scored expression regions. Scroll down to the *Specimen Expression* table and click **Add**.

![image alt text](specimen-imgs/image_13.png)

The Create Record: Specimen Expression form appears. There are various descriptive fields you can fill out, but at the very least, you’ll need to indicate the anatomical region and its expression score (the strength of expression in that region).

![image alt text](specimen-imgs/image_14.png)

Click the *Expression Scored* field to choose the anatomical region.

Click the *Strength* field to choose from *uncertain*, *present*, and *not detected*.

The click **Submit** to save the Specimen Expression record.

## 9. Submit to the Hub

Once you have completed the record and any internal review and are ready to submit to the Hub, edit the Specimen base record.

![image alt text](specimen-imgs/image_15.png)

Scroll down to the *Curation Status* field and change the status to **Submitted**. Then click the **Submit** button to save the record.

This record will then go to **Biocuration Review** and the biocurator may contact you to clarify something or to correct an aspect of the data before they update the status to **Released**. Only when at this point can the public view the data.

<div class="page-break"></div>

## Processing CZI files

When you are uploading CZI files, keep in mind that the system will convert CZI files for in-browser viewing. This may take a few hours but it will automatically appear once it has been converted.

## Viewing 3D Images

In the future, we plan to support 3D viewing. Until then, users will need to download the file and use your own local tools for viewing 3D images.

