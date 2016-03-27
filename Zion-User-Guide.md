## Introduction

Zion File System Simulator is a tool that simulates [file systems](https://en.wikipedia.org/wiki/File_system) and [volume managers](https://en.wikipedia.org/wiki/Computer_data_storage). It is as a teaching tool for computer science students, but it can be used by anyone who wants to learn how file systems are used to manage data in a storage unit.

Zion is an application that runs on Windows machines. It allows users to run I/O (input/output) instructions such as "create," "delete," "read," and "write" through a simulated file system, and see where files are being stored in a virtual disk (volume).

The application also provides a tool to analyze statistical information which, depending on the implementation of the file system and volume manager, includes the number of I/O operations, the amount of time spent to complete such operations, the space used in the volume, the disk fragmentation, etc.

Zion File System Simulator includes an interface ([FileSystemInterface.dll](https://github.com/fredericpaladin/Zion/blob/master/FileSystemInterface.dll)) for .NET applications that allows programmers to create new volume managers and file systems, which can be dynamically loaded into the application through dynamic-link libraries (DLLs).

## Installation

The application installer can be found at the [GitHub repository](https://github.com/fredericpaladin/Zion).

To install the application simply follow the instructions of the wizard. The installer allows you to choose whether or not you want to include the modules (DLLs) for *SimpleFS* and *Standard Disk*, which are the sample implementations of a file system and a volume manager, respectively. The DLLs can be also downloaded manually from the same repository.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/installation_001.png)

## Usage

The Zion user interface is divided into the following sections:

* Volume: list of the modules (implementations) installed for the Volume Manager, with the relative adjustable parameters.
* File System: list of the modules (implementations) installed for the File System, with the relative adjustable parameters.
* Workload: list of instructions (I/O operations) for the simulator.
* Files: list of virtual files that are present in the virtual disk (volume).
* Volume Blocks: graphical representation of the virtual disk, divided by allocation units. The allocation unit is the smallest unit of a disk.
* Volume (Statistics): statistical information of the disk after formatting.
* Session Metrics: I/O operation metrics of the current session.
* Session Log: data logged on each operation.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_001.png)

On the top left part of the screen you can see the "Volume" and "File System" drop downs, from which you can select the implementation you wish to load.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_002.png)

### Parameters

After selecting the File System and Volume, you will see additional parameters for each one of them. Note: the number and type of parameters depends on the implementation of the file system and volume selected.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_003.png)

The Volume always includes a parameter called "Disk Size" that determines the size in MiB ([mebibit](https://en.wikipedia.org/wiki/Mebibit)) of the virtual disk.

In addition, *StandardDisk* (the sample implementation of a Volume Manager) includes the following adjustable parameters:

* Seek Time: how long it takes physical disks to move their magnetic heads to the right track.
* Latency: the time it takes disks to rotate so that the head can access the specific sector.
* Transfer time: how long (on average) it takes for the data to be read and written.
* Sector Size: the size (in bytes) of each portion of allocation unit. This parameter is locked to 512 bytes, which corresponds to most real life implementations.
* Sector Number: the number of portions (sectors) that make up the allocation unit.

*SimpleFS* (the sample implementation of a File System) includes the following adjustable parameter:

* Lookup Algorithm: if "Circular," the file system keeps track of the current position of the heads; if "None," the heads are moved back to the position "0" after each I/O operation.

### Mounting and Formatting

In order to be used, a disk needs to be mounted and then formatted. Use the correspondent buttons on the menu to mount and format the disk.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_004.png)

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_005.png)

If both operations are successful, a green check mark will appear next to the Volume and File System names.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_006.png)

The "Volume Block" section shows the allocation units (blocks) available and reserved by the system.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_007.png)

Statistical information of the disk includes how much space is available, how much it has been used, and how much is reserved by the system. At this moment the disk is empty, except for the data for the file system, which is stored in the reserved area of the disk.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_008.png)

## Workload

