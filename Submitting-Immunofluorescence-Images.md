<sub>[<- Back to Documentation Home](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/)</sub>

This page provides instructions for adding antibody validation data to the GUDMAP/RBK Data Explorer.

Below are also links to other training and help materials available.

If you have any questions or feedback, please send them to your consortium's help email: [help@gudmap.org](mailto:help@gudmap.org) or [help@rebuildingakidney.org](mailto:help@rebuildingakidney.org)

* Submitting Immunofluorescence Images documentation (below)
* [Webinar Slides](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/slides/GUDMAP-RBK-12132017-data_submission_workshop-if.pptx?raw=true)
* [Webinar Replay (30:41)](https://youtu.be/UrG8vnBE1YQ)
* Tutorial Videos (Coming Soon)

<a name="toc"/>

##### Table of Contents 
[Overview](#overview)  
[Schema](#schema)  
[Are you in the `kidney-writers` group?](#globus)  
[Create the base IF Slide Record](#create-slide)   
[Add genes, expression regions and antibodies](#antibodies-genes)   
[Add video](#video)
[Reviewing and submitting data](#reviewing)   
[Deleting data](#delete)  


<a name="overview"/>

## Overview

To add immunofluorescence slides to the Data Browser, you'll first add a base "Slide Record" with basic metadata and the image file. Then you'll also have the option of linking other data to this record: genes, expression regions, antibodies and videos.

<a name="schema"/>

## Schema

The following represents how different tables in the Data Browser are related in order to form the Immunofluorescence data record.

![Screenshot of IF slide record form](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/if-schema.jpg)

<a name="globus"/>

## Are you in the `kidney-writers` group?

If you haven't already done so, go to this link to join the group: [https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about)

You can find more details about this process at [Accessing GUDMAP and RBK Resources](Accessing-GUDMAP-and-RBK-Resources).

<a name="create-slide"/>

## Create the IF slide record (Required)

* Go to [https://www.rebuildingakidney.org/chaise/recordedit/#2/Immunofluorescence:Slide](https://www.rebuildingakidney.org/chaise/recordedit/#2/Immunofluorescence:Slide). (You may also go to the top navigation bar, click `Create` then `Immunofluorescence Images`.)

  Note that you can also access this from the GUDMAP site - [https://beta.gudmap.org/chaise/recordedit/#2/Immunofluorescence:Slide](https://beta.gudmap.org/chaise/recordedit/#2/Immunofluorescence:Slide) - either URL points to the same database.
  
  The Create form appears.
  
  ![Screenshot of IF slide record form](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/if-slide-record-form.png)
  
  * Select the values for each relevant field. The **required** fields are listed, but the more fields you fill out the easier the data is to find:
    * _Name_: Please use a short descriptive name to help users understand what the image represents.
    * _Download Link_: Upload the slide image.
    * _Slide Type_: Choose whether this slide is wholemount or a section.
    * _Curation Status_: Choose either
      * _In Preparation_: Use this status while still drafting the data.
      * _PI Review_: Use this status when your data is ready for internal review. 
      * _Submitted_: Use this status when your data is ready for Hub review. 
      * **Note:** Your data will **not** be viewable publicly until approved for _Release_ by the Hub. [For a complete description of the Curation Process, click here.](Curation-Workflow)
    * _Principal Investigator_: Choose the name of your project's contact PI.
    * _Data Provider_: Choose the lab/institution associated with this data.
    * _Consortium_: Make sure you indicate whether this is from the RBK or GUDMAP consortium.

* Scroll back up to the top of the page and click the _Submit_ button to save the record.

<a name="antibodies-genes"/>

## Adding genes, expression regions and antibodies (Optional)

Once you have the basic Slide record, scroll down further to view other types of data you may associate (link) with the slide: Genes, Expression Regions and Antibodies. For each section, the procedure is basically the same: 

* View the Slide record you want to add info to (click _Search_ > _Gene Expression Data_ > _Immunofluorescence Slides and Video_, search for your record and click the eye icon in the _Actions_ column to View).

  ![Clicking the eye icon to view](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/if-viewing.png)
  
* Make sure you are logged in.
* Scroll down to the section you want to add information for and click _Add_ on the right side of the page.

![Clicking the Add link of the gene section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/if-add-link.png)

* Search for existing data and select it (you may select multiple values).

* Click the _Submit Data_ button.

![Choose Genes window](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/if-search-select.png)

<a name="video"/>

## Adding video (Optional)

* Scroll down to the **Slide Videos** section and click the _Add_ link on the right side of the page.

![Create Slide Video Record form window](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/if-add-link-video.png)

* Fill out the **Create Slide Video Record** form. 

![Create Slide Video Record form window](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/if-create-slide-video-record.png)

* Upload your video file by clicking on the _Select File_ button in the _Download Link_ field. **Note: At this time, please submit mp4 file format. This allows users to view the movie in the browser window.** For best results, use 16:9 aspect ratio and high resolution (ideally 1080p).

![Download link](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/if-create-slide-video-record-download.png)


* Click the _Submit Data_ button.


<!--
<a name="expression"/>

## Add expression regions (Optional)

<a name="genes"/>

## Add genes (Optional)

<a name="video"/>

## Add video (Optional)

-->

<a name="reviewing-submitting"/>

## Reviewing and submitting data (Required)

**Note: By the time the new GUDMAP site launches in April, there will be dashboards and email notifications to make this process more straightforward. In the meantime, here is how a project's PI or designated reviewer can find their project's data with a Curation Status of "PI Review"**

* Determine the data type (In this case, it would be 
  'Immunofluorescence Images and Videos")
* Go to the Data Browser and search by data type. In this case, you would click _Search_ > _Gene Expression_ > _Immunofluorescence Images and Videos_
* Make sure you are logged in.
* In the faceting sidebar on the left, scroll to **Curation Status** and choose _PI Review_. Note: Keep in mind that the data submitter may have forgotten to set the Curation Status field, in which case the status would still be _In Preparation_.
* In the faceting sidebar, scroll to **Principal Investigator** and choose your project's PI. 
  Now you should see the data you need to review.

<a name="delete"/>

## Deleting data

To delete an IF Slide record:

* Scroll down the record to the sections for Genes, Expression Regions, Antibodies and Videos.
* In each of these sections, unlink the entries by clicking the 'x' icon in the _Actions_ columns.

![Unlink Gene](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/if-unlink-gene.png)

* Once all of the related records have been unlinked (deleted), then scroll up to the top of the record and click _Delete_.

![Delete button](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-delete-option.png)
