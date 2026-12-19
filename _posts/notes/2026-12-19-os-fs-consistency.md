---
title: "Filesystem Transactions, Journaling, and Recovery"
categories:
  - Learning Notes
  - Operating System
tags: [filesystem, transaction, journal, logging, recovery, crash-consistency, ext4]
---

## 1. The Problem: Filesystem Consistency

A filesystem maintains several related structures on storage:

- **Superblock:** Filesystem-level information.
- **Inode bitmap:** Tracks allocated and free inodes.
- **Block bitmap:** Tracks allocated and free data blocks.
- **Inode table:** Stores file metadata and block mappings.
- **Directory entries:** Map filenames to inode numbers.
- **Data blocks:** Store file contents and sometimes directory data.

A single filesystem operation may modify several of these structures.

For example, creating a file may require:

1. Allocating a free inode.
2. Updating the inode bitmap.
3. Initializing the inode.
4. Adding a directory entry that references the inode.
5. Updating directory metadata.

These changes are related. They should collectively represent one valid filesystem operation.

### What happens if the system crashes?

Imagine the system crashes after allocating an inode but before adding the directory entry.

The inode might be marked as allocated, but no directory entry references it. This can leave an orphaned inode.

Or imagine the directory entry is written before the inode is initialized. The directory could reference an invalid or incomplete object.

The fundamental problem is:

> A filesystem operation often consists of multiple storage writes, but a crash can happen between any two writes.

This is known as the **crash-consistency problem**.

## 2. Transactions

A transaction is a logical group of operations that should be treated as one unit.

The traditional transaction model describes four properties using ACID:

| Property | Meaning |
|---|---|
| Atomicity | The operation appears to happen completely or not at all. |
| Consistency | The operation preserves filesystem invariants. |
| Isolation | Concurrent operations do not interfere in an invalid way. |
| Durability | Once committed, changes survive a crash. |

In filesystem implementations, these properties are not necessarily provided in exactly the same way as in a database. Filesystem transactions primarily help coordinate metadata updates and maintain structural consistency.

### Example: Creating a file

Consider creating `/home/user/report.txt`.

The filesystem may need to update:

- The inode bitmap.
- A new inode.
- The parent directory's contents.
- The parent directory's metadata.

Conceptually, these changes form one transaction:

```text
BEGIN TRANSACTION

    Allocate inode
    Initialize inode
    Add directory entry
    Update directory metadata

COMMIT TRANSACTION
```

The transaction is considered committed only when the filesystem has safely recorded enough information to recover the operation after a crash.

The important distinction is that a transaction is a **logical unit of work**, not necessarily one physical disk write.

## 3. Logging

Logging is a technique for recording information about changes before or while applying them to their final storage locations.

A log is a sequential area of storage where the filesystem records information that can help it recover after a crash.

Instead of immediately updating several unrelated filesystem structures, the filesystem can first record the intended changes in a log.

For example:

```text
Log:
--------------------------------
Transaction 42
    Allocate inode 105
    Initialize inode 105
    Add report.txt -> inode 105
    Update directory metadata
--------------------------------
```

The log provides a record of what happened or what should be redone or undone.

Logging is a general concept. A log does not necessarily mean that the filesystem uses journaling. Journaling is a particular approach to using a log for filesystem consistency.

## 4. Journaling

Journaling is a crash-consistency technique in which a filesystem records changes in a dedicated journal before applying them to their normal filesystem locations.

The journal acts as a recovery mechanism.

A simplified journaling workflow looks like this:

```text
Application requests a filesystem operation
                 |
                 v
        Filesystem prepares updates
                 |
                 v
        Write transaction to journal
                 |
                 v
        Commit transaction in journal
                 |
                 v
        Apply updates to filesystem
                 |
                 v
        Mark transaction as completed
```

The critical idea is that the journal records enough information to recover a committed transaction even if the system crashes before all changes reach their final locations.

### Example: Creating a file

Suppose the filesystem needs to allocate an inode and add a directory entry.

A simplified journal transaction could contain:

```text
Transaction 42
--------------------------------
Block 10: Updated inode bitmap
Block 25: Initialized inode table entry
Block 80: Updated directory block
--------------------------------
COMMIT
```

The filesystem first writes the relevant transaction records to the journal. Once the commit record is safely persisted, it can apply the updates to their normal locations.

If the system crashes after the journal commit but before all home-location writes finish, recovery can replay the committed transaction.

The filesystem does not need to guess which individual metadata updates were completed.

## 5. Journal Recovery

Recovery is the process of restoring filesystem consistency after an unexpected shutdown.

When a journaling filesystem is mounted, it can inspect the journal to identify transactions that were committed but not fully applied.

