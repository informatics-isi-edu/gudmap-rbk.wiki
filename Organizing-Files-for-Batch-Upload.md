

Keep in mind that you will need to set up a particular directory structure and name the files in a particular way. The directory structure will use the internal ID you chose for the Study and Experiments. Here's an example of the top levels of the directory structure.

  $userid
    \- deriva
      \- Seq
        \- <Study Internal ID>     
          \- <Experiment Internal ID> 
        
The first two levels are always named the same: `deriva` and then `Seq`. Then use the internal ID for your study and below that the internal ID(s) for the experiment(s).

Within each experiment directory you will add the data files. You have two file naming conventions to choose from:

  <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.R1.fastq.gz
  
Or

  <Replicate RID>\_<Custom Text>.R1.fastq.gz
  
You can either use a combination of biological replicate number with technical replicate number followed by custom text of your choosing. Or you can use the Replicate RID (Resource ID) followed by custom text of your choice.

Here is an example that shows two experiments where each is using a different convention to name the data files:

    $userid
      \- deriva
        \- Seq
          \- NPC_stability  
            \- mNPC_RNA 
              \- 1_1.R1.fastq.gz
              \- 1_1.R2.fastq.gz
              \- 1_1_sorted.bed
              \- 1_1_normalized_profile.bw
              \- 1_1.kpm.txt
              \- ...
            \- mNPC_ATAC
              \- Q-Y5CC.R1.fastq.gz
              \- Q-Y5CC.R2.fastq.gz
              \- Q-Y5CC_sorted.bed
              \- Q-Y5CC_normalized_profile.bw
              \- Q-Y5CC.kpm.txt
              \- ...


#### 4.2. Preparing your files on disk

The upload tools will use the names of files and directories (folders) to determine what kind of files you're uploading and which data records to attach them to. We support the following conventions:  

