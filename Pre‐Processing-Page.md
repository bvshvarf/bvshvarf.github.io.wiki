# Pre-Processing Page

**Author:** James Gillis

The Pre-Processing page is where users begin their journey with **DataSeq**. This interface lets you upload raw FASTQ data, select a data type, and begin the automated pre-processing pipeline with minimal setup or technical knowledge.

---

## 🔍 Interface Overview

Below is a screenshot of the Pre-Processing page. This includes the header UI, file upload ui, data type selector ui, and configuration creation UI:


![Pre-Processing Interface Screenshot](https://github.com/user-attachments/assets/2b0baf24-e1bf-44d5-8944-c096c208e129)

---
## Tasks You Can Perform

### 1. Upload a FASTQ File
[See file upload task manual here](File-Upload)

### 2. Select a Data Type
- Choose the type of sequencing data you're processing:
  - RNA-seq
  - ATAC-seq
  - WGBS

This is done with the Datatype Selector UI that utilizes the radio buttons as shown below

![Data Type Selector UI](https://github.com/user-attachments/assets/c9c56e4a-4c60-4d8b-876a-62b30a3894bb)

### 3. Upload or Create a Configuration
[See Configuration UI Creation task manual here](Configuration-File-Setup)

### 4. Begin Pre-Processing
- After choosing a config and data type, click **Sub For Preprocessing**.

![image](https://github.com/user-attachments/assets/62e65b39-cb5c-4029-b8fd-d3c59f852114)

- This will send over your config file and start the QC step.

![image](https://github.com/user-attachments/assets/c3102a72-479e-4c18-82be-53a334d669eb)

- A **QC report** will be generated to guide potential changes to your configuration file.
- Afterwards there will be an ID for you to copy to retrieve your pre-processed file on the Downloads page

[Return to User Interface Overview](User-Interface-Overview)
