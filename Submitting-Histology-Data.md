<sub>[<- Back to Documentation Home](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/)</sub>

This page provides instructions for adding histological (H&E) images to the GUDMAP/RBK Data Explorer.

Below are also links to other training and help materials available.

If you have any questions or feedback, please send them to your consortium's help email: [help@gudmap.org](mailto:help@gudmap.org) or [help@rebuildingakidney.org](mailto:help@rebuildingakidney.org)

* Submitting Histological Images documentation (below)
* [Webinar Slides](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/slides/GUDMAP-RBK-12122017-data_submission_workshop-he.pptx?raw=true)
* [Webinar Replay (18:40)](https://youtu.be/fY9wQmn4KE0)
* Tutorial Videos (Coming Soon)

<a name="toc"/>

##### Table of Contents 
[Overview](#overview)  
[Schema](#schema)  
[Are you in the `kidney-writers` group?](#globus)  
[Create the Histology Slide Record](#create-slide)  
[Adding Annotations](#annotations)  
[Delete Slides](#delete)  

<a name="overview"/>

## Overview

To submit histological slides, you create a new Histological Slides record, fill out the form and upload your CZI file. 

Once the slide is submitted to the Hub (via the _Curation Status_ field), the system will process the image. The image is then displayed in the browser via a special viewer that displays channels, a scale bar,  and allows you to zoom in and out and create annotations.

<a name="schema"/>

## Schema

![Histological Slide schema diagram](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/hist-schema.png)

<a name="globus"/>

## Are you in the `kidney-writers` group?

If you haven't already done so, go to this link to join the group: [https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about)

You can find more details about this process at [Accessing GUDMAP and RBK Resources](Accessing-GUDMAP-and-RBK-Resources).

<a name="create slide"/>

## Create Histological Slide record

* Go to [https://beta.gudmap.org/chaise/recordset/#2/Histological_Images:HE_Slide@sort(RID)](https://beta.gudmap.org/chaise/recordset/#2/Histological_Images:HE_Slide@sort(RID)) and click "Create". 

    ![Screenshot of Create link in record header](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-create-option.png)
    
    You may also go to the top navigation bar, click `Create` then `Histological Images`.
    
    The Create form appears.
    
    ![Screenshot of Histological Slide record create form](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/hist-create-form.png)

* Select the values for each relevant field. The **required** fields are listed, but the more fields you fill out the easier the data is to find:
  * _Name_: Please use a short descriptive name to help users understand what the image represents.
  * _Download Link_: Upload the raw CZI file.
  * _Tissue_
  * _Age Stage_
  * _Specimen Fixation_
  * _Embedding Medium_
  * _Staining Protocol_
  * _Curation Status_: Choose either:
    * _In Preparation_: Use this status while still drafting the data.
    * _PI Review_: Use this status when your data is ready for internal review. 
    * _Submitted_: Use this status when your data is ready for Hub review. 
    * **Note:** Your data will **not** be viewable publicly until approved for _Release_ by the Hub. [For a complete description of the Curation Process, click here.](Curation-Workflow)
  * _Principal Investigator_
  * _Data Provider_
  * _Consortium_

* Scroll back up to the top of the page and click the _Submit_ button to save the record.

## Processing the CZI file

Once you have finished any internal review designated by your lab and you set the _Curation Status_ to _Submitted_, the CZI file will be added to the system queue for processing. 

The system runs a script every hour that looks in the queue and processes the CZI files there, which will take an additional 30 minutes per file. So it may take up to 1-2 hours for your CZI file to be processed and available in the viewer. The raw file is immediately available.

<!--
<a name="annotations"/>

## Adding Annotations

To add annotations to the processed CZI file:

* Go to the slide record and make sure you are logged in. 

* Scroll down to the "Images" section and click the "Annotations" button above the image you want to annotate.

images 

* Click the "Create Annotation" button and click and drag the part of the image you want to annotate.

images

A new small form appears: "New Rectangle Annotation".

images 

* Add a description, choose the appropriate anatomical term from the dropdown list and click Submit.
-->

<a name="delete"/>

## Deleting Histological Slide

To delete the Histological slide record, you must first delete the system-generated image.

* Go to the record you want to delete and make sure you are logged in.

* Scroll down to the "Images" section and click "Table Display" (a link to the right side of the section).

images 

* For each image, click the trashcan (delete) icon in the "Actions" column. A confirmation window will open - click "Confirm".

images 

* Once all the images in this table are deleted, scroll back up to the top of the record and click "Delete" in the record header.

chaise-delete-option.png

