## Prerequisites
Before uploading a sequencing data file:
1. You'll need to download the appropriate client tool (more detail on that later on this page).
2. You must be a member of the kidney-writers group (if you've created records in the RBK or GUDMAP data browser, you're already in the group. If not, you can request membership [here](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Accessing-GUDMAP-and-RBK-Resources)).
3. You should decide which data element in the data browser to attach the file to (you may want to review the [data model](https://docs.google.com/presentation/d/1Ee4seF4fgGMH5OuB_N6npaH_tGfUT7yFKKS64I9vbzE/edit#slide=id.g30b0a47b91_0_0) first):
* Single-cell data file are associated with Single Cell Metrics records.
* Other sequencing data files are associated with Replicate records.
* Files that pertain to multiple replicates or experiments (e.g., aggregate analysis results) are associated with Study records.
4. The Study, Single Cell Metrics, or Replicate record that you want to attach your file to must already exist in the database. Detailed instructions for creating those records can be found [here](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Submitting-Sequencing-Data)), but the parts that are pertinent to data file uploads are:
* In general, you'll create a Study first, then an Experiment (which will be associated with the Study), then a Replicate or Single Cell Metric (which will be associated with that Experiment).
* A Study may have multiple Experiments associated with it. An Experiment may have multiple Replicate and/or Single Cell Metrics records associated with it. Each Study, Replicate, and Single Cell Metric may have multiple files associated with it.
* When creating a Study, you'll be asked to assign it an Internal ID. This should be a unique identifier that's meaningful to you; we'll refer to it as the _study_internal_id_ later in this document.
* When creating an Experiment, you'll be asked to assign it an Internal ID. This should be a unique identifier that's meaningful to you; we'll refer to it as the _experiment_internal_id_ later in this document.

