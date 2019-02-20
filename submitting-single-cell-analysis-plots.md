**DRAFT**

## Gene Naming Convention 
Please use NCBI Gene Symbol when naming your files and metadata. The [Gene Page](https://www.gudmap.org/chaise/recordset/#2/Common:Gene) lists the genes records existing in the Consortium repository.

## Directory Structure
The directory structure to organize the data

```
$userid
  \- deriva
    \- Seq
      \- <Study Internal ID> or <Study RID>     
      \- Visualization
        \- <Application Name>
          \- <Application File Tag1> 
            \- <NCBI Gene Symbol 1>.png
            \- <NCBI Gene Symbol 2>.png
          \- <Application File Tag2> 
            \- <NCBI Gene Symbol 1>.png
            \- <NCBI Gene Symbol 2>.png
          
```
where
- `deriva` is the name of our software
- `Seq` is a subfolder of deriva. This indicates that everything within is the sequencing data
- `<Study Internal ID>` is what is specified in the study metadata e.g. NPC_stability
- `<Application Name>` is the name of the application. Make sure it is defined in the [Application List](https://www.rebuildingakidney.org/chaise/recordset/#2/RNASeq:Visualization_Application)
- `<Application File Tag>` is the application-specific file tags e.g. Violin, T-SNE, UMAP, DotPlot, DGE. Make sure that these tags associated with the visualization applications are specified in [the Application File Tag](https://www.rebuildingakidney.org/chaise/recordset/#2/RNASeq:Application_File_Tag)
- `<NCBI Gene Name>` is the NCBI Gene Name associated with the image. 

```
$userid
  \- deriva
    \- Seq
      \- DPrF_sc     
      \- Visualization
        \- Strand_Viz_App
          \- UMAP 
            \- <NCBI Gene Symbol 1>.png
            \- <NCBI Gene Symbol 2>.png
          \- Violin 
            \- <NCBI Gene Symbol 1>.png
            \- <NCBI Gene Symbol 2>.png
          
```

## Cluster information 