* 4.2.1. [Sequencing or analysis files associated with a replicate](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Submitting-Sequencing-Data/#421-preparing-replicate-level-sequencing-files)
* 4.2.2. [Study analysis files](https://github.com/informatics-isi-edu/gudmap-rbk/wiki/Submitting-Sequencing-Data#422-preparing-study-level-analysis-files)

##### 4.2.1. Preparing replicate-level sequencing files

The layout of folders for sequencing files is:
```
$userid
  \- deriva
    \- Seq
      \- <Study Internal ID>     
        \- <Experiment Internal ID> 
          \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.R1.fastq.gz
          \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.R2.fastq.gz
          \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.bam
          \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.bed
          \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.bw
          \- <Biological Replicate Number>_<Technical Replicate Number>_<Custom Text>.txt
            or 
          \- <Replicate RID>_<Custom Text>.R1.fastq.gz
          \- <Replicate RID>_<Custom Text>.R2.fastq.gz
          \- <Replicate RID>_<Custom Text>.bam
          \- <Replicate_RID>_<Custom Text>.bed
          \- <Replicate_RID>_<Custom Text>.bw
          \- <Replicate RID>_<Custom Text>.txt
```
where
  - `deriva` is the name of our software 
  - `Seq` is a subfolder of `deriva`. This indicates that everything within is the sequencing data (e.g. non single-cell and single cell)
  - `<Study Internal ID>` is what is specified in the study metadata e.g. `NPC_stability`
  - `<Experiment Internal ID>` is what is specified in the sample metadata e.g. `mNPC_RNA`
  - `<Biological Replicate Number>` is the biological replicate number associated with the replicate e.g. `1`
  - `<Technical Replicate Number>` is the technical replicate number associated with the replicate e.g. `1`
  - `<Replicate RID>` is the replicate RID e.g. `Q-Y500`
  - `<Custom Text>` is other metadata associated with the file e.g. `sorted`
  - `<File Extension>` is one of the file extensions that we current supported. _File Extension_ tells the system what type of file is being uploaded.

**Example 1:**

If you have a study called "NPC_stability" with experiments "mNPC_RNA" and "mNPC_ATAC", you'd create two folders `deriva/Seq/NPC_stability/mNPC_RNA` and `deriva/Seq/NPC_stability/mNPC_ATAC` (on Windows, the paths would be `deriva\Seq\NPC_stability\mNPC_RNA` and `deriva\Seq\NPC_stability\mNPC_ATAC`). All the sequencing files are then placed into the respective experiment folders. In the example below, we use _Biological Replicate Number_ and _Technical Replicate Number_ to name the files in experiment "mNPC_RNA" and use the Replicate _RID_ to name the files in the experiment "mNPC_ATAC". Both file naming conventions will be accepted by the client tool. See actual examples of metadata and files in [the NPC_stability Study](https://www.gudmap.org/chaise/record/#2/RNASeq:Study/RID=Q-Y4GW). 

```
$userid
  \- deriva
    \- Seq
      \- NPC_stability  
        \- mNPC_RNA 
          \- 1_1.R1.fastq.gz
          \- 1_1.R2.fastq.gz
          \- 1_1_sorted.bed
          \- 1_1_normalized_profile.bw
          \- 1_1.kpm.txt
          \- ...
        \- mNPC_ATAC
          \- Q-Y5CC.R1.fastq.gz
          \- Q-Y5CC.R2.fastq.gz
          \- Q-Y5CC_sorted.bed
          \- Q-Y5CC_normalized_profile.bw
          \- Q-Y5CC.kpm.txt
          \- ...
```

**Example 2:**
If you have a single-cell RNA study called "mouse_SC_RNASeq" with experiments "m1_e11_cortex" and "m2_p0_cortex", you'd create two folders `deriva/scRNASeq/mouse_SC_RNASeq/m1_e11_cortex` and `deriva/scRNASeq/m2_p0_cortex` (on Windows, the paths would be `deriva\scRNASeq\mouse_SC_RNASeq\m1_e11_cortex` and `deriva\scRNASeq\m2_p0_cortex`). All the sequencing files are then placed into the respective experiment folders. In the example below, we use _Biological Replicate Number_ and _Technical Replicate Number_ to name the files in experiment "m1_e11_cortex" and use the Single Cell Metrics _RID_ to name the files in the experiment "m2_p0_cortex". Both file naming conventions will be accepted by the client tool. See actual examples of metadata and files in [the mouse_SC_RNASeq Study](https://www.gudmap.org/chaise/record/#2/RNASeq:Study/RID=Q-Y4GT). 

```
$userid
  \- deriva
    \- Seq
      \- mouse_SC_RNASeq  
        \- m1_e11_cortex 
          \- 1_1.R1.fastq.gz
          \- 1_1.R2.fastq.gz
          \- 1_1_sorted.bed
          \- 1_1_normalized_profile.bw
          \- 1_1.kpm.txt
          \- ...
        \- m2_p0_cortex
          \- Q-Y4HM.R1.fastq.gz
          \- Q-Y4HM.R2.fastq.gz
          \- Q-Y4HM_sorted.bed
          \- Q-Y4HM_normalized_profile.bw
          \- Q-Y4HM.kpm.txt
          \- ...
```

##### 4.2.2. Preparing study-level analysis files

If there are analysis files that are results of combining data from different experiments together, those files can be added to the `Study Analysis File` table. Follow the directory layout below to upload those files through the DERIVA client tools.  

The layout of folders for analysis files to be linked at the Study level is:
```
$userid
  \- deriva
    \- Seq
      \- <Study Internal ID> 
        \- <file 1>
        \- <file 2>
```
where
  - `deriva` is the name of our software 
  - `Seq` is a subfolder of `deriva`. This indicates that everything within is sequencing data
  - `<Study Internal ID>` is what is specified in the study metadata e.g. `mouse_SC_RNASeq`
  - `<file 1>`, `<file 2>` are files that you want to uploaded so they can be linked to the study. 

**Example**: 

If there are analysis files that are results of combining data from different experiments together, those files can be added 

```
$userid
  \- deriva
    \- Seq
      \- mouse_SC_RNASeq  
        \- analysis.xls
        \- cluster.html
```
