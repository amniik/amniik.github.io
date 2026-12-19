---
title: "FAT and Linux Filesystems: Practical Case Studies"
categories:
  - Learning Notes
  - Operating System
tags: [filesystem, FAT, FAT32, ext4, inode, allocation, journaling, Linux]
---

## 1. Introduction

A filesystem defines how data is organized, stored, retrieved, and managed on a storage device.

We have already studied the major filesystem concepts:

- Files and directories.
- Inodes and file descriptors.
- Data blocks and block allocation.
- Free-space management.
- Direct and indirect block mapping.
- Journaling, transactions, and recovery.
- Filesystem metadata and consistency.

Now let's examine how real filesystems implement these concepts.

We will use two major families as case studies:

1. **FAT (File Allocation Table):** A relatively simple filesystem family widely used in removable storage and embedded systems.
2. **Linux filesystems:** Particularly ext4, which is a widely used Linux filesystem with inodes, block groups, extents, and journaling.

These examples demonstrate that the same filesystem problems can be solved using different data structures and algorithms.

## 2. FAT Filesystem

FAT stands for File Allocation Table.

It was originally designed as a relatively simple filesystem for managing files on storage devices.

FAT is commonly encountered in:
- USB flash drives.
- SD cards.
- Removable storage.
- Embedded systems.
- EFI System Partitions (commonly FAT32).

FAT has several variants:

| Variant | Characteristics |
|---|---|
| FAT12 | Uses 12-bit allocation entries; historically used on floppy disks. |
| FAT16 | Uses 16-bit allocation entries; used in older storage devices. |
| FAT32 | Uses 32-bit entries, with 28 bits used for cluster numbers and allocation states. |

FAT32 is still widely supported, although it has limitations such as a maximum individual file size of approximately 4 GiB minus 1 byte.

### 2.1 FAT Architecture

A FAT filesystem is generally organized into these regions:

```text
+----------------------------+
| Boot Sector / Reserved     |
|                            |
| - Boot information         |
| - Filesystem parameters    |
+----------------------------+
| FAT Copy 1                 |
|                            |
| Allocation information     |
+----------------------------+
| FAT Copy 2 (optional)      |
|                            |
| Backup allocation info     |
+----------------------------+
| Root Directory (FAT12/16)  |
|                            |
| FAT32: Root is a cluster   |
+----------------------------+
| Data Region                |
|                            |
| - Directories              |
| - File contents            |
+----------------------------+
```

The exact layout depends on the FAT variant and filesystem parameters.

The important components are:

- **Boot sector:** Contains filesystem parameters, such as bytes per sector and sectors per cluster.
- **FAT:** Stores the allocation state and cluster-chain information.
- **Root directory:** Stores directory entries. In FAT32, the root directory is stored in the data region like other directories.
- **Data region:** Contains file and directory clusters.

### 2.2 Clusters: The Allocation Unit

FAT allocates storage in units called **clusters**.

A cluster consists of one or more consecutive sectors.

For example:

```text
Sector size:      512 bytes
Sectors/cluster:  8

Cluster size = 512 * 8 = 4096 bytes
```

If a file contains 10,000 bytes, it needs:

```text
Cluster 1: 4096 bytes
Cluster 2: 4096 bytes
Cluster 3: 4096 bytes

Total allocated: 12288 bytes
```

The remaining space in the final cluster is unused by that file.

This is an example of **internal fragmentation**: the allocation unit is larger than the amount of data that needs to be stored.

A filesystem can use larger clusters to reduce allocation metadata overhead, but larger clusters may waste more space for small files.

### 2.3 File Allocation Table

The central data structure in FAT is the File Allocation Table.

It is an array containing one entry per data cluster.

Each entry indicates whether a cluster is:
- Free.
- Allocated and followed by another cluster.
- The final cluster of a file.
- Reserved or marked as bad.

For example, consider a file occupying three clusters:

```text
File: report.txt

FAT:

Cluster 2  ->  5
Cluster 5  ->  8
Cluster 8  ->  EOC
```

EOC means End Of Chain.

The file's cluster chain is:

```text
Cluster 2
    |
    v
Cluster 5
    |
    v
Cluster 8
    |
    v
   EOC
```

The directory entry stores the starting cluster. The filesystem follows the FAT entries to find the remaining clusters.

This is how FAT maps a file to its data.

### 2.4 How FAT Locates File Contents

Suppose a directory entry contains:

```text
Filename:       report.txt
Starting cluster: 2
File size:      10000 bytes
```

To read the file:

1. Read the directory entry.
2. Obtain the starting cluster (2).
3. Look up FAT entry 2.
4. Discover that the next cluster is 5.
5. Look up FAT entry 5.
6. Discover that the next cluster is 8.
7. Look up FAT entry 8.
8. Discover EOC.

The filesystem now knows the complete cluster chain.

```text
Directory entry
       |
       | starting cluster = 2
       v
      FAT
       |
       +---- 2 -> 5
       |
       +---- 5 -> 8
       |
       +---- 8 -> EOC
       |
       v
Data region

Cluster 2 -> Cluster 5 -> Cluster 8
```

This structure is conceptually similar to a linked list.

Each cluster points to the next cluster through its FAT entry.

**Important:** The next cluster does not have to be physically adjacent to the current cluster. Files can become fragmented over time.

### 2.5 Directory Entries in FAT

Unlike Unix-like filesystems, traditional FAT does not use a separate inode structure.

A directory contains directory entries that store file information.

A simplified FAT directory entry includes:

| Field | Purpose |
|---|---|
| Name | Filename and extension |
| Attributes | Read-only, hidden, system, directory, etc. |
| Creation time | File creation timestamp |
| Modification time | Last modification timestamp |
| Starting cluster | First cluster of file contents |
| File size | File size in bytes |

For example:

```text
Directory: /documents

+----------------------+------------------+
| Filename             | Starting cluster |
+----------------------+------------------+
| report.txt           | 2                |
| image.jpg            | 15               |
| notes.txt            | 30               |
+----------------------+------------------+
```

The directory entry provides the starting point for finding the file's contents.

In FAT, the directory entry itself stores much of the metadata that an inode would store in a Unix-like filesystem.

There is no separate inode number that identifies the file in the same way as ext4.

FAT also supports long filenames through additional directory entries associated with a file's short-name entry.

### 2.6 Free-Space Management in FAT

FAT uses its allocation table to determine which clusters are free.

A FAT entry marked as free indicates that the corresponding data cluster can be allocated.

For example:

```text
FAT:

Cluster 2  ->  5
Cluster 5  ->  8
Cluster 8  ->  EOC
Cluster 9  ->  FREE
Cluster 10 ->  FREE
Cluster 11 ->  20
Cluster 20 ->  EOC
```

When a new file needs storage, the filesystem finds free clusters and connects them into a chain.

```text
Before:

Cluster 9  -> FREE
Cluster 10 -> FREE

After allocation:

Cluster 9  -> 10
Cluster 10 -> EOC
```

The FAT is therefore responsible for both:
- Tracking allocation state.
- Mapping a file's cluster chain.

This is an important difference from ext4, which maintains separate allocation bitmaps and file block mappings.

### 2.7 FAT Limitations

The linked-chain approach has some disadvantages.

**1. Sequential traversal**

To locate a cluster near the end of a file, the filesystem may need to follow many FAT entries.

For example, locating the 1,000th cluster may require traversing a long chain unless useful information is cached.

**2. Fragmentation**

As files are extended and deleted, their clusters may become scattered across the storage device.

```text
File A:

Cluster 2 -> Cluster 15 -> Cluster 40 -> Cluster 80
```

Reading a fragmented file may require accessing non-contiguous regions.

**3. Metadata overhead**

The FAT must maintain an entry for every data cluster.

**4. Limited metadata**

