---
title: "Filesystem Design: Storage Layout, Allocation, and Inode Indexing"
categories:
  - Learning Notes
  - Operating System
tags: [operating-systems, filesystem, inode, bitmap, free-space-management, block-allocation, ext4, storage]
---

# Filesystem Design: Storage Layout, Allocation, and Inode Indexing

## 1. Introduction

A filesystem is responsible for organizing a storage device and managing the lifecycle of the data stored on it.

A storage device provides a sequence of addressable blocks. A filesystem transforms this low-level storage into logical objects such as files and directories.

To do this, a filesystem must solve several problems:

1. How do we organize storage into files and directories?
2. How do we identify files and store their metadata?
3. How do we map file offsets to physical storage blocks?
4. How do we find available blocks when creating or growing a file?
5. How do we release blocks when deleting a file?
6. How do we keep filesystem metadata consistent after a crash?

These responsibilities require several data structures and algorithms.

This document focuses on traditional inode-based filesystem design and uses ext2/ext4 concepts as examples.

---

## 2. Overall Filesystem Structure

A filesystem divides a storage device into logical blocks and reserves some of those blocks for metadata.

A simplified filesystem layout looks like this:

```text
+------------------------------------------------+
|                 Boot Block                     |
+------------------------------------------------+
|                 Superblock                     |
+------------------------------------------------+
|             Filesystem Metadata                |
|                                                |
|  +------------------+  +--------------------+  |
|  | Block Bitmap     |  | Inode Bitmap       |  |
|  +------------------+  +--------------------+  |
|  | Inode Table                               |  |
|  +-------------------------------------------+  |
+------------------------------------------------+
|                 Data Blocks                    |
|                                                |
|  File contents, directory entries, metadata    |
+------------------------------------------------+
```

This is a conceptual layout, not the exact physical layout of every filesystem.

For example, ext2 and ext4 divide the filesystem into block groups. Each group contains its own allocation metadata and data regions, improving locality and reducing the need to manage the entire device as one large allocation area.

Let's understand the components.

---

## 3. Main Filesystem Components

### 3.1 Boot Block

The boot block is traditionally a reserved region at the beginning of a storage device or partition.

It may contain bootloader-related code or information.

Its purpose is related to booting the computer, not ordinary file storage.

A filesystem can exist without containing executable boot code in its boot region.

### 3.2 Superblock

The superblock contains information describing the filesystem as a whole.

It is one of the most important filesystem metadata structures.

Typical information includes:

- Filesystem size.
- Block size.
- Total number of blocks.
- Total number of inodes.
- Number of free blocks.
- Number of free inodes.
- Filesystem state.
- Filesystem-specific configuration and feature flags.

For example:

```text
Superblock
+--------------------------------+
| Filesystem size                |
| Block size                     |
| Total blocks                   |
| Free blocks                    |
| Total inodes                   |
| Free inodes                    |
| Filesystem state               |
| Feature flags                  |
+--------------------------------+
```

The filesystem uses this information to understand the storage layout and manage available resources.

Filesystems often maintain backup copies of important superblock information for recovery.

### 3.3 Inode Table

The inode table contains inode records.

Each inode describes a filesystem object, such as:

- Regular files.
- Directories.
- Symbolic links.
- Device files.
- Other filesystem object types.

An inode contains metadata and information used to locate the object's contents.

For example:

```text
Inode Table
+----------------------+
| Inode 1001           |
+----------------------+
| Inode 1002           |
+----------------------+
| Inode 1003           |
+----------------------+
| Inode 1004           |
+----------------------+
```

An inode number identifies an inode within its filesystem.

The inode does not normally contain the filename. Directories provide the mapping from filenames to inode numbers.

### 3.4 Data Blocks

Data blocks store the actual contents of files.

For example:

```text
File: notes.txt

Inode 1001
    |
    v
Data block mapping
    |
    +----> Block 500
    |
    +----> Block 800
    |
    +----> Block 801
```

The filesystem uses the inode's mapping information to locate the blocks belonging to a file.

Data blocks can contain:

- File contents.
- Directory entries.
- Symbolic-link contents.
- Other filesystem data, depending on the implementation.

Not every filesystem reserves separate regions exclusively for each of these purposes.

---

## 4. Free-Space Management

