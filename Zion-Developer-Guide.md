## Introduction

Zion File System Simulator allow programmers to create their own implementation of file system and volume manager, and load them into the application to run workloads of I/O operations against them, and then analyze statistical information for each implementation. Read the [User Guide](https://github.com/fredericpaladin/Zion/wiki/Zion-User-Guide) for more details on how to use Zion.

## File System/Volume Project

Create a "Class Library" .NET project in Visual Studio using your favorite .NET language.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_001.png)

Include the library *FileSystemInterface.dll* (found at this [GitHub repository](https://github.com/fredericpaladin/Zion)) in your project.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_002.png)

Right-click on the project name and select "Properties." In the "Properties" screen, "Applications" tab, click the "Assembly Information..." button.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_003.png)

In the "Title" field enter the name of your implementation, for instance "FAT32," followed by a space, and then "FileSystem" (this will tell Zion that this DLL represents an implementation of a File System).

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_004.png)

On the other hand, to create an implementation of a volume manager, put "Volume" after the name of your implementation in the "Title" field ("Assembly Information" screen).

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_005.png)

After the project has been set up correctly, create a class that represents the actual implementation of the file system (or volume manager), and implement the `IFileSystem` interface (or `IVolume`, in case of volume manager).

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_006.png)