Traditional FAT directory entries provide fewer metadata and permission features than Unix-like inode-based filesystems.

**5. Crash consistency**

FAT does not have a built-in journaling mechanism comparable to ext4's JBD2 journal.

A crash during an update can leave inconsistent allocation chains or directory information.

Tools such as `fsck.fat` can inspect and repair some filesystem inconsistencies, but repair is not equivalent to journal-based recovery.

---

## 3. Linux Filesystems: ext4 Case Study

Linux supports many filesystem types, including:

- ext2
- ext3
- ext4
- XFS
- Btrfs
- F2FS
- tmpfs

They have different internal designs and trade-offs.

We will use ext4 as the primary case study because it illustrates many of the concepts discussed earlier.

### 3.1 ext4 Architecture

A simplified ext4 filesystem layout:

```text
+----------------------------------+
| Boot Block                       |
+----------------------------------+
| Block Group 0                    |
|                                  |
| - Superblock / Group Descriptors |
| - Block Bitmap                   |
| - Inode Bitmap                   |
| - Inode Table                    |
| - Data Blocks                    |
+----------------------------------+
| Block Group 1                    |
|                                  |
| - Block Bitmap                   |
| - Inode Bitmap                   |
| - Inode Table                    |
| - Data Blocks                    |
+----------------------------------+
| Block Group 2                    |
|                                  |
| - Block Bitmap                   |
| - Inode Bitmap                   |
| - Inode Table                    |
| - Data Blocks                    |
+----------------------------------+
| ...                              |
+----------------------------------+
| Journal (JBD2)                   |
+----------------------------------+
```

This is a conceptual view, not a literal fixed ordering. The actual layout depends on filesystem features and configuration. Journal blocks may be located within the filesystem or, in some configurations, on an external device.

Important components:

- **Superblock:** Contains filesystem-wide information.
- **Block group descriptors:** Describe block groups and locate their allocation metadata.
- **Block bitmap:** Tracks allocated and free data blocks.
- **Inode bitmap:** Tracks allocated and free inode slots.
- **Inode table:** Contains inode structures.
- **Data blocks:** Store file contents, directory data, and other filesystem data.
- **Journal:** Records transactions used for crash recovery.

### 3.2 Inodes

Unlike FAT, ext4 uses inodes to represent filesystem objects.

An inode stores metadata such as:

- File type and permissions.
- Owner and group IDs.
- File size.
- Timestamps.
- Link count.
- Data block mapping information.

A simplified inode:

```text
+-----------------------------+
| Inode                       |
+-----------------------------+
| File type                   |
| Permissions                 |
| Owner / Group               |
| File size                   |
| Timestamps                  |
| Link count                  |
| Extent tree / block mapping |
+-----------------------------+
```

The inode does not normally store the filename.

Instead, directory entries map filenames to inode numbers.

For example:

```text
Directory: /documents

+----------------------+------------+
| Filename             | Inode      |
+----------------------+------------+
| report.txt           | 1001       |
| image.jpg            | 1002       |
| notes.txt            | 1003       |
+----------------------+------------+
```

The inode number identifies the inode within its filesystem.

This separation provides several useful properties:

- Multiple filenames can reference the same inode through hard links.
- A file can be renamed without changing its inode.
- File metadata and directory naming are managed independently.

### 3.3 Data Block Mapping: Indirect Blocks and Extents

A filesystem must know where a file's data is stored.

Traditional Unix filesystems often use direct and indirect block pointers.

A simplified traditional inode mapping:

```text
Inode
 |
 +--> Direct pointers
 |
 +--> Single indirect block
 |
 +--> Double indirect block
 |
 +--> Triple indirect block
```

This approach supports files of different sizes, but large files can require several levels of pointer traversal.

Modern ext4 normally uses **extents**.

An extent describes a contiguous range of filesystem blocks:

```text
Extent:
    Logical start block: 0
    Physical start block: 5000
    Length:               100 blocks
```

