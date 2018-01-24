<sub>[<- Back to Documentation Home](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/)</sub>

This page provides instructions for adding antibody validation data to the GUDMAP/RBK Data Explorer.

If you have any questions or feedback, please send them to your consortium's help email: [help@gudmap.org](mailto:help@gudmap.org) or [help@rebuildingakidney.org](mailto:help@rebuildingakidney.org)

* [Submitting Antibodies/Antibody Validation documentation (below)](#toc)
* [Webinar Slides](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/slides/GUDMAP-RBK-12112017-data_submission_workshop-antibodies.pptx?raw=true)
* [Webinar Replay 12/11/2017 (37:08)](https://youtu.be/3bQMSogtVY4)
* Tutorial Videos (Coming Soon)

<a name="toc"/>

##### Table of Contents for Submitting Antibody Tests documentation 
[Overview](#overview)  
[Schema](#schema)  
[Are you in the `kidney-writers` group?](#globus)  
[Search for the antibody you're working on](#search-antibody)   
[If you cannot find the antibody, create a new antibody record](#create-antibody)    
[Create your new antibody test record (Required)](#create-antibody-test)  
[Add distribution terms](#distribution)   
[Add test summary sheets and images (Required)](#test-results)   
[Add additional tests by copying](#copy)   

<a name="overview"/>

## Overview

Adding antibody validation data involves the following steps:

* Make sure you are in the correct Globus authentication group, [kidney-writers](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Submitting-Protocols#1-join-the-kidney-writers-group), and that you are logged in.
* Search that antibody data already exists for your test.
* If it doesn't, then create an antibody record.
* Create an antibody test record.
* Add distribution terms to your antibody test record.
* Add any images or other media.
* Add a test summary sheet.
* You may also 'bulk add' several test records if they are similar (ie, only the media type and outcome are different).

<a name="schema"/>

## Schema

![Antibody schema diagram](https://github.com/informatics-isi-edu/rbk-public/blob/master/wiki-images/antibody_schema.jpg)

The Antibody schema contains two main tables:
* Antibodies: General product information about each antibody, similar to what might be found on the manufacturer's website.
* Antibody Tests: Information about researchers' experience using each antibody.

Other related tables include:
* Antibody Media Files: Images and other media files related to antibody tests (slide images, summary PDFs, etc.)
* Test Methods: Descriptions of the methods used in antibody tests.
* Various vocabulary tables.

<a name="globus"/>

## Are you in the `kidney-writers` group? (Required)

If you haven't already done so, go to this link to join the group: [https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about)

Once you are approved, you will have editing access to the Data Browser.

You can find more details about this process at [Accessing GUDMAP and RBK Resources](Accessing-GUDMAP-and-RBK-Resources).

<a name="search-antibody"/>

## Search for the antibody you're working on

* Go to [https://www.rebuildingakidney.org](https://www.rebuildingakidney.org) and in the top navigation, click `Resources` and then select `Antibody Validation`.

* In the top navigation bar, click `Search`, select `Antibody`, then `Antibodies`. 

* This will take you to the antibody search page, which you can use to find out if the antibody you're working on is already listed in our database. Start typing the name of the antibody in the search field or use the filtering sidebar on the left to narrow down the results.

![Screenshot of antibodies search page](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-search-page.png)


* If your antibody is there, you can go ahead and [create the antibody test record](#create-antibody-test). If not, move on to the next step below.

<a name="create-antibody"/>

## If you cannot find the antibody, create a new antibody record

* Click the `+ Create` button. 

![Screenshot of the Create button](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/general-record-header-create.png)

  Alternatively, from the navigation bar, click the `Create` link, select `Antibody`, then `Antibodies`.
  
  The `Create Antibodies Record` form opens in a new browser tab.
  
  ![Screenshot of the Create Antibodies form](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/create-antibody.png)
  
* Select the values for each relevant field. The **required** fields are:
  * _Company ID_ 
  * _Catalog Number_
  * _Host Species_
  * _Protein Target_: Note that this list comes from the NCBI Gene List and should include all proteins. Also, you will soon be able to search on synonyms. 
  * _Curation Status_: Choose either
    * _In Preparation_ (still drafting), 
    * _PI Review_ (ready for internal approval), or 
    * _Submitted_ (ready for Hub review). Your data will **not** be viewable publicly until approved for _Release_ by the Hub. [For a complete description of the Curation Process, click here.](Curation-Workflow)
  * _Consortium_: Make sure you indicate whether this is from the RBK or GUDMAP Consortium.
  
* When finished, click `Submit Data` to save your new antibody record. You can now close this tab.
  
<a name="create-antibody-test"/>

## Create your new antibody test record (Required)

* From the navigation bar, click the `Create` link, select `Antibody`, then `Antibody Test`. The `Create Antibody Test Record` form appears in a new browser tab.

![Screenshot of the Create Antibody Test Record form](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/create-antibody-test.png)

* Select the values for each relevant field. The required fields are:
  * _Antibody Product ID_
  * _Protein Target_: Note that this list comes from the NCBI Gene List and should include all proteins. Also, you will soon be able to search on synonyms. 
  * _Curation Status_: Choose either
    * _In Preparation_ (still drafting), 
    * _PI Review_ (ready for internal approval), or 
    * _Submitted_ (ready for Hub review). Your data will **not** be viewable publicly until approved for _Release_ by the Hub. [For a complete description of the Curation Process, click here.](Curation-Workflow)
  * _Principal Investigator_: Choose the name of your project's contact PI.
  * _Consortium_: Make sure you indicate whether this is from the RBK or GUDMAP consortium.
  
* Note: If you are creating multiple antibody test records, you may click the `+` button (under the `Submit Data` button) to copy over the record form. Each time you click `+` will display a copy of the most recent form that you can edit as needed.

![Screenshot of the multiple antibody test records](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/create-antibody-test-batch.png)
  
* When finished, click `Submit Data` to save your new antibody test record(s).

![Screenshot of the finished antibody test record](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-test-example-base.png)

* If you are not finished with your submission, you may still save your work by clicking the `Submit Data` button. Then you may go back to the record, log in and click `Edit` to resume filling it out. 

![Screenshot of the Edit button](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/general-record-header-edit.png)

<a name="distribution"/>

## Add distribution terms to your antibody test record

* Scroll to the bottom of the antibody test record until you see a section labelled `Distribution`. This is our term for cell types / anatomical regions relevant to this antibody test.

![Screenshot pointing out the Distribution section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-test-example-distribution.png)

* Click `Add` in the `Distributions` section. 

![Screenshot pointing out the Add link in the Distribution section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-test-example-distribution-add.png)

  This will bring up a `Create Antibody Test Distribution Record` window.

![Screenshot of Create Distribution form](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-test-example-distribution-choose.png)

* Start typing the anatomical term in the search term to narrow your results.

![Screenshot of searching for distribution terms](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-test-example-distribution-search.png)

* Click `Select a value`
* Click the checkmark to the left of your desired distribution value.
* Click `Submit Data` to add the distribution.
* Repeat for as many distributions as desired.

<a name="test-results"/>

## Add test summary sheets and images (Required)

Near the bottom of the newly-created antibody test record, you'll see empty sections labelled `Test Summary Sheets` for PDF summaries of the test, and `Test Images` for slide images relevant to the test.

![Screenshot of Test Summary Sheets and Test Images sections](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-test-example-media-files-sections.png)

To add a test-related files:

* Click `Add` in the `Test Images` or `Test Summary Sheets` section. 

![Screenshot of Add links](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-test-example-files-add.png)

  This will bring up the `Choose Antibody Media Files` window.
  
![Screenshot of the Choose Antibody Media Files window](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-choose-media-files.png)

* If the desired file has already been uploaded, select it.

* If not, upload your file:

    * Click the `+` at the top right-hand side of the `Choose Antibody Media Files` window. 
    
    ![Screenshot of the add button in the Choose Antibody Media Files window](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-choose-media-files-add.png)
    
    This will open a `Create Antibody Media Files Record` page in a separate browser tab.
    
    ![Screenshot of the Create Antibody Media Files window](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-create-media-files.png)
    
    * Click on `Select File` to select a file from your computer. Either an image file if you're adding a test image or a PDF for the test summary.
    
    ![Screenshot of the Select File button in the Create Antibody Media Files window](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-create-media-files-select.png)
    
    * Fill in the rest of the fields on the form. Required fields are:
      * _Principal Investigator_: Choose the name of the contact PI for your project. If their name isn't available, please contact the Hub.
      * _Curation Status_: Choose either
        * _In Preparation_ (still drafting), 
        * _PI Review_ (ready for internal approval), or 
        * _Submitted_ (ready for Hub review). Your data will **not** be viewable publicly until approved for _Release_ by the Hub. [For a complete description of the Curation Process, click here.](Curation-Workflow)
      * _Data Provider_: This is your lab's institution. If you need to add an institution, please contact the Hub.
      * _Consortium_: Make sure you indicate whether this is from the RBK or GUDMAP consortium.
      * _Description_: This is not required - however, this field is useful for test images if you want to describe what different colors represent, etc.

* Click `Submit Data` to complete the upload.

* Go back to the browser tab of your Antibody Test Record and select your newly-uploaded image from the `Choose Antibody Media Files` window.

* Click `Submit Data` to link your image or PDF to the antibody test. Note you may need to refresh the page to see the results.

<a name="copy"/>

## Add additional tests by copying

If you've done several tests that are mostly the same (e.g., two tests that differ only by media type and outcome), you can save time by copying an existing test and modifying it.

* Start at the record you want to copy.

* Click `Copy` at the top of the page (if you don't see the `Copy` button, you're probably not logged in).

![Screenshot of the Copy button](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/antibody-test-example-base-copy.png)

* Make the desired changes to the new record and click the `Submit Data` button.