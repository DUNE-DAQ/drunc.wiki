Note - these notes do not consitute towards formal documentation for how the data is handled once files are written. The objectives is to give a rough overview of what happens once a file is closed.

# Data handling at EHN1

## File location importance

Once a file is written, its save location determines whether the file gets transferred to tape. There are RAID arrays that are in the root of the relevant dataflow servers. The servers that we use for the relevant tasks are declared [here](https://docs.google.com/spreadsheets/d/1NvK_ZPWcGLzJUrlhYIcyO4VlKIgmfY5wKJGHnvppXnU/edit?gid=0#gid=0).

Locations that get their contents transferred to tape for archival:

| Server Name | Directories |
| :--- | :--- |
| `np04-srv-001` | `/data0`, `/data1`, `/data2`, `/data3` |
| `np04-srv-002` | `/data0`, `/data1`, `/data2`, `/data3` |
| `np04-srv-003` | `/data0`, `/data1`, `/data2`, `/data3` |
| `np04-srv-004` | `/data0`, `/data1`, `/data2`, `/data3` |
| `np04-srv-005` | `/data0`, `/data1`, `/data2`, `/data3`, `/data4`, `/data5` |

Note - any files that are writtten within subdirectories of these paths are not transferred to tape. This is a common workaround for files which need to be analyzed locally. 

Note - If a file is written elsewhere and copied to one of the target paths, the file will get archived on tape.

## How does the file end up on tape?

If a file is written to one of the directories listed in the table above, a cron job (maintained by DAQ group) will generate its associated metadata - these are json files. A second cron job scans these directories (maintained by Offline) and uploads the metadata files to MetaCat (metadata catalogue). Once done, the file is transferred out of the `np0x` cluster and onto disk at one of the data sites. The data is queued for backup and archival at FNAL.

<img  alt="image" src="https://github.com/user-attachments/assets/119840ca-9d44-4010-94f2-d7ee30702c70" />