The workload is a series of I/O operations such as CREATE, DELETE, READ, and WRITE, that run through the Volume and File System simulator. A workload can be saved as a comma separated text file. Example of workload:

    CREATE,file4.txt
    CREATE,file5.txt
    CREATE,file2.txt
    WRITE,file2.txt,1878606 bytes
    DELETE,file5.txt
    READ,file2.txt,4412717 bytes
    CREATE,file6.txt
    DELETE,file2.txt
    CREATE,file7.txt
    WRITE,file4.txt,1593981 bytes
    DELETE,file7.txt
    CREATE,file8.txt
    WRITE,file6.txt,3911544 bytes
    WRITE,file8.txt,3972476 bytes
    WRITE,file8.txt,59982 bytes

Each line corresponds to an instruction, with parameters separated by a comma. The first parameter is the instruction type, the second is the file name, and the third one is the size. Size applies to WRITE and READ only, and it can be in one of the following units (not case sensitive):
* "mb" or "megabyte": 1,000,000 bytes
* "mib" or "mebibyte": 1,048,576 bytes (2^20 bytes)
* "kb" or "kilobyte": 1,000 bytes
* "kib" or "kibibyte": 1,024 bytes (2^10 bytes)
* "bytes" (by default, if omitted)

Note: while Zion allows you to use MB/MiB as size units, files that are too big may cause instability. This is because Zion actually allocates the same amount of data into memory for simulation purposes.

### Workload File Generator

Zion provides a tool to generate random I/O instructions. Select the option "Create" from the menu (underneath "Open").

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_009.png)

In the "Create Workload File" screen, you can select the instructions to include in the workload, the range for the file size, and the number of entries (operations). Note: the "create" option is always selected because the tool needs to have a reference to existing files in order to generate "delete," "read," and "write" instructions.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_010.png)

## Session

Before running a session in the simulator you first need to load a workload. Click the "Open" button on the menu and select the workload file.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_011.png)

The "Workload" section will show the list of instructions as they appear in the file.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_012.png)

Once the workload is loaded, click the "Run All" button: the simulator will execute each instruction from the workload creating, deleting, reading, or writing virtual files from and to the volume, using the file system selected before. The button "Run Selected" (underneath "Run All") allows you to run one instruction at the time, by selecting the desired one from the list of workload.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_013.png)

When all the I/O instructions are executed, you can see the results (space used) in the volume statistics.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_015.png)

Click on the "Files" tab to see the list of available files on the disk. Note: this list may not show all the files from the workload, this is because some files may have been deleted, therefore they are no longer present on the disk.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_014.png)

Click on any file name from the list to see which blocks are occupied by that file. Depending on the I/O operations from the workload, the fragmentation of the disk may be more or less visible: in the example above the selected file is fragmented, since it does not appear in consecutive allocation units (blocks).

By default, the Volume Blocks highlights the allocation units using the following color legend:

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_019.png)

In the "Preferences" screen, though, you can choose to highlight the blocks by file instead:

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_018.png)

### Metrics

The "Session Metrics" tab shows the number of bytes read/written from and to the volume, the total time spent for such operations (this is determined by the parameters specified in the Volume), and the number of I/O operations.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_016.png)

### Logs

The "Session Logs" tab shows all the operations performed during the session. Note: the verbosity of the log can be customized in the "Preferences" screen. 

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_017.png)

The session log, together with all the File System and Volume Manager characteristics, can be exported to a text file by clicking the button "Save Log File" from the menu.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_013.png)

## Preferences

The "Preferences" screen allows you to customize Zion according to your needs.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_020.png)

* Save Session Log File: if selected, a session log file will be automatically saved onto your desktop.
* Auto Update UI: if selected, the user interface will be updated after each instruction. Updates includes the Volume Blocks and Session Log tab. Note: uncheck this option if the session run is particularly slow.
* Include File System Log: if selected, additional information from the File System is included in the log.
* Include Volume Manager Log: if selected, additional information from the Volume Manager is included in the log.
* Color Highlight: "By Cluster State" highlights the allocation units (in the Volume Blocks section) according to their states (available, used, deleted, reserved, and selected); "By File" highlights the allocation units based on the file (each file has a different color).

## File System/Volume Implementation

Zion includes one implementation of a file system (*SimpleFS*) and one of a volume manager (*StandardDisk*). The application allows programmers to create their own implementations, for instance FAT32 or NTFS, load them into Zion, and run workloads of I/O operations against them. Follow the [Developer Guide](https://github.com/fredericpaladin/Zion/wiki/Zion-Developer-Guide) for more details.