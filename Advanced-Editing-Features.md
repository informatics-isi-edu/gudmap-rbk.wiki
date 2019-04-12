<!-- uncomment when generating PDF in Atom 
# Advanced Editing Features
-->
<!-- comment out when generating PDF in Atom -->
**[PDF version](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Advanced-Editing-Features.pdf)**


The following are some very useful features of editing in the Data Browser that can make data entry much faster and easier.

1. [Multi-create](#1-multi-create)
2. [Multi-edit](#2-multi-edit)
3. [Copy record](#3-copy-record)
4. [Bulk uploading your data files](#4-bulk-uploading-your-data-files)


## 1. Multi-create

Whenever you are on an editing form, you can click the plus sign or down arrow in the upper right corner to add duplicates of that form. 

![Screenshot of the multi-create buttons](wiki_images/advanced/multi-create-buttons.png)

- The plus sign will add a new record each time you click it.
- The down arrow will let you enter a number of records to create at once. The maximum is 200 records, but it's more manageable to do a smaller number at a time.

You can add many records at a time this way, but depending on the quality of your wireless connection, you might want to keep it to no more than 10 at a time. 

What's especially helpful is that when you click either button, the new entries it generates copies any field values from the last form appearing. This means that you can fill out any common field values (ie, Species, Age Stage, etc) and they will be carried over as you click the plus sign or down arrow. 

Here's a quick video demonstration:

<figure class="large">
    <div class="myvideo">
       <video  style="display:block; width:100%; height:auto;" autoplay controls loop="loop">
           <source src="wiki_images/advanced/advanced-features-multi-create-1.mp4" type="video/mp4" />
       </video>
    </div>
<figcaption>A nice movie format</figcaption>
</figure>

## 2. Multi-edit

  - Multi-record edit: Go to the search page, filter the list according to your criteria, then click edit at the upper right of the page.
    - Batch-copy under multi-record create/edit: click pencil next to the column name and enter the value you would like to apply to all records.

To edit multiple records at the same time - for example, if you want to make a change to a field across all of your experiments in a study - you can filter your search to display all of the records that you want to change (Go to Search > Gene Expression > Sequencing Data > Studies) in the Title filter type one of the words you know is in the title to pull it up. Click the eye for that Study to go to its detail page. Scroll down to the Experiments table and click `View More` to the right side of the table:

screenshot

This pulls up search results for just those Experiments. Then click `Edit` in the record header:

screenshot

This puts all of those records in editing mode at the same time. You can edit individual fields from here OR you can click the pencil icon to the left side of a row to add the same field value to all of them:

screenshot


## 3. Copy record

  - Copy: you can go to any individual record; click copy to create a new record based on the existing record that you are at.

Another useful feature is the ability to copy any record. This is a good idea if you need to create a new record but want to base it on an existing one. Just go to the record header of that record and click the `Copy` link. Note that the metadata models still apply, so if you copy an Experiment record, it will automatically be linked to the same Study of the original Experiment. But you can still choose a different Study. You can also actually create a new Study by clicking the down arrow in the Study field and then clicking plus sign on the modal window.

screenshots


## 4. Bulk uploading your data files

We have client tools available that can make the uploading of many or large files much easier than the browser method. This method is more involved in the sense that you need to download and install the tools once and set up your directory structure and file naming convention so that the tool can automatically relate the data files to the correct metadata records. But once it's set up you can submit your upload job for all of the files at once.

For more information, go to: [Bulk Upload with DERIVA Client Tools](Bulk-Upload-with-DERIVA-Client-Tools).



 
  
 