One of the most important filesystem responsibilities is tracking which storage blocks are available.

Suppose a filesystem has 10,000 blocks.

Some blocks contain:

- Filesystem metadata.
- Directory contents.
- File data.

When an application creates a file or writes more data, the filesystem needs to find free blocks.

When a file is deleted, its blocks may become available again.

There are several ways to manage free space.

### 4.1 Bitmap Allocation

A bitmap represents the allocation state of storage blocks using bits.

Each bit corresponds to one block.

For example:

```text
Block number:  0 1 2 3 4 5 6 7 8 9

Bitmap:        1 1 0 0 1 0 1 0 0 1
```

Assume:

- `1` means allocated.
- `0` means free.

The bitmap tells the filesystem which blocks are available.

For example:

```text
Block 0: Allocated
Block 1: Allocated
Block 2: Free
Block 3: Free
Block 4: Allocated
Block 5: Free
Block 6: Allocated
Block 7: Free
Block 8: Free
Block 9: Allocated
```

When the filesystem needs a block, it searches the bitmap for a zero bit.

After allocating block 2:

```text
Before: 1 1 0 0 1 0 1 0 0 1
After:  1 1 1 0 1 0 1 0 0 1
```

When block 2 is released, its bit is cleared.

#### How much space does a bitmap require?

A bitmap uses one bit per managed block.

Suppose a filesystem contains 1 TiB of storage and uses 4 KiB blocks.

Number of blocks:

\[
\frac{2^{40}}{2^{12}} = 2^{28}
\]

The bitmap requires:

\[
\frac{2^{28}}{8} = 2^{25} \text{ bytes}
\]

That is 32 MiB.

So a bitmap representing 1 TiB of storage using 4 KiB blocks requires only 32 MiB of space.

#### Advantages

- Simple representation.
- Low metadata overhead.
- Easy to find contiguous free regions using runs of zero bits.
- Allocation state is compact and predictable.

#### Disadvantages

- Searching a very large bitmap can be expensive.
- Concurrent allocation requires synchronization.
- Fragmentation can make finding large contiguous regions difficult.

Filesystems optimize bitmap searches using word-level operations, allocation hints, and grouping.

### 4.2 Free List

Another approach is to maintain a linked list of free blocks.

Each free block contains a reference to the next free block, or the filesystem maintains a separate structure containing free-block references.

For example:

```text
Free Block List

Head
 |
 v
+--------+     +--------+     +--------+
| Block 5| --> | Block 9| --> | Block 20|
+--------+     +--------+     +--------+
                                  |
                                  v
                               NULL
```

To allocate a block, the filesystem removes one block from the list.

To release a block, it adds that block back to the list.

#### Advantages

- Simple allocation and release.
- Can allocate a block without scanning a large bitmap.
- The free-space list can grow dynamically.

#### Disadvantages

- Finding contiguous free blocks is difficult.
- Traversing the list can require additional I/O.
- Corruption of the list can affect free-space management.
- Maintaining and synchronizing the list can be expensive.

A simple free list is not necessarily efficient for workloads that need large contiguous allocations.

### 4.3 Grouping

Grouping is an optimization of free-list-based approaches.

Instead of storing only one next-block reference in each free block, a free block can contain addresses of several other free blocks.

For example:

```text
Free block
+----------------------------+
| Address of block 10        |
| Address of block 15        |
| Address of block 20        |
| Address of block 25        |
| Pointer to another group   |
+----------------------------+
```

This reduces the number of times the filesystem must traverse the list.

### 4.4 Counting

Counting records the beginning of a contiguous free region and the number of consecutive free blocks.

For example:

```text
Start block: 100
Length:      20
```

This represents:

```text
Blocks 100 through 119 are free.
```

Instead of storing 20 individual block addresses, the filesystem stores one starting address and one count.

This is particularly useful when free space is available in contiguous runs.

### 4.5 Comparing Free-Space Management Techniques

| Technique | Main idea | Main advantage | Main limitation |
|---|---|---|---|
| Bitmap | One bit per block | Compact and supports contiguous searches | May require scanning |
| Free list | Link free blocks | Simple allocation | Poor contiguous allocation |
| Grouping | Store multiple free-block references together | Reduces traversal | More complex metadata |
| Counting | Store start and length of free runs | Efficient for contiguous regions | Depends on available free runs |

