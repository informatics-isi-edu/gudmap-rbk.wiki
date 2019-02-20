**DRAFT**

## Gene Naming Convention 
Please use numeric NCBI Gene ID when naming your files and metadata. The [Gene Page](https://www.gudmap.org/chaise/recordset/#2/Common:Gene) lists the genes records existing in the Consortium repository.

## Directory Structure
* The top-level directory should be named `deriva` (this is the name of our software)
* The next level should be named `Seq` (to indicate RNA sequencing data)
* The next should have a name of the form <Study_Internal_ID>, corresponding to the `Internal_ID` field of an existing `Study` record.
* The next should be the name of a visualization application registered in our server.
* Files that aren't specific to any cluster or gene (e.g., T-SNE or UMAP plots of athe entire studdy) can appear in this directory.
* If the files are specific to individual clusters, the next level should be the name of a cluster associated with the study. This level can be skipped for non-cluster-specific files.
* The next level should be called `genes`, indicating that all files in that subdirectory are gene-specific.
* Finally, each gene-specific file should be named <gene_id>.suffix (e.g., "12345.png"), to specify that the file is associated with the gene with that NCBI id. If there are multiple files associated with a gene, you can add an ordinal number (e.g., "12345_1.png", "12345_2.png"); this ordinal number can be queried by applications and will be used by our software to determine the order in which the files are displayed.

Some examples:

- `deriva`
  - `Seq`
      - my_study_id -  _the `Internal_ID` field of your `Study` record_
         - `application_files`
            - K.I.T. -  _the name of a visualization application registered to our service_
               - T-SNE  -  _an application file tag registered in our system_
                  - my-whole-study-t-sne-plot.png  - _this file can have any name, but should end with a suffix that indicates what type it is_
               - Violin -   _another application file tag registered in our system_
                   - `genes` -  _this indicates that the files in this subdirectory are gene-specific_
                       - 12345.png -  _this is a Violin plot associated with the gene with NCBI ID 12345_
                       - 23456_1.png -  _this is a Violin plot associated with the gene with NCBI ID 23456, and if there are multiple files associated with that gene, this one should be displayed first_
            - `Strand_Viz_App` -  _the name of a visualization application registered to our service_
               - T-SNE  -  _an application file tag registered in our system_
                   - Cluster_1 - _the name of a cluster associated with the study, for cluster-specific files_
                      - `genes` -  _this indicates that the files in this subdirectory are gene-specific_
                         - 12345.png -  _this is a T-SNE plot associated with the gene with NCBI ID 12345 and cluster Cluster_1_
                         - 23456_1.png -  _this is a T-SNE plot associated with the gene with NCBI ID 23456 and cluster Cluster_1, and if there are multiple files associated with that gene/cluster, this one should be displayed first_