This means that logical file blocks 0–99 are stored in physical filesystem blocks 5000–5099.

A file can have multiple extents:

```text
File logical blocks:

0 - 99       -> Physical blocks 5000 - 5099
100 - 149    -> Physical blocks 9000 - 9049
150 - 249    -> Physical blocks 12000 - 12099
```

Extents reduce mapping metadata when a file occupies contiguous regions.

For large or fragmented files, ext4 can organize extents in a tree.

### 3.4 Directories

In ext4, directories are filesystem objects with their own inodes.

Their data blocks contain directory entries mapping names to inode numbers.

```text
Root directory inode
        |
        v
Directory data blocks
        |
        +---- home       -> inode 200
        |
        +---- etc        -> inode 300
        |
        +---- var        -> inode 400
```

The `home` directory has its own inode and directory contents.

```text
/home directory
       |
       v
Directory entries
       |
       +---- user       -> inode 501
       |
       +---- admin      -> inode 502
```

For large directories, ext4 can use HTree indexing to speed up filename lookup.

The important distinction is:

- A directory entry answers: Which inode belongs to this filename?
- An inode answers: Where is this file's metadata and content mapping?
- An extent tree answers: Which physical filesystem blocks contain the file's data?

### 3.5 Free-Space Management

ext4 uses block and inode bitmaps.

The block bitmap tracks free and allocated blocks, while the inode bitmap tracks free and allocated inode slots.

For example:

```text
Block bitmap:

Block:  0 1 2 3 4 5 6 7 8 9
State:  1 1 0 0 1 0 1 0 0 1

1 = allocated
0 = free
```

The filesystem can find free blocks by searching the relevant bitmap.

ext4 also uses block groups and allocation heuristics to improve locality and reduce fragmentation.

The inode bitmap is independent of the block bitmap.

An empty file can have an allocated inode without having any data blocks allocated for its contents.

This is an important difference from FAT, where allocation and file mapping are represented through the FAT cluster entries.

---

## 4. FAT vs. ext4: Comparing the Internal Designs

Now we can compare how both filesystems solve the same problems.

| Concept | FAT32 | ext4 |
|---|---|---|
| File identification | Directory entry and starting cluster | Inode number |
| Metadata | Stored largely in directory entries | Stored in inode |
| Directory contents | Directory entries | Directory entries mapping names to inode numbers |
| File allocation unit | Cluster | Filesystem block |
| File block mapping | Linked cluster chain in FAT | Extents by default |
| Free-space tracking | FAT entries | Block bitmap |
| Inode allocation | No separate inode table | Inode bitmap and inode table |
| Journaling | No built-in journal | JBD2 journal |
| Hard links | Not supported in the Unix inode sense | Supported |
| Unix permissions | No native Unix permission model | Supported |
| Recovery | Filesystem checking and repair | Journal replay and filesystem checking |

### 4.1 FAT: Allocation and Mapping Are Combined

In FAT, the same table handles two responsibilities:

1. Indicating whether a cluster is free or allocated.
2. Identifying the next cluster in a file's chain.

```text
Directory entry
      |
      v
Starting cluster
      |
      v
     FAT
      |
      +----> Next cluster
      |
      +----> Next cluster
      |
      +----> End of chain
```

### 4.2 ext4: Responsibilities Are Separated

ext4 uses different structures for different responsibilities:

```text
Directory entry
      |
      v
Inode number
      |
      v
Inode
      |
      v
Extent tree
      |
      v
Physical filesystem blocks
```

Allocation is managed separately:

```text
Block bitmap  -> Which blocks are free?
Inode bitmap  -> Which inode slots are free?
```

This separation makes it easier to support Unix-like filesystem features and more sophisticated allocation strategies.

---

## 5. Creating a File: FAT vs. ext4

Let's follow the same operation in both filesystems.

Assume an application creates:

```text
/documents/report.txt
```

### 5.1 Creating a File in FAT