Modern filesystems often use more sophisticated allocation structures rather than a simple linked list.

For example, ext4 uses block and inode bitmaps within block groups, together with allocation heuristics and other metadata to manage free space.

---

## 5. Inode Allocation and Inode Bitmap

So far, we have discussed allocating data blocks.

But a filesystem also needs to allocate inodes.

When a new file is created, the filesystem needs an available inode to represent it.

A common approach is to use an inode bitmap.

Each bit represents an inode slot.

```text
Inode number:  100 101 102 103 104 105

Inode bitmap:   1   1   0   1   0   0
```

Assuming `1` means allocated:

- Inode 100 is allocated.
- Inode 101 is allocated.
- Inode 102 is free.
- Inode 103 is allocated.
- Inodes 104 and 105 are free.

When creating a file, the filesystem finds a free inode and marks its bit as allocated.

The filesystem then initializes the inode metadata.

### Data-block bitmap vs. inode bitmap

These two structures manage different resources.

| Bitmap | Tracks |
|---|---|
| Block bitmap | Allocation state of data/storage blocks |
| Inode bitmap | Allocation state of inode slots |

Creating a file generally requires both an inode and directory-entry space. Allocating data blocks may happen later, when the file receives data.

For example, creating an empty file does not necessarily require allocating a data block for its contents.

---

## 6. File Block Mapping: How Does an Inode Find Data?

The filesystem needs a way to map a logical file offset to the physical blocks containing the data.

An inode must therefore contain or reference a block-mapping structure.

There are multiple ways to implement this.

### 6.1 Direct Block Pointers

A simple design stores pointers to data blocks directly in the inode.

For example, assume an inode has 12 direct pointers:

```text
Inode
+--------------------------+
| Direct pointer 0         | ----> Data block 100
| Direct pointer 1         | ----> Data block 101
| Direct pointer 2         | ----> Data block 150
| ...                      |
| Direct pointer 11        | ----> Data block 300
+--------------------------+
```

Each pointer identifies one data block.

This approach is efficient for small files because the filesystem can find the data without traversing additional index blocks.

However, it has a scalability problem.

A large file may require thousands or millions of data blocks. Storing all those pointers directly in the inode would require an enormous inode.

### 6.2 Single Indirect Pointer

To support larger files, an inode can contain a pointer to an indirect block.

An indirect block is a filesystem block containing pointers to data blocks.

```text
                 Inode
                   |
                   | Single indirect pointer
                   v
             +------------------+
             | Indirect block   |
             +------------------+
             | Pointer 0        | ----> Data block 500
             | Pointer 1        | ----> Data block 501
             | Pointer 2        | ----> Data block 700
             | Pointer 3        | ----> Data block 701
             | ...              |
             +------------------+
```

Suppose:

- Block size = 4 KiB.
- Pointer size = 4 bytes.

The indirect block can contain:

\[
N = \frac{4096}{4} = 1024
\]

So one indirect block can reference 1024 data blocks.

The inode stores only one pointer to this index block, rather than storing all 1024 data-block addresses itself.

### 6.3 Double Indirect Pointer

What if the file becomes even larger?

A double indirect pointer introduces another level.

The inode points to a block containing pointers to single-indirect blocks.

```text
                    Inode
                      |
                      | Double indirect pointer
                      v
              +------------------+
              | Double indirect  |
              | block            |
              +------------------+
                 |            |
                 v            v
          +-------------+  +-------------+
          | Indirect    |  | Indirect    |
          | block       |  | block       |
          +-------------+  +-------------+
             |    |           |    |
             v    v           v    v
           Data blocks      Data blocks
```

With 1024 pointers per index block:

\[
1024 \times 1024 = 1,048,576
\]

A double indirect pointer can reference more than one million data blocks.

### 6.4 Triple Indirect Pointer

A triple indirect pointer adds another level:

```text
Inode
  |
  v
Triple indirect block
  |
  v
Double indirect blocks
  |
  v
Single indirect blocks
  |
  v
Data blocks
```

The number of data blocks that can be referenced is:

\[
1024^3 = 1,073,741,824
\]

### 6.5 Complete Traditional Inode Structure

A traditional Unix inode can combine direct and indirect pointers:

