**DRAFT**


## Gene Naming Convention 
Please use numeric NCBI Gene ID when naming your files and metadata. The [Gene Page](https://www.gudmap.org/chaise/recordset/#2/Common:Gene) lists the genes records existing in the Consortium repository.

## Process
1. Create the Visualization Application records
2. Prepare the following metadata files in the csv format. These files will be used to populate metadata entries associated with all the imaging files.  
  2.1. Visualization metadata: containing  
```
Study_RID, Visualization_RID, NCBI_Gene_ID
```
  2.2. Cluster metadata: containing
```
Study_RID, Cluster_Number, Cluster_Name
```
  2.3. Cluster-Gene metadata: containing
```
Cluster_RID, Visualization_RID associated with the Gene in 2.1.
```
3. Arrange all the files following the instruction below.  

 

## Directory Structure
```
$userid
  \- deriva
    \- Seq
      \- <Study Internal ID>                       # e.g. my_study_1
        \- application_files      
          \- <Application Name>                    # e.g. Humphrey's KIT, Strand_Viz
            \- <Application File Tag>              # e.g. T-SNE, Violin
              \- <Cluster/Gene Agnostic File>.png  # Files that are not specific to cluster/gene
              \- genes                             # Gene-specific files
                \- <NCBI Gene ID>_<Display Rank>.<suffix>  # e.g. 10736_1.png  
                \- ...
              \- <Cluster Number>                   # Cluster-specific folders
                \- genes                            # Gene-specific files
                  \- <NCBI Gene ID>_<Display Rank>.<suffix>
                  \- ...
```                 
where
* `deriva` is the top-level directory. Deriva is the name of our software.
* `Seq` indicates that the folder contains sequencing data
* `<Study Internal ID>` corresponding to the `Internal_ID` field of an existing `Study` record.
* `<Application Name>` is the name of a visualization application (e.g. Humphrey's KIT) registered in our server. Click [Visualization Application](https://www.gudmap.org/chaise/recordset/#2/RNASeq:Visualization_Application) to check for the existing applications. 
* `<Application File Tag>` is the name of a tag (e.g. T-SNE, UMAP, Violin) associated with files produced by the above application. Click [Application File Tag](https://www.gudmap.org/chaise/recordset/#2/RNASeq:Application_File_Tag) to check for the existing application file tags. 
* `<Cluster/Gene Agnostic File>.png` corresponds to image files that are not specific to clusters or genes. 
* `genes` indicates that the folder contains gene-specific files
* `<Cluster Name>` (e.g. Stroma) indicates the name of a cluster. All the folders/files under this cluster folder are specific to this cluster
* `<NCBI Gene ID>_<Display Rank>.<Suffix>` (e.g. 10736_1.png) represents gene-specific files. 
  * `<NCBI Gene ID>` is the NCBI Gene ID. This ID uniquely identifies the specific gene in the repository.
  * `<Display Order>` if exists represents the preferred display order of files associated with the gene. For example, if T-SNE should be displayed before Violin, then all the files under T-SNE folder should have `<Display Order>` of 1 and all the files under Violin should have `<Display Order>` of 2. This display order can be queried by applications and will be used by our software to determine the order in which the files are displayed.
  * `<Suffix>` (e.g. png, jpg, txt) is the file extension.  


**Examples:**
```
$userid
  \- deriva
    \- Seq
      \- my_study_1
        \- application_files      
          \- Humphrey_KIT           # directory structure from KIT
            \- T-SNE
              \- genes              # contains per gene images
                \- 59_1.png         # ACTA2
                \- 800_1.png        # CALD1
                \- ...
            \- Violin
              \- genes              # contains per gene images
                \- 59_2.png 
                \- 800_2.png 
                \- ...
            \- BarPlot
              \- genes              # contains per gene images
                \- 59_3.png 
                \- 800_3.png 
                \- ...

          \- Strand_Viz             # directory structure from Strand Viz
            \- UMAP
              \- Stroma
                \- genes            # contains per gene images
                  \- 59_1.png       # ACTA2
                  \- 800_1.png      # CALD1
                  \- ...
              \- Pedocyte
                \- genes            # contains per gene images
                  \- 301_1.png      # ANXA1
                  \- 4059_1.png     # BCAM
                  \- ...
            \- Violin
              \- Stroma             # cluster named Stroma
                \- genes            # contains per gene images
                  \- 59_2.png 
                  \- 800_2.png 
                  \- ...
              \- Pedocyte           # cluster named Pedocyte
                \- genes            # contains per gene images
                  \- 301_2.png 
                  \- 4059_2.png 
                  \- ...
 
```