A simplified sequence:

1. Find the parent directory.
2. Find an available directory entry.
3. Create a directory entry containing the filename and metadata.
4. When file data is written, find free clusters.
5. Update FAT entries to connect the allocated clusters.
6. Store the starting cluster and file size in the directory entry.

```text
Directory entry:
    report.txt
    starting cluster = 10

FAT:
    10 -> 15
    15 -> 20
    20 -> EOC

Data:
    Cluster 10
    Cluster 15
    Cluster 20
```

The file's directory entry points to the first cluster, and the FAT provides the rest of the mapping.

### 5.2 Creating a File in ext4

A simplified sequence:

1. Resolve the parent directory.
2. Allocate an inode using the inode bitmap.
3. Initialize the inode.
4. Add a directory entry mapping `report.txt` to the new inode number.
5. When data is written, allocate filesystem blocks.
6. Update the inode's extent mapping.
7. Journal the relevant metadata changes according to the filesystem's journaling rules.

```text
Directory entry:
    report.txt -> inode 1001

Inode 1001:
    size = 10000 bytes
    extent tree:
        logical 0-2 -> physical 5000-5002

Block bitmap:
    blocks 5000-5002 = allocated
```

Notice that creating an empty file does not necessarily allocate data blocks. The inode and directory entry can exist before file contents are written.

---

## 6. Reading a File: FAT vs. ext4

Suppose the application executes:

```c
int fd = open("/documents/report.txt", O_RDONLY);
read(fd, buffer, 4096);
```

The application uses a file descriptor, but the filesystem must resolve the file's location on storage.

### 6.1 FAT Read Path

```text
Application
    |
    v
VFS / FAT filesystem driver
    |
    v
Find directory entry
    |
    v
Get starting cluster
    |
    v
Follow FAT chain
    |
    v
Find required data cluster
    |
    v
Block layer
    |
    v
Storage driver / device
```

The filesystem follows the cluster chain to find the required data.

### 6.2 ext4 Read Path

```text
Application
    |
    v
System call: read(fd, ...)
    |
    v
VFS
    |
    v
Open file description
    |
    v
ext4 inode
    |
    v
Extent mapping
    |
    v
Page cache / block layer
    |
    v
Storage driver / device
```

The file descriptor references an open file description, which refers to the filesystem object.

The inode and extent mapping identify the file's data blocks.

The page cache may satisfy the read without accessing the physical device.

**Important:** These are conceptual paths. Linux VFS and filesystem operations are more involved, and a read may be satisfied entirely from memory.

---

## 7. Crash Consistency and Recovery

The two filesystem families also differ in how they handle interrupted operations.

### 7.1 FAT Recovery

FAT does not provide a built-in journal comparable to ext4.

Consider a file extension:

```text
Before:

Cluster 10 -> 15 -> EOC
```

The filesystem needs to extend the file:

```text
After:

Cluster 10 -> 15 -> 20 -> 25 -> EOC
```

This requires multiple updates:

1. Allocate clusters 20 and 25.
2. Update the FAT chain.
3. Update the file size in the directory entry.

A crash between these updates can leave inconsistent metadata.

For example:
- A cluster may be allocated but not referenced by any file.
- A chain may be broken.
- A directory entry may contain an incorrect file size.

A checking and repair utility such as `fsck.fat` can detect and repair certain inconsistencies.

However, it cannot always reconstruct the original intended state.

### 7.2 ext4 Recovery

ext4 uses JBD2 for journaling.

Consider a metadata transaction that extends a file:

```text
Transaction:
    Update inode size
    Update extent mapping
    Update allocation bitmap
```

A simplified process:

```text
1. Prepare metadata changes
          |
          v
2. Write transaction to journal
          |
          v
3. Commit transaction
          |
          v
4. Apply metadata to normal locations
```

If a crash happens after step 3 but before step 4, ext4 can replay the committed transaction during recovery.

This helps ensure that the filesystem's metadata structures remain consistent.