A simplified recovery process:

```text
System boots
    |
    v
Filesystem mount begins
    |
    v
Inspect journal
    |
    v
Find committed transactions
    |
    v
Replay transactions not fully applied
    |
    v
Discard incomplete transactions
    |
    v
Continue mounting filesystem
```

There are two important cases.

### Case A: Crash before commit

```text
Write transaction records
        |
        v
      CRASH
        |
        v
No valid commit record
```

The transaction is incomplete. Recovery does not replay it as a committed transaction.

### Case B: Crash after commit

```text
Write transaction records
        |
        v
Write commit record
        |
        v
      CRASH
        |
        v
Replay committed transaction
```

The transaction is committed, so recovery ensures its changes are reflected in their final filesystem locations.

This is why the commit record is important: it distinguishes a transaction that was committed from one that was interrupted.

## 6. Write-Ahead Logging (WAL)

Many journaling filesystems use a technique called **Write-Ahead Logging**.

The rule is:

> The relevant journal records must reach stable storage before the corresponding changes are written to their normal filesystem locations.

For example:

```text
Journal:
    Updated inode bitmap
    Updated inode
    Updated directory block
    COMMIT

Filesystem:
    Original inode bitmap
    Original inode table
    Original directory block
```

The journal records are persisted first. The filesystem can then write the updated blocks to their normal locations.

Why is this important?

Without this ordering, the system could crash after modifying the original filesystem structures but before recording enough information in the journal to recover them.

Write-ahead logging ensures that the recovery information is available before the corresponding home-location updates are allowed to become durable.

In practice, storage caches, barriers, flushes, and ordering guarantees are important to making this guarantee real.

## 7. Journaling Modes

Journaling filesystems do not necessarily journal every piece of file data. They can choose which information to protect.

Ext4, for example, supports three main journaling modes.

### 7.1 Journal Mode

Both filesystem metadata and file data are written to the journal before being written to their final locations.

```text
Application data
      |
      v
    Journal
      |
      v
  Final data blocks
```

Advantages:
- Provides strong protection against inconsistent data and metadata updates.

Disadvantages:
- Additional writes and storage overhead.
- Data may be written twice: once to the journal and once to its final location.

### 7.2 Ordered Mode

Only metadata is journaled, but the filesystem ensures that relevant data blocks are written to their final locations before the metadata transaction that exposes them is committed.

```text
Write file data to final blocks
              |
              v
Write metadata to journal
              |
              v
Commit metadata transaction
              |
              v
Apply metadata to final locations
```

This helps prevent metadata from pointing to newly allocated data blocks before the corresponding data has been written.

It does not guarantee that the latest file contents survive a crash.

This is the default ext4 journaling mode.

### 7.3 Writeback Mode

Only metadata is journaled, but there is no equivalent ordering guarantee that file data must reach its final location before the metadata is committed.

```text
Write data blocks
       |
       | (ordering not guaranteed)
       v
Write metadata to journal
       |
       v
Commit and apply metadata
```

After a crash, filesystem metadata can be consistent while recently written file data may be stale or contain unexpected contents.

### Comparison

| Mode | Metadata journaled | File data journaled | Data ordering guarantee |
|---|---|---|---|
| Journal | Yes | Yes | Data is journaled before final placement |
| Ordered | Yes | No | Relevant data is written before metadata commit |
| Writeback | Yes | No | No equivalent data-before-metadata guarantee |

Note: These modes primarily describe ext4's journaling behavior. Other filesystems may use different designs.

## 8. Journal vs. Log vs. Transaction

These terms are related, but they describe different concepts.

| Concept | Meaning |
|---|---|
| Transaction | A logical group of related operations. |
| Log | A sequential record of changes or events. |
| Journal | A log used to support consistency and recovery. |
| Journaling | The process of recording filesystem changes in the journal. |
| Recovery | Using recorded information to restore a consistent state. |
| Commit | Recording that a transaction is complete and recoverable. |
| Replay | Applying committed journal updates to their normal locations. |

A useful way to remember the relationship:

- A **transaction** defines what belongs together.
- A **log** records information about the operation.
- A **journal** uses that recorded information to protect filesystem consistency.
- **Recovery** examines the journal and restores the filesystem after a crash.

## 9. Journaling vs. Copy-on-Write (CoW)

Journaling is not the only way to maintain filesystem consistency.

Another approach is **Copy-on-Write (CoW)**.

Instead of overwriting existing metadata blocks, a CoW filesystem writes modified blocks to new locations.

For example:

