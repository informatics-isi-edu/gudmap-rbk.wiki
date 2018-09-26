This page chronicles the updates made to the Data Browser for gudmap.org and rebuildingakidney.org - starting with 9/25/2018.

# Release 2018-09-25
Updates to the user interface:

- When you use the Gene search form on the homepage, it now searches only on the NCBI Symbol and its synonyms. This will reduce false positives in the search results.

- When you click Search by Gene link, the results will by default only display genes with GUDMAP/RBK gene expression data. We have also added a few more facets on this page in the left sidebar. 

- Searching by Anatomical Terms will by default only display terms with gene expression data. We have also added a few more facets on this page in the left sidebar.

- Data quality improvements: We have worked with lab members to clean existing data, and added the Record Status Detail field to the Specimen page to provide hints when data are missing (note this is only visible if you are logged in - see below).

- Anonymous users can no longer see the Record Status, Curation Status, or Record Status Detail columns.

Bug fixes:

- Heatmap: Fixed the label truncation issue; we also now provide a link to view the heatmap in Full Screen mode.

- File Upload: Addressed upload failures that were due to long delays of the wide area network (e.g. from Australia to US).