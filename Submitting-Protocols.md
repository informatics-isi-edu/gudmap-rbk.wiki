<sub>[<- Back to Documentation Home](https://github.com/informatics-isi-edu/rbk-public/wiki/)</sub>

This page provides instructions for adding protocols to the RBK Data Explorer, based on the Nature Protocols format.

***

Videos coming soon.

***

## Overview

Adding a protocol involves the following stages:

* Make sure you are in the correct authentication group, `kidney-writers`, and that you are logged in.
* Create the base protocol. This is the heart of the protocol and is based on the _Nature_ protocol format.
* Add related records such as Subjects, Keywords and Authors
* (Optional) Add Figures (related images or videos) and embed them in the base protocol.

## 0. Join the `kidney-writers` group. 
* Go to this link to join the group: https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about

You can find more details about this process at [Accessing GUDMAP and RBK Resources](Accessing-GUDMAP-and-RBK-Resources).

## 1. Create the basic Protocol Record

- Starting within the Data Browser ([the protocols section](https://www.rebuildingakidney.org/chaise/search/#2/Protocol:Protocol)), make sure you are logged in (click "Log In").
- In the navigation bar at the top of the page, click "Create", then "Protocol" and choose "Protocol" again. An empty Protocol Record appears.
- Fill in the fields. Note that fields marked with a red asterisk are required. Text fields accept Markdown, a simple markup language used by GitHub and elsewhere. This allows you to add formatting to your text. For more information go to <https://guides.github.com/features/mastering-markdown/>.
- When finished, scroll back to the top of the page and click "**Submit Data**". Your initial protocol record is created.

### Base protocol fields:
The protocol should have the following sections. You can take a look at [RBK Existing Protocols](https://www.rebuildingakidney.org/chaise/search/#2/Protocol:Protocol) for examples.
  * **Title (*)**
  * **Abstract (*)**
  * Introduction
  * Reagents
  * Equipment
  * **Procedure (*)**
  * Timing
  * Trouble Shooting
  * Anticipated Results
  * References
  * Associated Publications

(*) : Required

## 2. Add Protocol Author(s)
- From your new protocol record, scroll down until you see the section "Protocol Authors".
- Click the "Add" link in the upper right corner of the "Protocol Authors" section. A new tab opens to "Create Protocol Author Record". (Note: You can click the "+" sign to add one or more author forms on the same screen)
- In the "Correspondence Author" field, select 'false' or 'true' to indicate whether this author is the contact person for this protocol.
- In the "Author" field, search for the person you want to add. If the person appears, click the check mark to select them.
- If no results are found, click the "+" button to create a new author record. A new tab appears.
- Add the author's full name and email address at the minimum.
- Click **Submit Data**. The new record has now been created. You may close this tab.
- Go to the previous tab and the new person record will appear in the results now. Click the checkmark to select it.
- Click **Submit Data** to add the person as a protocol author. A new Protocol Author record has been created. You may close this tab now.
- Go back to the base Protocols tab and you will see the new author(s) appear in the Protocol Author's section.

## 3. Link to subject terms

- From the base protocol record, click "Show All Related Records" (If you only see a link for "Hide Empty Related Records" skip this step)
- Scroll down until you see the section "Protocol Subject"
- Click the "Add" link in the upper right corner of the "Protocol Subject" section. A new tab opens "Create Protocol Subject Record"
- We would like at least three subject terms for each protocol (the full list is available at <https://www.rebuildingakidney.org/chaise/search/#2/Protocol:Subject>). Click the plus icon under "Submit Data" twice to display two other subject term forms.
- In the first "Subject Term" field, click the dropdown field "Select a value".
- Scroll through the list to find one of the subject terms you want to use. You may also start typing a term in the search box to narrow the results. 
- Click the checkmark icon in the "Actions" column for the desired subject term. Repeat for each subject terms form.
- When finished, click "Submit Data" in the upper right corner to save your data.
- Once saved, you may go back to the record, log in and click 'Edit' to make changes to the record. Click 'Submit Data' to save them.
- Important notes:
    - At this time, all data saved is exposed to the public. We will soon be implementing a curation workflow that will put your submission through review before it is approved for public viewing.
    - If you are not finished with your submission, you may still save your work by clicking the 'Submit Data' button. Then you may go back to the record, log in and click 'Edit' to resume filling it out. Just realize that until the new curation workflow is implemented, the incomplete record will be exposed to the public.

## 4. Link to keywords

This is similar to linking subject terms, however you also have the option to create new keywords.

- From your new protocol record, click "Show All Related Records" (If you only see a link for "Hide Empty Related Records" skip this step)
- Scroll down until you see the section "Protocol Keyword"
- Click the "Add" link in the upper right corner of the "Protocol Keyword" section. A new tab opens "Create Protocol Keyword Record"
- To add more than one keyword, click the plus icon under "Submit Data" to display more keyword forms.
  You can view existing keywords at <https://www.rebuildingakidney.org/chaise/search/#2/Protocol:Keyword>
- In the first "Keyword Term" field, click the dropdown field "Select a value".

### 4.a Linking to an existing keyword
- Scroll through the list to find a keyword you want to use. You may also start typing a term in the search box to narrow the results. 
- Click the checkmark icon in the "Actions" column for the desired keyword. Repeat for each keywords form.

### 4.b Creating new keyword
- If you could not find your keyword, click the plus sign (+) icon in the upper right corner. A new tab called "Create Keyword Record" appears. Enter the term and (optionally) a description and then click "Submit Data"

- When finished, click "Submit Data" in the upper right corner. You will see a "success" notification. Click this tab and return to the protocol record tab.

## 5. Adding and embedding Figures (images, videos, other files)

Note: The 'Figures' section was primarily intended for adding images to a protocol but is also useful for videos or other supplemental files. For simplicity, we'll refer to image files below.

The process of adding image files to a protocol is two-fold: you add the file to the Figures section and then embed it where desired in the base protocol.

### 5.a Add a Figure record

1. Navigate to the protocol where you want to add the figure, make sure you are logged in and click "Show Related Records" if necessary.
2. Scroll down to the *Figures* section and click **Add**. A new tab appears with a form
image

5. Fill in the fields and then upload your figure in the *URI* field by clicking **Submit File**, navigating to your file and clicking **Open**. Save the record by clicking "Submit Data"
image

6. The figure now appears in the _Figures_ section. 

image

### 5.b Embed figure in the protocol

1. In the _Figures_ section, copy the _URI_ field (the link to the image on our system).
image
2. Scroll back up to the top of the protocol and click **Edit**.
image
3. In the desired field, use the following Markdown format (similar to a markdown link but with an exclamation point at the beginning):

`![alt text](URI-of-image-you-copied-in-step#7)`

image

## 6. Deleting protocols

Before you can delete a protocol, you must first delete any linked records. This means 'un-linking' the keywords, subject terms and authors.

0) Navigate to the protocol you wish to delete and log in.
1) Scroll down below the base protocol until you see the 'Protocol Subject', 'Protocol Keywords', 'Protocol Authors' and 'Figures' sections.

![Records sections](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections.png)

2) For the 'Protocol Subject' and 'Protocol Keywords'sections, click "Edit" in the upper right corner of the section. Then click the "x" icon in the Actions columns to delete (un-link) each and every record in that section.

![Choose Edit](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections-choose-edit.png)

![Un-link Subject](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections-unlink-subject.png)

3) For the 'Protocol Authors' and 'Figures' section, click the 'garbage can' icon to delete each and every record in that section.

![Delete authors](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-record-sections-unlink-authors.png)

4) Once all of the related records are deleted, scroll back up to the top of the protocol and click the "Delete" link.

![Delete base protocol](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/wiki_images/submitting-data/chaise-delete-option.png)

