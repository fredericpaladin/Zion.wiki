## Introduction

Zion File System Simulator is a tool that simulates file systems and volume managers, and how they handle data storage in a virtual environment. Zion was designed as a teaching tool for computer science students, but it can be used by anyone who wants to learn how file systems are used to manage data in a storage unit.

Zion is an application that runs on Windows machines. It allows users to run I/O (input/output) instructions such as "create," "delete," "read," and "write" through a simulated file system, and see where files are being stored in a virtual disk (volume).

The application also provide a tool to analyze statistical information which, depending on the implementation of the file system and volume manager, includes the number of I/O operations, the amount of time spent to complete such operations, the space used in the volume and the disk fragmentation, etc.

Zion File System Simulator provides an interface for .NET applications that allows programmers to create new volume managers and new file systems, which are dynamically loaded into the application through dynamic-link libraries (DLLs).

## Installation

The application installer can be found at this [GitHub repository](https://github.com/fredericpaladin/Zion).

To install the application, simply follow the instructions of the wizard. The installer allows you to choose whether or not you want to include the modules (DLLs) for SimpleFS and Standard Disk, the sample implementations of a file system and a volume manager, respectively.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/installation_001.png)

## Usage

Launch Zion application. The screen is divided into several sections:

* Volume: list of the modules (implementations) installed for the Volume Manager, with the relative adjustable parameters.
* File System: list of the modules (implementations) installed for the File System, with the relative adjustable parameters.
* Workload: list of instructions (I/O operations) for the simulator.
* Files: list of virtual files that are present in the virtual disk (volume).
* Volume Blocks: graphical representation of the virtual disk, divided by allocation units. The allocation unit is the smallest unit of a disk.
* Volume (Statistics): statistical information of the disk after formatting
* Session Metrics: I/O operation metrics regarding the current session
* Session Log: data logged on each operation

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_001.png)

On the top left part of the screen, you will see the Volume and File System drop downs, from which you can select the implementation you wish to run.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_002.png)

### Parameters

Upon selecting the File System and Volume, you will see additional parameters (note: the number and type of parameters depends on each implementation).

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_003.png)

The Volume includes a parameter called Disk Size that determines how big (in MiB) the virtual disk will be.

In addition, StandardDisk (sample implementation of a Volume Manager) includes the following adjustable parameters:

* Seek Time: it simulates how long (on average) physical disks need to move their magnetic heads to the right track
* Latency: the time it takes disks to rotate so that the head can access the specific sector
* Transfer time: how long (on average) it takes for the data to be read and written.
* Sector Size: the size (in bytes) of each portion of allocation unit. This parameter is currently locked to 512 bytes, like in most real life implementations.
* Sector Number: the number of portions (sectors) that creates the allocation unit.

SimpleFS (sample implementation of a File System) include the following adjustable parameter:

* Lookup Algorithm: if "Circular," the file system keeps track of the current position of the heads; if "None," the heads are moved back to the position "0" after each lookup.

### Mounting and Formatting

In order to be used, a disk needs to be mounted and then formatted.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_004.png)

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_005.png)

If both operations are successful, a green check mark will appear next to the Volume and File System names.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_006.png)

The Volume Block section shows the allocation units (blocks) available and reserved by the system.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_007.png)

Statistical information of the disk includes how much space is available, how much it has been used, and how much is reserved by the system.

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

Each instruction line has different parameters separated by a comma. The first parameter is the instruction type, the second is the file name, and the third one is the size. Size applies to WRITE and READ only, and it can be in one of the following units (not case sensitive):
* "mb" or "megabyte": 1,000,000 bytes
* "mib" or "mebibyte": 1,048,576 bytes (2^20 bytes)
* "kb" or "kilobyte": 1,000 bytes
* "kib" or "kibibyte": 1,024 bytes (2^10 bytes)
* "bytes" (by default, if omitted)

Note: while Zion allows you to use MB/MiB as size units, files that are too big might not be written or read. This is because Zion actually allocates the same amount of data into memory for simulation purposes.

Zion provides a tool to generate random I/O instructions. Select the option Create from the menu (under the Open option).

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_009.png).

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_010.png)

In the "Create Workload File" screen, you can select the instructions to include in the workload, the range for the file size, and the number of entries (operations). Note: the "create" option is always selected because the tool needs to have a reference to existing files in order to generate "delete," "read," and "write" instructions.

## Session

## Metrics