```text
Before update:

Root metadata
     |
     v
  Metadata A
     |
     v
   Data A


During update:

Root metadata
     |
     v
  Metadata A
     |
     v
   Data A

New blocks:
  Metadata B
     |
     v
   Data B
```

After all new blocks have been written successfully, the filesystem atomically updates the root reference to point to the new tree.

If the system crashes before that root update, the old tree remains valid.

If it crashes after the root update, the new tree is valid.

This is the basic idea behind filesystems such as Btrfs and ZFS.

### Comparison

| Journaling | Copy-on-Write |
|---|---|
| Records changes in a journal before applying them to normal locations. | Writes changed blocks to new locations. |
| Often overwrites existing filesystem metadata blocks after journaling. | Preserves old blocks until new structures are committed. |
| Recovery commonly replays committed transactions. | Recovery identifies the last valid committed root or metadata state. |
| Common in ext4 and XFS. | Used by Btrfs and ZFS. |

CoW does not automatically mean that every application write is durable or that the filesystem never needs recovery. It provides a different mechanism for maintaining consistent on-disk structures.

## 10. Journaling Does Not Replace Backups

Journaling protects filesystem consistency. It does not protect against every kind of data loss.

For example, journaling cannot recover a file that an application intentionally deleted and whose deletion was successfully committed.

It also cannot protect against:
- Physical disk failure.
- Accidental deletion.
- Malware or ransomware.
- Application-level corruption.
- Incorrect data written by an application.

A journal is not a backup.

A backup preserves recoverable copies of data, while a journal helps the filesystem recover from interrupted operations.

## 11. Linux and ext4 Implementation

Linux ext4 uses a journaling layer called **JBD2 (Journaling Block Device 2)**.

JBD2 manages journal transactions, commit records, and recovery.

At a high level:

```text
Application
    |
    v
VFS
    |
    v
ext4 filesystem
    |
    +------> JBD2 journal
    |
    +------> Filesystem metadata and data
    |
    v
Block layer
    |
    v
Storage driver
    |
    v
Disk / SSD
```

When ext4 performs metadata updates, it coordinates with JBD2 to record the required journal information.

During mounting, ext4 can replay committed journal transactions if the previous shutdown interrupted their application to the filesystem.

Useful Linux commands:

```bash
# Display filesystem type and mount options
findmnt -T /

# Display ext4 filesystem information
sudo tune2fs -l /dev/sda2

# Check filesystem journal-related configuration
sudo dumpe2fs -h /dev/sda2

# Inspect filesystem-related kernel messages
dmesg | grep -i ext4
```

Replace `/dev/sda2` with the actual filesystem device. Do not run filesystem inspection or repair commands against a mounted filesystem unless the command explicitly supports that operation.

For offline filesystem checking and repair, `e2fsck` is commonly used with ext2/ext3/ext4 filesystems. It should normally be run on an unmounted filesystem.

## 12. Complete Example: Creating a File and Recovering from a Crash

Let's connect the concepts to the filesystem structures discussed previously.

Assume an application creates a new file:

```c
int fd = open("/home/user/report.txt",
              O_CREAT | O_WRONLY,
              0644);
```

The filesystem needs to allocate an inode and add a directory entry.

Conceptually:

```text
1. Application calls open()
          |
          v
2. VFS resolves /home/user
          |
          v
3. ext4 allocates an inode
          |
          v
4. Inode bitmap and inode metadata change
          |
          v
5. Directory entry is created
          |
          v
6. Metadata transaction is committed
          |
          v
7. Metadata updates reach final locations
```

Now imagine a crash after step 6 but before step 7.

Without a recovery mechanism, some metadata changes might have reached storage while others had not.

With journaling:

1. The committed transaction is already recorded in the journal.
2. The system restarts.
3. ext4 inspects the journal.
4. It finds the committed transaction.
5. It replays the required updates.
6. The filesystem reaches a consistent state.

The file creation operation is therefore recovered as a committed operation, even though the system crashed before all metadata updates reached their final locations.

This does not necessarily mean the file's contents are durable. File data durability depends on the journaling mode, write ordering, and application synchronization requirements.

---

## 13. Key Takeaways

- Filesystem operations often modify multiple structures.
- A crash can interrupt an operation between storage writes.
- A transaction groups related changes into one logical unit.
- A log records information about changes.
- A journal is a log used to support crash recovery.
- Write-ahead logging records recovery information before applying corresponding updates to their normal locations.
- A commit record identifies a transaction that is recoverable.
- Recovery replays committed transactions and ignores incomplete ones.
- Journaling can protect metadata without journaling file contents.
- CoW filesystems use a different strategy: write new blocks and atomically switch to a new metadata root.
- Journaling is about filesystem consistency, not backups or application-level data durability.
