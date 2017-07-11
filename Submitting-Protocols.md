<sub>[<- Back to Documentation Home](https://github.com/informatics-isi-edu/rbk-public/wiki/)</sub>

This page provides instructions for adding protocols to the RBK Data Explorer, based on the Nature Protocols format.

## 0. Join the `kidney-writers` group. 
* Send an email request to [rbk-ops@rebuildingakidney.org](mailto:rbk-ops@rebuildingakidney.org). After you are approved, an invitation to join the `kidney-writers` group will be emailed to you via **Globus Online** (the authentication system we use). 

When you click the invite link, you will be given various choices for logging in: 
- via existing credentials (your institution, Google, or ORCID ID)
- by creating a new Globus ID. 

We recommend using an existing credential if that is available. 

If you decide to use a login with an email different from the one we invited you with - Globus may ask you to link the two emails/accounts. If you have _any_ problems, please email [rbk-ops@rebuildingakidney.org](mailto:rbk-ops@rebuildingakidney.org).

## 1. Create the basic Protocol Record

- Starting within the Data Browser ([the protocols section](https://www.rebuildingakidney.org/chaise/search/#2/Protocol:Protocol)), make sure you are logged in (click "Log In").
- In the navigation bar at the top of the page, click "Create", then "Protocol" and choose "Protocol" again. An empty Protocol Record appears.
- Fill in the fields. Note that fields marked with a red asterisk are required. Text fields accept Markdown, a simple markup language used by GitHub and elsewhere. This allows you to add formatting to your text. For more information go to <https://guides.github.com/features/mastering-markdown/>.
- When finished, scroll back to the top of the page and click "Submit Data". Your initial protocol record is created.

### Base protocol fields:
The protocol should have the following sections. You can take a look at [RBK Existing Protocols](https://www.rebuildingakidney.org/chaise/search/#2/Protocol:Protocol) for examples.
  * Title (*)
  * Authors (First Name, Last Name, Email, Affiliation) (*)
  * Abstract (*)
  * Introduction
  * Reagents
  * Equipment
  * Procedure (*)
  * Timing
  * Trouble Shooting
  * Anticipated Results
  * References
  * Associated Publications

(*) : Required

## 2. Link to subject terms

- From your new protocol record, click "Show All Related Records" (If you only see a link for "Hide Empty Related Records" skip this step)
- Scroll down until you see the section "Protocol Subject"
- Click the "Add" link in the upper right corner of the "Protocol Subject" section. A new tab opens "Create Protocol Subject Record"
- We would like at least three subject terms for each protocol (the full list is available at <https://www.rebuildingakidney.org/chaise/search/#2/Protocol:Subject>). Click the plus icon under "Submit Data" twice to display two other subject term forms.
- In the first "Subject Term" field, click the dropdown field "Select a value".
- Scroll through the list to find one of the subject terms you want to use. You may also start typing a term in the search box to narrow the results. 
- Click the checkmark icon in the "Actions" column for the desired subject term. Repeat for each subject terms form.
- When finished, click "Submit Data" in the upper right corner. You will see a "success" notification. Click this tab and return to the protocol record tab.

## 3. Link to keywords

This is similar to linking subject terms, however you also have the option to create new keywords.

- From your new protocol record, click "Show All Related Records" (If you only see a link for "Hide Empty Related Records" skip this step)
- Scroll down until you see the section "Protocol Keyword"
- Click the "Add" link in the upper right corner of the "Protocol Keyword" section. A new tab opens "Create Protocol Keyword Record"
- To add more than one keyword, click the plus icon under "Submit Data" to display more keyword forms.
  You can view existing keywords at <https://www.rebuildingakidney.org/chaise/search/#2/Protocol:Keyword>
- In the first "Keyword Term" field, click the dropdown field "Select a value".

### 3.a Linking to an existing keyword
- Scroll through the list to find a keyword you want to use. You may also start typing a term in the search box to narrow the results. 
- Click the checkmark icon in the "Actions" column for the desired keyword. Repeat for each keywords form.

### 3.b Creating new keyword
- If you could not find your keyword, click the plus sign (+) icon in the upper right corner. A new tab called "Create Keyword Record" appears. Enter the term and (optionally) a description and then click "Submit Data"

- When finished, click "Submit Data" in the upper right corner. You will see a "success" notification. Click this tab and return to the protocol record tab.

## Adding and embedding images
The process of adding images is two-fold - add the images to the protocol record and embed those images where desired in the text fields.

1. Create a new Protocol or go to an existing Protocol (Make sure you are logged in with membership in the 'kidney-writers' group)
2. If a new protocol, fill in at least the required fields (Title, Abstract, procedure and entity) and click Submit Edit to create the record
3. Click "Show Related Records"
4. Scroll down to the "Figures" section and click Add. A new tab appears with a form
5. Fill in the XYZ and then upload your figure in the URI field by clicking "Submit File", navigating to your file and clicking 'Open'. Save the record by clicking "Submit Data"
6. The figure now appears in the Figures section. To embed the image in your protocol, just do the following.
7. Copy the URI field (the link to the image on our system)
8. Click Edit to put the Protocol in editing mode.
9. In the desired field, use the following Markdown format (similar to a markdown link but with an exclamation point at the beginning):

`![alt text](URI-of-image-you-copied-in-step#7)`

