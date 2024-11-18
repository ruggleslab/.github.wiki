## Storage Overview

https://github.com/user-attachments/assets/4fdb34df-51b7-405f-84e7-017199eae9ed

The HPC system offers 14 petabytes of IBM Spectrum Scale (GPFS) storage and 700 terabytes of SSD storage.
All data is backed up and replicated to ensure redundancy and increase effective storage capacity.

- The HPC system includes **14 petabytes** of IBM Spectrum Scale (GPFS) storage and **700 terabytes** of SSD storage.
- Data is **backed up and replicated**, effectively increasing storage capacity and ensuring data redundancy.

## Automatic Archiving

https://github.com/user-attachments/assets/171ea5d7-f709-4c08-8daa-822a8f2fbb7d

- Files larger than 4 MB that have not been accessed for 1 year.
- Archiving Frequency runs **every 2 days**, adding qualifying files to the archive queue.

## Archiving command line

For more on archiving commands and usage, refer to the [[HPC Archiving tool Guide](https://github.com/ruggleslab/ruggles_lab_home/blob/main/lab_resources/HPC_archiving_tool.md)](https://github.com/ruggleslab/ruggles_lab_home/blob/main/lab_resources/HPC_archiving_tool.md).

## Recall of Archived Files

- **Recall Time**:
    - Example **1 minute and 30 seconds** to retrieve a **19 MB** file from tape.
- **Background Recall**:
    - You can recall a file in the background, allowing you to continue working without waiting for the retrieval to complete.
- **No Confirmation Prompt**:
    - Currently, there is no prompt confirming the recall action. Be cautious about the size of the files you are recalling.

## Queue Management

- **Checking the Queue**:
    - You can check the archiving queue to see which files are scheduled for archiving.
    - Due to the potential length of the queue, your files may not be immediately visible.
- **Future Features**:
    - Currently, you cannot remove a file from the archiving queue. This feature will be added in future updates.

## Permissions and Access

- **Archiving Permissions**:
    - You must be the **owner** of a file to archive it.
    - **Principal Investigators (PIs)** can request changes in file ownership if necessary.
- **Recall Permissions**:
    - Anyone with at least **read access** can recall any files.

## Limitations and Considerations

- **Minimum File Size**:
    - The minimum file size for archiving is **1 MB**.
    - There are **no limitations** on the maximum size of files that can be archived beyond the minimum size.