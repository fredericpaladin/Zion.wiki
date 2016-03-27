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

## Parameters

TODO

## Events

TODO

## File System Implementation

TODO

## Volume Manager Implementation

TODO

## Interfaces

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