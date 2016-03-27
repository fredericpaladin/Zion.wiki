## Introduction

Zion File System Simulator allow programmers to create their own implementation of file system and volume manager, load them into the application to run workloads of I/O operations against them, and then analyze statistical information for each implementation. Refer to the [User Guide](https://github.com/fredericpaladin/Zion/wiki/Zion-User-Guide) for more details on how to install and use Zion.

## File System/Volume Project

In order to create a new implementation of a file system (or volume manager), create a new "Class Library" project in Visual Studio using your favorite .NET language.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_001.png)

Include the library *FileSystemInterface.dll* (found in the [GitHub repository](https://github.com/fredericpaladin/Zion)) in your project.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_002.png)

Right-click on the project name and select "Properties." In the project "Properties" screen, "Applications" tab, click the "Assembly Information..." button.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_003.png)

In the "Title" field enter the name of your implementation (for instance, "FAT32") followed by a space, and then "FileSystem" (this will tell Zion that this DLL represents an implementation of a File System).

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_004.png)

On the other hand, to create an implementation of a volume manager, put "Volume" after the name of your implementation in the "Title" field.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_005.png)

After the project has been created and set up, create a class that represents the actual implementation of the new file system (or volume manager), and implement the `IFileSystem` interface (or `IVolume`, in case of volume manager).

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_006.png)

In order to load your new implementation into Zion, build your project and find the output DLL (usually it is in the "bin" folder of your project). Paste the DLL into the Zion installation folder and launch the application. You should be able to see your new file system (or volume manager) on the list.

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/dev_007.png)

Note: in order for the new file system (or volume manager) to work properly, you must implement all the methods required by the respective interfaces, otherwise Zion will throw an error message when loading/using the file system or volume.

## I/O Manager

The I/O manager (source code not provided) is in charge of mounting and formatting the volume, as well as reading/writing from and to the disk.

In Zion, the mounting operations of the I/O manager are:
 1. Load file system
 2. Load volume
 3. Initialize volume (calling the method `Init()` from `IVolume`)

And the formatting operations are:
 1. Format volume (calling the method `FormatVolume()` from `IVolume`)
 2. Initialize file system driver (calling the method `DriverEntry()` from `IFileSystem`)

## Parameters

The Zion user interface shows a series of adjustable parameters for both file system and volume manager:

