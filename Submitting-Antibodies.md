<sub>[<- Back to Documentation Home](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/)</sub>

This page provides instructions for adding antibody validation data to the GUDMAP/RBK Data Explorer.

Below are also links to other training and help materials available.

If you have any questions or feedback, please send them to your consortium's help email: [help@gudmap.org](mailto:help@gudmap.org) or [help@rebuildingakidney.org](mailto:help@rebuildingakidney.org)

* Submitting Antibodies/Antibody Validation documentation (below)
* [Webinar Slides](https://github.com/informatics-isi-edu/gudmap-rbk/blob/master/slides/GUDMAP-RBK-12112017-data_submission_workshop-antibodies.pptx?raw=true)
* [Webinar Replay (37:08)](https://youtu.be/3bQMSogtVY4)
* Tutorial Videos (Coming Soon)

# Schema Overview
![Antibody schema diagram](https://github.com/informatics-isi-edu/rbk-public/blob/master/wiki-images/antibody_schema.jpg)

The Antibody schema contains two main tables:
* Antibodies - general information about each antibody, similar to what might be found on the manufacturer's website.
* Antibody Tests - information about researchers' experience using each antibody.
Other related tables include:
* Antibody Media Files - images and other media files related to antibody tests (slide images, summary PDFs, etc.)
* Test Methods - descriptions of the methods used in antibody tests.
* Various vocabulary tables.

# Creating New Records

## 0: Join the `kidney-writers` group

If you haven't already done so, go to this link to join the group: [https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about](https://www.globus.org/app/groups/af0b4010-5b75-11e6-9575-22000aef184d/about)

You can find more details about this process at [Accessing GUDMAP and RBK Resources](Accessing-GUDMAP-and-RBK-Resources).

## 1: Enter the data browser

Go to [https://www.rebuildingakidney.org](https://www.rebuildingakidney.org) and select any option from the `Resources` menu (`Antibodies` will take you to the antibody search page, which you can use to find out if the antibody you're working on is already listed in our database).

## 2: Understand how selection menus work

Most of our data entry forms will include menus from which you'll choose from pre-defined values.
* Clicking on `select a value` will pop up a new window with selection options.
* Click the checkmark on the left of an option to select it.
* Click anywhere else in a row to see more information about that option.
* If none of the existing options is what you want, you can add a new one by clicking the `+` sign in the upper right-hand corner of the popup window.

## 3: Create an antibody record, if one doesn't exist already

- From the `Create` menu, select `Antibody`, then `Antibodies`.
- Fill in all the relevant data. Most of the fields should be self-explanatory.
- When finished, click `Submit Data` to save your new antibody test record.
- Once saved, you may go back to the record, log in and click 'Edit' to make changes to the record. Click 'Submit Data' to save them.
- Important notes:
    - At this time, all data saved is exposed to the public. We will soon be implementing a curation workflow that will put your submission through review before it is approved for public viewing.
    - If you are not finished with your submission, you may still save your work by clicking the 'Submit Data' button. Then you may go back to the record, log in and click 'Edit' to resume filling it out. Just realize that until the new curation workflow is implemented, the incomplete record will be exposed to the public.

## 4: Create an antibody test record.

From the `Create` menu, select `Antibody`, then `Antibody Tests`.
Fill in all the relevant data.
Click `Submit Data` to save your new antibody test record.

## 5: Add distribution terms to your antibody test record

Once you've clicked the `Submit Data` button, you can view your newly-created antibody test record. If you scroll to the bottom of the page, you'll see an empty section labelled `Distribution` (our term for cell types / anatomical regions relevant to this antibody test).
* Click `Add` in the `Distributions` section. This will bring up a `Create Antibody Test Distribution Record` form.
* Click `Select a value`
* Click the checkmark to the left of your desired distribution value.
* Click `Submit Data` to add the distribution.
* Repeat for as many distributions as desired.

## 5: Add any images or other media

Near the bottom of the newly-created antibody test record, you'll see empty sections labelled `Test Summary Sheets` (generally used for PDF summaries of the test) and `Test Images` (generally for slide images relevant to the test).

To add a test image:
* Click `Add` in the `Test Images` section. This will bring up a `Create Antibody Test Images Record` form.
* Click `Select a value`. This will bring up a `Choose Antibody Media Files` window.
* If the desired image has already been uploaded, select it from the choices in the `Choose Antibody Media Files` window.
* If your image has not yet been uploaded
    * Click the `+` at the top right-hand side of the `Choose Antibody Media Files` window. This will pop up a `Create Antibody Media Files Record` window.
    * Click on `Select File` to select a file from your workstation.
    * Fill in the other information on in that form.
* Click `Submit Data` to complete the upload
* Select your newly-uploaded image from the `Choose Antibody Media Files` window.
* Click `Submit Data` to link your image to the antibody test.

To add a test summary sheet, follow the same procedure, but start from the `Test Summary Sheets` section.

## 6. Add additional tests

If you've done several tests that are mostly the same (e.g., two tests that differ only by media type and outcome), you can save time by copying an existing test and modifying it.

* Start at the record you want to copy.
* Click `Copy` at the top of the page (if you don't see the `Copy` button, you're probably not logged in).
* Make the desired changes to the new record and click the `Submit Data` button.