```text
                    Inode
             +-------------------+
             | Metadata          |
             +-------------------+
             | Direct 0          | ----> Data block
             | Direct 1          | ----> Data block
             | ...               |
             | Direct 11         | ----> Data block
             +-------------------+
             | Single indirect   | ----> Index block
             +-------------------+
             | Double indirect   | ----> Index block
             +-------------------+
             | Triple indirect   | ----> Index block
             +-------------------+
```

This design provides:

- Efficient access to small files through direct pointers.
- Support for larger files through indirect indexing.
- A relatively small, fixed-size inode.
- Additional metadata allocation only when necessary.

**Important:** Multi-level indexing does not eliminate the need to track data-block addresses. It distributes those addresses across separate index blocks rather than storing all of them directly in the inode.

### 6.6 Cost of Indirection

More indexing levels mean more metadata lookups.

For example:

```text
Direct:
Inode -> Data block

Single indirect:
Inode -> Indirect block -> Data block

Double indirect:
Inode -> Double indirect -> Indirect -> Data block

Triple indirect:
Inode -> Triple indirect -> Double indirect -> Indirect -> Data block
```

If the required metadata blocks are not cached, the filesystem may need additional storage reads to reach the data.

This is why indirect indexing has a performance trade-off.

Metadata caching reduces the cost when the same mappings are accessed repeatedly.

---

## 7. Extents: A More Modern Mapping Strategy

Traditional indirect pointers represent individual data-block addresses.

However, many files contain large contiguous regions of data.

Instead of storing an individual pointer for every block, a filesystem can describe a range of consecutive blocks using an extent.

An extent contains information such as:

- Starting logical file block.
- Starting physical filesystem block.
- Length of the extent.

For example:

```text
Logical file blocks       Physical filesystem blocks

0 - 99             --->   1000 - 1099
100 - 199          --->   5000 - 5099
200 - 299          --->   8000 - 8099
```

This can represent 300 logical file blocks using only three extent records.

### Why use extents?

Suppose a file has 1000 consecutive blocks.

With individual block pointers, the filesystem needs 1000 block addresses.

With an extent, it may need only:

```text
Starting block: 1000
Length:         1000
```

This reduces metadata overhead and can make large sequential files easier to manage.

### Extent trees

Large or fragmented files may need many extents.

An extent tree organizes extent records hierarchically:

```text
                 Inode
                   |
                   v
              Extent tree
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Extents  Extents  Extents
          |        |        |
          v        v        v
       Data     Data     Data
       blocks   blocks   blocks
```

This is another example of hierarchical indexing.

### Traditional indirect blocks vs. extents

| Property | Indirect pointers | Extents |
|---|---|---|
| Mapping unit | Individual data block | Contiguous block range |
| Metadata overhead | Can be high for large files | Often lower for contiguous files |
| Small files | Efficient with direct pointers | Efficient with compact extent records |
| Large sequential files | Many block pointers | Can use a small number of extents |
| Fragmented files | Can represent arbitrary blocks | May require many extents |

Modern ext4 normally uses extents for file data mapping. Its extent trees are stored through inode-related metadata and additional tree blocks when needed.

---

## 8. Directory Storage

Directories are filesystem objects, and their contents must also be stored somewhere.

A directory's inode identifies the directory object and provides access to its directory data.

Directory data contains entries mapping names to inode numbers.

For example:

```text
Directory: /home/amir

Directory data
+----------------+-------------+
| Filename       | Inode       |
+----------------+-------------+
| notes.txt      | 1001        |
| report.pdf     | 1002        |
| projects       | 1003        |
+----------------+-------------+
```

When the filesystem looks up `notes.txt`, it searches the directory entries and obtains inode 1001.

The inode then provides the metadata and block mapping information for that file.

Directories may use different lookup structures.

For example, a simple directory could be represented as a sequence of entries. Searching a large directory this way would require scanning many entries.

Modern filesystems optimize directory lookup using structures such as hashes and indexes.

Ext4 supports directory indexing using an HTree structure.

This allows more efficient lookup in large directories.

---

## 9. Putting the Components Together

Let's follow the lifecycle of creating and writing a new file.

Suppose an application executes:

```c
int fd = open("notes.txt", O_CREAT | O_WRONLY, 0644);

write(fd, "Hello filesystem!", 17);
```

