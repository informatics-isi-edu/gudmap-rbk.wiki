**DRAFT**

The directory structure to organize the data
```
$userid
  \- deriva
    \- Seq
      \- <Study Internal ID> or <Study RID>     
      \- Visualization
        \- <Tag1> 
          \- <NCBI Gene Name1>.png
          \- <NCBI Gene Name2>.png
          
```
where
    - deriva is the name of our software
    - Seq is a subfolder of deriva. This indicates that everything within is the sequencing data
    - <Study Internal ID> is what is specified in the study metadata e.g. NPC_stability
    - <Tag1> is the application-specific tags e.g. Violin-Plot, tSNE, UMAP
    - <NCBI Gene Name> is the NCBI Gene Name associated with the image. 
