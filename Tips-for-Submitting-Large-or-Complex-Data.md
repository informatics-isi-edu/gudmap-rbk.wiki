<!-- uncomment when generating PDF in Atom 
# Submitting Sequencing Data
-->
<!-- comment out when generating PDF in Atom -->
**[PDF version](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Submitting-Sequencing-Data.pdf)**


Table of content:
TBD

We recommend that you first go through the page [Submitting Sequencing Data](Submitting-Sequencing-Data) for full details about the process, including the overall metadata model. The following is a more concise version with helpful for shortcuts if you are planning to submit data with many Studies, Experiments and/or Replicates (what are these? LINK).

We also recommend reading [Advanced Editing Features](Advanced-Editing-Features) for more details about certain features mentioned below that make the data entry process much faster and efficient.

Before you begin, it will be very helpful to consider an Internal ID convention for your Specimen, Study and Experiment records, especially if you will be using batch upload. This makes it easier to go back and find 

### 1. Create Specimen metadata: 

For each slide of tissue used in your sequencing experiments, you will need to create a corresponding Specimen record. Create your Specimen records now and note the RID numbers so you can link them to your Sequencing data later.

  - Use multi-create to create batches of specimen for each slide of tissue (up to 10 records at a time is recommended according to your network strength). Use your internal_ID to keep track of them. This is done by going do a specimen search page, then click create. Click the plus sign or the down arrow to duplicate records. 
  - Add Anatomical Source to Specimen. Here's the fast way to add the same Anatomical Source to multiple Specimen records:
      1. Go to _Search > Anatomy Terms > Faceted Search_ in the menu. 
      2. Search or Filter to find the anatomical source and click its eye icon
      3. Click `Specimens` in the right Content sidebar or scroll down to that section, then click `Add` to the right of the table.
      4. In this window, you can filter or search for your Specimens, check their boxes, click Submit and now they will be associated with this Anatomical Term. 

### 2. Create Sequencing metadata

From our metadata model (LINK), the "base" record is a Study. Each Study has one or more Experiments (which groups the methods, protocols, tissues used), each Experiment has one or more Replicates (which describes the tissues themselves) and each Replicate is linked to a Specimen, TBD and the data files. 

  - Create a Study
  - On the Study detail page, go to the Experiment section and click `Add`. In the edit page, create many experiments together. 
  - Create batches of replicates: 2 options
     - Go to individual Experiment, locate Replicate section, then click add. Create all replicates per experiment at once. This option will prefer the experiment linkage. 
     - From the navbar, click create -> Sequencing Data -> Replicate. Create as many replicates as you want, but you will have to specify the Experiment linkage yourself. 

### 3. Upload Files

At this point, you can go to the Files section of a Replicate, click `Add` and multi-create many Files which you can upload at the same time although there are limits depending on how strong and stable your network is. 

But if you have many files or some large files to upload, it will be much more efficient to use our client tools on the command-line.

You can find the documentation on Batch Uploading here. The major steps are:

- Follow the instruction on how to create a folder structure and name your files. 
- Then download the software and follow the instructions to submit an upload job for all of the files. 

If you named your directories and files correctly, they will now be associated with the proper Replicate records.