### 7.3 Important Difference: Consistency Is Not Durability

Even with journaling, not every application write is guaranteed to survive a crash.

For example, ext4's default `data=ordered` mode journals metadata but does not journal all file data.

An application that requires stronger durability guarantees may need to use:

- `fsync(fd)` to synchronize file data and required metadata.
- `fdatasync(fd)` to synchronize file data and metadata needed to retrieve it.
- `fsync(dirfd)` when it also needs to ensure that a directory-entry change, such as file creation or rename, is durable.

The exact guarantees depend on filesystem behavior, mount options, and storage-device flush correctness.

---

## 8. Why Do Different Filesystems Exist?

FAT and ext4 demonstrate different design priorities.

### FAT: Simplicity and Compatibility

FAT has a relatively simple structure:

- Directory entries store file metadata.
- A central allocation table tracks cluster chains.
- No separate inode table is required.
- It is widely supported by different operating systems and devices.

Its simplicity makes it useful for removable storage and firmware environments.

However, it lacks many features expected from modern general-purpose operating-system filesystems.

### ext4: General-Purpose Linux Filesystem

ext4 is designed for general-purpose Linux workloads.

It provides:

- Inode-based file identity.
- Unix ownership and permissions.
- Hard links and symbolic links.
- Extent-based file mapping.
- Block-group allocation.
- Journaling and crash recovery.
- Large filesystem and file support.
- Integration with Linux VFS and page cache.

It is more sophisticated because it must support a richer set of filesystem requirements.

---

## 9. Other Linux Filesystems

ext4 is not the only filesystem used on Linux.

Understanding a few other implementations helps illustrate the range of filesystem designs.

| Filesystem | Main design characteristics | Typical use |
|---|---|---|
| ext2 | Inode-based, no journal | Legacy systems and some constrained environments |
| ext3 | ext2 lineage with journaling | Older Linux installations |
| ext4 | Extents, block groups, JBD2 journaling | General-purpose Linux storage |
| XFS | Extents, allocation groups, journaling | Large filesystems and high-throughput workloads |
| Btrfs | Copy-on-write, checksums, snapshots, subvolumes | Advanced Linux storage management |
| F2FS | Flash-friendly filesystem design | Flash-based storage |
| tmpfs | Memory-backed filesystem, uses virtual memory | Temporary files and shared memory |

A few important observations:

- **ext2:** Similar to ext4 in its inode-based organization, but without a journal.
- **ext3:** Introduced journaling while retaining much of the ext2 design.
- **XFS:** Uses allocation groups to support scalable parallel allocation and journaling for metadata consistency.
- **Btrfs:** Uses CoW structures and checksums, with features such as snapshots and subvolumes.
- **F2FS:** Designed around the characteristics of flash storage.
- **tmpfs:** Uses memory and can use swap; it is not a conventional persistent disk filesystem.

## 10. Final Mental Model

The most important lesson is that a filesystem must solve several independent but connected problems.

| Problem | FAT solution | ext4 solution |
|---|---|---|
| Identify a file | Directory entry | Inode number |
| Store file metadata | Directory entry | Inode |
| Map file contents | FAT cluster chain | Extent tree |
| Track free storage | FAT entries | Block bitmap |
| Track free file objects | Directory-entry availability | Inode bitmap |
| Organize directories | Directory entries | Directory entries and inode references |
| Handle interrupted updates | Checking and repair | JBD2 journal replay |
| Support file identity independent of names | Limited | Inodes and hard links |

A filesystem is therefore more than a way to store filenames and file contents.

It is a collection of data structures and algorithms responsible for:

1. Naming and identifying objects.
2. Organizing directories.
3. Mapping logical file offsets to physical storage.
4. Allocating and reclaiming storage.
5. Enforcing access permissions.
6. Maintaining consistency after failures.

The FAT and ext4 case studies show that these responsibilities are common to filesystems, while their internal implementations can be very different.