### Step 1: Directory lookup

The filesystem resolves the parent directory and checks whether `notes.txt` already exists.

If it does not exist, the filesystem needs to create a new directory entry.

### Step 2: Allocate an inode

The filesystem searches the inode bitmap for a free inode slot.

For example:

```text
Inode bitmap:

Before: 1 1 1 0 1 0 0 1
                     ^
                  Free inode

After:  1 1 1 1 1 0 0 1
```

It allocates and initializes the inode.

At this point, the file has an inode, but it may not have any data blocks.

### Step 3: Add a directory entry

The filesystem adds a mapping:

```text
notes.txt -> inode 1004
```

The parent directory is updated.

### Step 4: Allocate data blocks

The application writes file contents.

The filesystem checks its free-space metadata, such as the block bitmap, and allocates storage blocks as needed.

For example:

```text
Block bitmap:

Before: 1 1 0 0 1 0 1 0
After:  1 1 1 1 1 0 1 0
```

Blocks 2 and 3 have been allocated.

### Step 5: Update inode mapping

The filesystem records the relationship between the file's logical blocks and physical storage blocks.

For a traditional indirect-pointer filesystem:

```text
Inode 1004
   |
   +----> Direct pointer 0 ----> Block 2
   |
   +----> Direct pointer 1 ----> Block 3
```

For an extent-based filesystem:

```text
Inode 1004
   |
   +----> Extent:
             Logical start: 0
             Physical start: 2
             Length: 2
```

### Step 6: Update metadata

The filesystem updates relevant information:

- File size.
- Modification time.
- Allocation metadata.
- Inode metadata.
- Directory metadata.

The exact timing depends on buffering, journaling, and filesystem implementation.

### Complete creation flow

```text
Application creates file
          |
          v
Resolve parent directory
          |
          v
Allocate inode
          |
          v
Create directory entry
          |
          v
Application writes data
          |
          v
Allocate free data blocks
          |
          v
Update inode block mapping
          |
          v
Update file metadata
          |
          v
Persist changes to storage
```

---

## 10. Deleting a File

Deleting a file is also a metadata-management operation.

Consider:

```text
notes.txt -> inode 1004
```

When the application calls:

```c
unlink("notes.txt");
```

The filesystem removes the directory entry.

However, the inode and data blocks are not necessarily immediately reclaimed.

The filesystem considers:

- Whether other hard links refer to the inode.
- Whether any process still has the file open.
- Whether the inode can safely be reclaimed.

When the inode is no longer referenced by any directory entry and no active references require it, the filesystem can reclaim the inode and its allocated data blocks.

For example:

```text
Before deletion:

Directory entry
     |
     v
Inode 1004
     |
     v
Data blocks 2, 3, 4

After final reference is released:

Directory entry: removed
Inode bitmap:    inode marked free
Block bitmap:    blocks marked free
```

The filesystem updates both inode and block allocation metadata.

---

## 11. Filesystem Consistency and Journaling

A filesystem operation often modifies multiple metadata structures.

For example, creating a file may require:

1. Allocating an inode.
2. Updating the inode bitmap.
3. Updating a directory.
4. Allocating data blocks.
5. Updating the block bitmap.
6. Updating the inode's block mapping.

What happens if the computer loses power halfway through?

The filesystem could be left in an inconsistent state.

For example:

- A block is marked allocated but no inode references it.
- An inode references a block marked free.
- A directory entry points to an invalid inode.

These are filesystem consistency problems.

### 11.1 Journaling

A journaling filesystem records selected changes in a journal before applying them to their final locations.

A simplified transaction looks like:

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
4. Apply changes to filesystem metadata
          |
          v
