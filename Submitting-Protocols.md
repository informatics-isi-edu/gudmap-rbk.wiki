<sub>[<- Back to Documentation Home](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/)</sub>

This page provides instructions for adding protocols to the GUDMAP/RBK Data Explorer, based on the _Nature Protocols_ format.

If you have any questions or feedback, please send them to your consortium's help email: [help@gudmap.org](mailto:help@gudmap.org) or [help@rebuildingakidney.org](mailto:help@rebuildingakidney.org)

* Submitting Protocols documentation (below)
* [Webinar Slides](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/slides/GUDMAP-RBK-12062017-data_submission_workshop-protocols-final.pptx?raw=true)
* [Webinar Replay (41:12)](https://youtu.be/n-Z8O-ldoyk)
* Tutorial Videos (Coming Soon)

##### Table of Contents for Submitting Protocols documentation  
[Overview](#overview)  
[Notes (Read This First)](#notes)  
[Are you in the `kidney-writers` group?](#globus)  
[Create the base Protocol Record (Required)](#base-record)  
[Add Subject Terms (Required)](#subjects)  
[Add Keywords (Required)](#keywords)  
[Add Protocol Authors (Required)](#authors)  
[Add Figures (images/videos)](#figures)  
[Embed Figure in the Protocol](#embed)  
[Editing Protocols](#editing)  
[Deleting Protocols](#deleting)  

<a name="overview"/>

## Overview

Adding a protocol involves the following steps:

*  Make sure you are in the correct Globus authentication group, [kidney-writers](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Submitting-Protocols#1-join-the-kidney-writers-group), and that you are logged in.

* [Create the base protocol](#base-record). 

* Add at least one of each of these records: 

    * [Subject Terms](#subjects) 
    * [Keywords](#keywords) 
    * [Authors](#authors)
* (Optional) [Add Figures (related images or videos)](#figures) and [embed them](#embed) in the base protocol.

In addition you may need to:

* [Edit a protocol](#editing)
* [Delete a protocol](#deleting)

<a name="notes"/>

## Notes (Read This First)

* When we talk about the Data Browser, we refer to the RBK/GUDMAP data repository pages with the blue header saying "RBK/GUDMAP Resources" that look like this:

![Screenshot of typical Data Browser header](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/data-browser-header.png)

* **GUDMAP and RBK share the same Data Browser** which allows for the best inter-linking between the both consortiums' data. 

* You can access the Data Browser by going to **either** [beta.gudmap.org](https://beta.gudmap.org) or [www.rebuildingakidney.org](https://www.rebuildingakidney.org) and clicking the data links under _Resources_.

* If you are logged in but don't see the records that you expect, click _Show All Related Records_.

* When adding related records, you may need to refresh the page after submitting to see your results.

<a name="globus"/>

## Are you in the `kidney-writers` group? (Required)

If you haven't already done so, go to this link to join the group: https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about

You can find more details about this process at [Accessing GUDMAP and RBK Resources](Accessing-GUDMAP-and-RBK-Resources).

<a name="base-record"/>

## Create the base Protocol Record (Required)

* Go to [the protocols section](https://www.rebuildingakidney.org/chaise/search/#2/Protocol:Protocol), and log in.

* In the record header, click _Create_.

![Screenshot pointing to the "Create" link in the record header](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-create-option.png)

Note that you can also go to _any_ Data Browser page and click _Create_ in the navigation bar (blue bar at top) and choose _Protocol_, then _Protocol_ again.

* Fill in the fields. Note that the following fields marked with a red asterisk are required: (You can format text using Markdown. [Find more information about formatting your larger text fields here](Formatting-with-Markdown).)

  * _Title_: Please provide a concise but informative title that describes the protocol to unfamiliar users.
  * _Abstract_: Add a short paragraph describing the protocol further
  * _Procedure_: Enter the actual steps to perform the protocol.
  * _Data Provider_: This is your lab's institution. If you need to add an institution, please contact the Hub.
  * _Curation Status_: Use the following table to determine the status you should use:

| Use this Curation Status: | When you are:                                                                                                                      |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| _In Preparation_            | still working on your data submission (this is the default). Not viewable by the public.                            |
| _PI Review_                 | ready for your PI (or designated reviewer) to review and approve your work. Not viewable by the public.             |
| _Submitted_                 | ready for the Hub/Biocurator to review it. Not viewable by the public. |

[For a complete description of the Curation Process, click here.](#)

Note: once the Hub has performed internal review for quality control, they will change the status to "Release" and **the record will finally be viewable by the public**.

* When finished, scroll back to the top of the page and click _Submit Data_.

<a name="subjects"/>

## Add Subject Terms (Required)

Although only one Subject Term is required for a protocol, we **highly recommend adding two or three** to make your protocol easier to search.

* From the base protocol record you just created, scroll down until you see the section "Protocol Subject"

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections.png)

* Click the "Add" link in the upper right corner of the "Protocol Subject" section. 

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections-choose-add.png)

* In the modal window, scroll through the list or start typing a term in the search box to narrow the results. 

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-search-and-select.png)

* Click the checkboxes of your desired subject terms.

* When finished, click _Submit_ in the upper right corner to save your data.

* Repeat for each subject term you wish to add.

<a name="keywords"/>

## Add Keywords (Required)

The process for adding Keywords is basically the same as for Subject Terms. 

Although only one Keyword is required for a protocol, we **highly recommend adding two or three** to make your protocol easier to search.

* If you need **to add a keyword, send email to Todd Valerius** at [todd@valeriuslab.org](mailto:todd@valeriuslab.org). Please make sure you've searched the existing list before requesting a new term.

* From the base protocol record, scroll down until you see the section "Protocol Keyword"

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections.png)

* Click the "Add" link in the upper right corner of the "Protocol Keyword" section. 

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections-choose-add-keywords.png)

* In the modal window, scroll through the list or start typing a term in the search box to narrow the results. 

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-search-and-select-keywords.png)

* Click the checkboxes of your desired keywords.

* When finished, click _Submit_ in the upper right corner to save your data.

<a name="authors"/>

### Add Protocol Authors (Required)

* From your new protocol record, scroll down until you see the section "Protocol Authors".

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections-authors.png)

* Click the "Add" link in the upper right corner of the "Protocol Authors" section. 

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections-author-add.png)

The 'Create Protocol Author Record' tab appears.

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-create-author-record.png)

* Fill out the fields. 

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-create-author-record-req-fields.png)

* In the _Correspondence Author_ field, select 'false' or 'true' to indicate whether this author is the contact person for this protocol.

* In the _Author_ field, click "Select a value". In the modal window, Search for the person you want to add and select them.

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-choose-person.png)

* If you cannot find the author, click the "+" button to create a new author record. 

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-add-person.png)

A "Create Person Record' tab appears.

![Screenshot of related records section](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-create-author-record.png)

- Add the author's full name and email address at the minimum.
- Click **Submit Data**. Close this tab.
- Go to the previous tab and click the checkbox to select the new author.
- Click **Submit Data** to add the person as a protocol author. Close this tab.
- Go back to the base Protocols tab and you will see the new author(s) appear in the Protocol Author's section.

<a name="figures"/>

## Add Figures (images/videos)

Note: The 'Figures' section was primarily intended for adding images to a protocol but is also useful for videos or other supplemental files. For simplicity, we'll refer to image files below.

The process of adding image files to a protocol is two-fold: you add the file to the _Figures_ section and then embed it where desired in the base protocol.

* Navigate to the protocol where you want to add the figure, make sure you are logged in and click _Show Related Records_ if necessary and scroll down to the _Figures_ section.

* Scroll down to the _Figures_ section and click **Add**. A new tab appears with a form.

![Screenshot of clicking to add a figure](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-add-figures.png)

* Fill in the fields and then upload your figure in the _URI_ field by clicking **Submit File**, navigating to your file and clicking **Open**. 

![Screenshot of clicking to upload a figure file](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-upload-figures.png)

* Save the record by clicking _Submit Data_. Your figure now appears in the _Figures_ section. 

<a name="embed"/>

### Embed Figure in the Protocol

Note you can only embed an image file. For video files, you may only add a link to the URI for the figure (for information on how to add a link, see [Formatting with Markdown](Formatting-with-Markdown)).

* In the _Figures_ section, copy the _URI_ field (the link to the image on our system).

![Screenshot displaying where to copy the URI](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-copy-uri.png)

* Scroll back up to the top of the protocol and click **Edit**.

![Screenshot of Edit link in record header](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-edit-option.png)

* In the desired field, use the following Markdown format (similar to a markdown link but with an exclamation point at the beginning):

`![alt text](URI-of-image-you-uploaded)`

![Example of Markdown markup for embedding a figure](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-embed-figures.png)

* Your figure now appears in the text field.

![Results of markup](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-figure-appears.png)

<a name="editing"/>

## Editing Protocols

To edit a protocol, simply navigate to the protocol, make sure you are logged in, and then click "Edit" in the record header.

![Screenshot of Edit link in record header](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-edit-option.png)

<a name="deleting"/>

## Deleting Protocols

Before you can delete a protocol, you must first delete any linked records. This means 'un-linking' the keywords, subject terms and authors.

* First, make sure you navigate to the protocol you wish to delete and are logged in.

* Scroll down below the base protocol until you see the 'Protocol Subject', 'Protocol Keywords', 'Protocol Authors' and 'Figures' sections.

![Records sections](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections.png)

* For the 'Protocol Subject' and 'Protocol Keywords' sections, click _Edit_ in the upper right corner of the section. Then click the "x" icon in the Actions columns to delete (un-link) each and every record in that section.

![Choose Edit](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections-choose-edit.png)

![Un-link Subject](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections-unlink-subject.png)

* For the 'Protocol Authors' and 'Figures' sections, click the 'garbage can' icon to delete each and every record in that section.

![Delete authors](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections-unlink-authors.png)

* Once all of the related records are deleted, scroll back up to the top of the protocol and click the "Delete" link.

![Delete base protocol](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-delete-option.png)