![](https://raw.githubusercontent.com/fredericpaladin/Zion/master/Media/usage_003.png)

These parameters are created via the property `VolumeParameters`. These excerpts show how the parameters for *StandardDisk* and *SimpleFS* are getting created:

```cs
// Excerpt from VolumeManager.cs
public Parameters VolumeParameters
{
	get
	{
		Parameters parameters = new Parameters();
		parameters.Add("Seek Time", typeof(decimal), DisablingMode.AfterMount, "ms", 15, 1, 20);
		parameters.Add("Latency", typeof(decimal), DisablingMode.AfterMount, "ms", 3, 0, 10);
		parameters.Add("Transfer Time", typeof(decimal), DisablingMode.AfterMount, "ms", 0.5, 0.1, 2);
		parameters.Add("Sector Size", typeof(SectorSize), DisablingMode.AfterMount, "bytes", SectorSize.Size_512);
		parameters.Add("Sector Number", typeof(SectorNumber), DisablingMode.Never, "", SectorNumber.Sectors_004);

		return parameters;
	}
}
```

```cs
// Excerpt from FileSystem.cs
public Parameters FileSystemParameters
{
	get
	{
		Parameters parameters = new Parameters();
		parameters.Add("Lookup Algorithm", typeof(LookupAlgorithm), DisablingMode.AfterFormat, "", LookupAlgorithm.Circular);

		return parameters;
	}
}
```

Parameters are returned (displayed on the screen) in the same sequence as they appear in the code.

In order to create a parameter you must specify:
* Name: the text that will appear on the screen
* Data type: this determines the type of control rendered on the screen:
 * `bool`: check box
 * `string`: text box
 * `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `float`, `double`, `decimal`: numeric "up/down"
 * `Enum`: drop down. The actual values on the drop down can be the name of each enumeration, or you can customize it by using the `Description` field/class attribute.
* DisablingMode: this allows Zion to block the value (and making the field read-only) after specific events such as mounting and formatting (for instance, the drive size should be read only after the volume is mounted). The possible options are:
 * `DisablingMode.AfterMount`: the control is disabled after the mounting process.
 * `DisablingMode.AfterFormat`: the control is disabled after the formatting process.
 * `DisablingMode.Never`: the control is never disabled.
* Unit of measure: the label (unit) that will appear on the screen
* Default value (optional): the value to start with when launching Zion (note: the application will always save the last value entered by the user).
* Minimum value (optional): this applies to numerical data types only.
* Maximum value (optional): this applies to numerical data types only.

The values of the parameters are passed (therefore they can be used) in the following methods:

* `Init` (Volume Manager implementation)
* `FormatVolume` (Volume Manager implementation)
* `DriverEntry` (File System implementation)

This is an example of how the values for each parameter can be retrieved and used (note: the order of the objects is the same as the sequence of the parameters):
```cs
// Excerpt from VolumeManager.cs
public void Init(params object[] args)
{
	_seekTime = (decimal)args[0];
	_latency = (decimal)args[1];
	_transferTime = (decimal)args[2];
	_sectorSize = (SectorSize)args[3];
}
```

## File System Implementation

This section explains the main details of the implementation of a file system. Note: the descriptions reflect the example of *SimpleFS*, other implementations can follow different rules.

### Drive Entry

The starting point of the file system is the method `DriverEntry()`, which is called upon formatting the volume. Here you create the data structure (for instance, a File Allocation Table) that represents a map of the volume, indicating where each block is at which address. Note: this data structure needs to be stored somewhere, therefore it is important that you pass the (estimated) size of this structure into the volume manager, so that it can reserve its space. [See example](https://github.com/fredericpaladin/Zion/blob/master/SourceCode/SimpleFS/FileSystem.cs#L73).

### Create File

The method `Create()` is called each time there is an I/O instruction to *create* a new file. New files do not have any size, yet; however, they do occupy space (1 block/allocation unit) in the volume, therefore you should pass this information to the volume manager. [See example](https://github.com/fredericpaladin/Zion/blob/master/SourceCode/SimpleFS/FileSystem.cs#L104).

### Delete File

The method `Delete()` is called each time there is an I/O instruction to *delete* a file. File are not removed from the volume (therefore there is no interaction with the volume manager); however, files need to be flagged (in the data structure of the file system) that they do not exist anymore, therefore freeing the allocation units. [See example](https://github.com/fredericpaladin/Zion/blob/master/SourceCode/SimpleFS/FileSystem.cs#L124).

### Read File

The method `Read()` is called each time there is an I/O instruction to *read* from a file. Use the data structure to retrieve the first block/allocation unit (where the file starts), then the subsequent blocks, and return the data. [See example](https://github.com/fredericpaladin/Zion/blob/master/SourceCode/SimpleFS/FileSystem.cs#L147).

### Write File

The method `Write()` is called each time there is an I/O instruction to *write* into a file. Use the data structure to retrieve the first block/allocation unit (where the file starts), then the subsequent blocks up to the last one, then append the rest of data. [See example](https://github.com/fredericpaladin/Zion/blob/master/SourceCode/SimpleFS/FileSystem.cs#L185).

## Volume Manager Implementation

This section explains the main details of the implementation of a volume manager. Note: the descriptions reflect the example of *StandardDisk*, other implementations can follow different rules.

### Initialization

The method `Init()` is called when the volume is getting *mounted*. Here you can set the main parameters such as seek time, latency, transfer time, etc. [See example](https://github.com/fredericpaladin/Zion/blob/master/SourceCode/StandardDisk/VolumeManager.cs#L52).

### Format Volume

The method `FormatVolume()` is called when the volume is getting *formatted*. Here you can set the size and number of allocation units, and give them an address. To simulate the allocations units, you must create a data structure that represents all the blocks in the volume. [See example](https://github.com/fredericpaladin/Zion/blob/master/SourceCode/StandardDisk/VolumeManager.cs#L64).

### Read Block

The method `ReadBlock()` is called when the I/O manager (through the File System) needs to *read* from a specific block. The code to do this should be very simple: it is the File System that does most of job, like passing the address of the block to read. [See example](https://github.com/fredericpaladin/Zion/blob/master/SourceCode/StandardDisk/VolumeManager.cs#L85).

### Write Block

The method `WriteBlock()` is called when the I/O manager (through the File System) needs to *write* into a specific block. The code to do this should be very simple: it is the File System that does most of job, like passing the address of the block to write. [See example](https://github.com/fredericpaladin/Zion/blob/master/SourceCode/StandardDisk/VolumeManager.cs#L100).

## Events

Both `IFileSystem` and `IVolume` interfaces have specific events that can be used in your implementation to pass statistical data back to Zion. Raising the events correctly is essential in order for Zion to display the data correctly back to the user.

The events for the file system are:
* `LookupCompleted`
* `CreateCompleted`
* `DeleteCompleted`
* `WriteCompleted`
* `ReadCompleted`

This is an example of how to raise the event `WriteCompleted` from the file system:
```cs
// Excerpt from FileSystem.cs
public uint Create(string filename)
{
	// Get next address
	uint addr = LookupNextFree();

	// Create the entry in the table and write the data into the disk
	//...

	// Raise the event
	OnCreateCompleted(new FileSystemEventArgs(addr, filename, new byte[0], 1));

	return addr;
}
```

The events for the volume manager are:
* `ReadAddressCompleted`
* `WriteAddressCompleted`

This is an example of how to raise the event `ReadAddressCompleted` in the volume manager:

```cs
// Excerpt from VolumeManager.cs
public byte[] ReadBlock(uint address)
{
	decimal time = _seekTime + _latency + _transferTime;
	byte[] data = _blocks[address].ReadData();

	// Raise the event
	OnReadAddressCompleted(new VolumeEventArgs(time, address, data.Length));

	return data;
}
```

## Interfaces

This section shows the fields, properties, methods, and events that you must implement in order to create a file system or a volume manager.

### IFileSystem

```cs
namespace FileSystemInterface
{
    /// <summary>
    /// Represents the method that will handle FileSystem events.
    /// </summary>
    /// <param name="sender">The source of the event.</param>
    /// <param name="e">A FileSystemEventArgs that contains the
    /// data related to the action.</param>
    public delegate void FileSystemEventHandler(object sender, FileSystemEventArgs e);

    /// <summary>
    /// Interface for the File System implementation.
    /// </summary>
    public interface IFileSystem
    {
        /// <summary>
        /// Gets a reference of the Volume Manager.
        /// </summary>
        IVolume VolumeManager { get; }

        /// <summary>
        /// Gets or sets the name of the file system (for display purpose only).
        /// </summary>
        string Name { get; set; }

        /// <summary>
        /// Gets the size (on disk) of the data structure utilized
        /// by the file system.
        /// </summary>
        long Size { get; }

        /// <summary>
        /// Gets the Parameters for the file system.
        /// Use this data structure to define parameters for the file system.
        /// </summary>
        Parameters FileSystemParameters { get; }

        /// <summary>
        /// Entry point of the file system driver. This method is responsible
        /// of initializing the data structure and, if needed, write the reserved
        /// space in the volume.
        /// </summary>
        /// <param name="volume">Volume Manager object.</param>
        /// <param name="args">File System parameters (specific of each file system implementation).</param>
        void DriverEntry(IVolume volume, params object[] args);

        /// <summary>
        /// Function that creates a file.
        /// This method should raise the CreateCompleted event.
        /// </summary>
        /// <param name="filename">Name of the file to be created.</param>
        /// <returns>The block address where the file was created.</returns>
        uint Create(string filename);

        /// <summary>
        /// Function that deletes a file.
        /// This method should raise the DeleteCompleted event.
        /// </summary>
        /// <param name="filename">Name of the file to be deleted.</param>
        void Delete(string filename);

        /// <summary>
        /// Function that reads a portion or an entire file.
        /// This method should raise the ReadCompleted event.
        /// </summary>
        /// <param name="filename">Name of the file to read</param>
        /// <param name="length">The length of the data to read,
        /// starting from the beginning of the file.</param>
        /// <returns>Content of the file.</returns>
        byte[] Read(string filename, long length);

        /// <summary>
        /// Function that writes data into a file.
        /// This method should raise the WriteCompleted event.
        /// </summary>
        /// <param name="filename">Name of the file to be written into.</param>
        /// <param name="data">Data to write into the file.</param>
        void Write(string filename, byte[] data);

        /// <summary>
        /// Returns an array of FileEntryInfo object that represents
        /// the list of existing files in the volume.
        /// </summary>
        /// <returns>Array of FileEntryInfo objects.</returns>
        FileEntryInfo[] GetFileList();

        /// <summary>
        /// Returns the disk (volume) statistics such as used, free,
        /// reserved space, and disk fragmentation.
        /// </summary>
        /// <returns>DiskStatistics object with the disk statistics.</returns>
        DiskStatistics GetDiskStatistics();

        /// <summary>
        /// Occurs when OnLookupCompleted is called.
        /// </summary>
        event FileSystemEventHandler LookupCompleted;

        /// <summary>
        /// Occurs when OnCreateCompleted is called.
        /// </summary>
        event FileSystemEventHandler CreateCompleted;

        /// <summary>
        /// Occurs when OnDeleteCompleted is called.
        /// </summary>
        event FileSystemEventHandler DeleteCompleted;

        /// <summary>
        /// Occurs when OnWriteCompleted is called.
        /// </summary>
        event FileSystemEventHandler WriteCompleted;

        /// <summary>
        /// Occurs when OnReadCompleted is called.
        /// </summary>
        event FileSystemEventHandler ReadCompleted;
    }
}
```

### IVolume

```cs
namespace FileSystemInterface
{
    /// <summary>
    /// Represents the method that will handle Volume events.
    /// </summary>
    /// <param name="sender">The source of the event.</param>
    /// <param name="e">A VolumeEventArgs that contains the
    /// data related to the action.</param>
    public delegate void VolumeEventHandler(object sender, VolumeEventArgs e);

    /// <summary>
    /// Interface for the Colume implementation.
    /// </summary>
    public interface IVolume
    {
        /// <summary>
        /// Gets the volume information once formatted.
        /// This includes file system name, block count, and block size.
        /// </summary>
        VolumeFormat Format { get; }

        /// <summary>
        /// Gets the Parameters object for the volume.
        /// Use this data structure to define parameters (for instance "Seek Time") for the volume.
        /// </summary>
        Parameters VolumeParameters { get; }

        /// <summary>
        /// Function that initializes (mounts) the volume.
        /// </summary>
        /// <param name="args">Volume parameters (specific of each volume implementation).</param>
        void Init(params object[] args);

        /// <summary>
        /// Function that formats the volume.
        /// </summary>
        /// <param name="fileSystem">File system name (for display purpose only).</param>
        /// <param name="size">Size of the volume in Mebibytes</param>
        /// <param name="args">Volume parameters (specific of each volume implementation).</param>
        void FormatVolume(string fileSystem, uint size, params object[] args);

        /// <summary>
        /// Read the data from the given block address.
        /// This method should raise the ReadAddressCompleted event.
        /// </summary>
        /// <param name="address">The block address to read from.</param>
        /// <returns>Byte array that represents the data.</returns>
        byte[] ReadBlock(uint address);

        /// <summary>
        /// Reads the data from the given block address.
        /// This method should raise the ReadAddressCompleted event.
        /// </summary>
        /// <param name="address">The block address to read from.</param>
        /// <param name="args">Additional arguments.</param>
        /// <returns></returns>
        byte[] ReadBlock(uint address, params object[] args);

        /// <summary>
        /// Function that writes data into the given block address.
        /// This method should raise the WriteAddressCompleted event.
        /// </summary>
        /// <param name="data">The data to write.</param>
        /// <param name="address">The block address to write into.</param>
        void WriteBlock(byte[] data, uint address);

        /// <summary>
        /// Function that writes data into the given block address.
        /// This method should raise the WriteAddressCompleted event.
        /// </summary>
        /// <param name="data">The data to write.</param>
        /// <param name="address">The block address to write into.</param>
        /// <param name="args">Additional arguments.</param>
        void WriteBlock(byte[] data, uint address, params object[] args);

        /// <summary>
        /// Returns the length of the data in the block.
        /// </summary>
        /// <param name="address">The block address.</param>
        /// <returns>The length of the data</returns>
        int GetBlockLength(uint address);

        /// <summary>
        /// Occurs when OnReadAddressCompleted is called.
        /// </summary>
        event VolumeEventHandler ReadAddressCompleted;

        /// <summary>
        /// Occurs when OnWriteAddressCompleted is called.
        /// </summary>
        event VolumeEventHandler WriteAddressCompleted;
    }
}
```