5. Mark transaction complete
```

If the system crashes, the filesystem can inspect the journal and recover committed transactions.

Ext4 supports journaling through JBD2.

Depending on the journaling mode, the journal may cover metadata only or include file data as well.

**Important:** Journaling is not the same as backing up file contents. Its primary purpose is maintaining filesystem consistency after failures.

Other filesystems use different approaches. For example, copy-on-write filesystems such as Btrfs use different metadata-update and consistency mechanisms.

---

## 12. Ext4: How These Concepts Appear in a Real Filesystem

Ext4 is a useful example because it combines many of the concepts discussed above.

Its major design elements include:

| Concept | Ext4 implementation |
|---|---|
| Filesystem-wide metadata | Superblock |
| Storage organization | Block groups |
| Free data-block tracking | Block bitmaps |
| Free inode tracking | Inode bitmaps |
| File metadata | Inodes |
| File block mapping | Extents by default |
| Directory lookup | Directory entries and HTree indexing when used |
| Crash consistency | JBD2 journaling |
| Data caching | Linux page cache |

### 12.1 Block groups

Ext4 divides a filesystem into block groups.

Each group manages a portion of the filesystem's blocks and inodes.

A simplified block group looks like:

```text
Block Group
+--------------------------------+
| Block Bitmap                   |
+--------------------------------+
| Inode Bitmap                   |
+--------------------------------+
| Inode Table                    |
+--------------------------------+
| Data Blocks                    |
+--------------------------------+
```

This organization helps the filesystem manage allocation locally.

For example, when allocating data blocks for a file, ext4 can try to allocate them near the file's inode or nearby related data.

This improves locality and can reduce fragmentation.

### 12.2 Why block groups?

Imagine a filesystem with millions of blocks.

Managing all allocation metadata as one enormous global structure would be inconvenient and could create contention.

Block groups divide the problem into smaller regions.

Benefits include:

- Localized allocation metadata.
- Better allocation locality.
- More efficient management.
- Reduced metadata search scope.

### 12.3 Ext4's mapping strategy

Ext4 normally uses extents instead of the traditional direct/single/double/triple indirect block scheme for file data.

However, the traditional indirect-pointer model remains important for understanding the evolution of Unix filesystem design.

It also illustrates the general idea of hierarchical indexing, which appears in many other operating-system structures.

---

## 13. Overall Filesystem Architecture

Let's bring all the major components together.

```text
                 FILESYSTEM
+-------------------------------------------+
|                Superblock                 |
|                                           |
| - Filesystem size                          |
| - Block size                               |
| - Free-space information                   |
| - Filesystem features                      |
+-------------------------------------------+
|               Allocation                  |
|                                           |
| +-------------------+                     |
| | Block Bitmap      |                     |
| +-------------------+                     |
| | Inode Bitmap      |                     |
| +-------------------+                     |
+-------------------------------------------+
|                Inode Table                |
|                                           |
| +---------------------------------------+ |
| | Inode                                 | |
| |                                       | |
| | - Permissions                         | |
| | - Ownership                           | |
| | - File size                           | |
| | - Timestamps                          | |
| | - Block mapping / Extent tree         | |
| +---------------------------------------+ |
+-------------------------------------------+
|                 Data Blocks               |
|                                           |
| - File contents                           |
| - Directory entries                       |
| - Other filesystem data                   |
+-------------------------------------------+
```

The main relationships are:

```text
Directory
   |
   | Filename -> Inode number
   v
Inode
   |
   | Block mapping
   v
Data blocks

Block bitmap
   |
   | Tracks free/allocated blocks
   v
Storage block allocation

Inode bitmap
   |
   | Tracks free/allocated inode slots
   v
Inode allocation
```

---

## 14. Final Takeaways

A filesystem must manage more than file contents. It needs a complete metadata and allocation system.

The most important components are:

1. **Superblock:** Describes the filesystem and its overall layout.
2. **Inode table:** Stores metadata for filesystem objects.
3. **Directory entries:** Map filenames to inode numbers.
4. **Block bitmap:** Tracks which storage blocks are free or allocated.
5. **Inode bitmap:** Tracks which inode slots are free or allocated.
6. **Data blocks:** Store file contents and other filesystem data.
7. **Block mapping:** Connects logical file offsets to physical filesystem blocks.
8. **Journal or consistency mechanism:** Helps maintain a consistent filesystem after failures.

The key distinction between the allocation and indexing structures is:

- A bitmap answers: **Which blocks are free?**
- An inode answers: **What is this filesystem object, and where is its data?**
- An indirect block or extent tree answers: **How do I locate the data blocks belonging to this file?**
- A directory answers: **Which inode belongs to this filename?**
- A superblock answers: **How is this filesystem organized?**

Together, these structures transform a raw storage device into a filesystem that applications can use through simple interfaces such as `open()`, `read()`, `write()`, and `close()`.
