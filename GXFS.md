The **GlidiX File System** (**GXFS**) is the native filesystem for Glidix, which implements all the [[VFS]] semantics, including non-POSIX Glidix extensions such as executable permissions. This article is about the current version, GXFS 3, which is designed from the ground up to be extensible, fully 64-bit, and optimised for Glidix.

# Disk Layout
The first 2MB of a partition are reserved for the bootloader, and are known as the _boot area_. Directly following this (at offset 2MB) is the _block table_, which is simply an array of blocks, where a block is defined as 4KB. The first few blocks have specific meanings:

* Block 0 is the _superblock_, containing all information about the filesystem, described below.
* Block 1 is a special inode for bad blocks (inodes are explained below).
* Block 2 is the root directory inode.
* Block 3 is the bootloader inode (see later).
* Block 4 is the bootloader pointer table, forming the tree for inode 3 (see later).
* The first few inodes (usually up to inode 8) may be reserved for future use. The superblock indicates this.

All fields are little-endian.

# The Superblock
Block 0 is the _superblock_ and contains all information about the filesystem. It is made up of 2 parts: the _superblock header_ which identifies the filesystem and is static and checksummed, and the _superblock body_, containing allocator data and other dynamic fields which may change.

## Superblock Header
The header has the following format:

```c
typedef struct
{
  uint64_t sbhMagic;
  uint8_t  sbhBootID[16];
  uint64_t sbhFormatTime;
  uint64_t sbhWriteFeatures;
  uint64_t sbhReadFeatures;
  uint64_t sbhOptionalFeatures;
  uint64_t sbhResv[2];
  uint64_t sbhChecksum;
} GXFS_SuperblockHeader;
```

* The `sbhMagic` field must contian the ASCII string `__GXFS__`. This is used to verify that the partition really contains a GXFS filesystem.
* The `sbhBootID` field contains the 16-byte [[MGSID]] generated for this partition, which is very probably unique. It is used by Glidix to find the boot partition when necessary.
* The `sbhFormatTime` field contains the UNIX timestamp indicating when the filesystem was formatted.
* The `sbhWriteFeatures` field is a bitmap indicating which features (see below) the driver must support in order to correctly write to the filesystem without corrupting it.
* The `sbhReadFeatures` field is a bitmap indicating which features the driver must support to correctly _read_ the filesystem, but not necessarily write to it (this does NOT include the bootloader; see below!). If not all write features are supported, by all read features are supported, the driver should still allow mounting as read-only. This _must_ be a _subset_ of the write features, so no bits in this field are allowed to be set if they arre not set in `sbhWriteFeatures`.
* The `sbhOptionalFeatures` field is a bitmap indicating which features are present in the filesystem which the driver does not need to support, but which may add extra functionality if the driver does support them. Bits set in this field _must not_ be set in the read/write fields!
* The `sbhResv` field contains 16 bytes that are currently reserved, and must be set to zero by the formatter, and ignored and never updated by the filesystem driver. Meanings might be added in the future.
* The `sbhChecksum` field contains a checksum, which is used to validate that this is really a GXFS superblock. If the cehcksum is incorrect, the driver shall assume there is no GXFS filesystem present. The algorithm is explained below.

## Features
Currently, only one "feature" is defined: `GXFS_FEATURE_BASE` (bit 0, mask `0x1`), which must always be set in the write and read feature bitmaps, and indicates that the basic specification without extensions is supported. Other features may be defined in the future.

## Bootloaders and Features
The bootloader will ignore all feature bits and read from the filesystem according to the basic specification. The point of this is that, if in the future, a new record is defined which must be read to ensure security, the kernel driver must take it into account, so it would be a new read feature bit. However, the bootloader doesn't have to care about security - it just has to load the kernel. For this reason, the feature bits do not apply to bootloaders.

## Checksum algorithm
1. Initialize the 64-bit _state word_ to `0xF00D1234BEEFCAFE`.
2. Take the next 64-bit value from the header. Shift the state word left by 1 bit (unsigned), and XOR the 64-bit value from the header into the state word.
3. Once the `sbhChecksum` field is reached, do not mix it into the state; terminate, and the resulting state word is the checksum.

## Superblock Body
The superblock body directly follows the header, but is not checksummed, and its fields can change. The format is the following:

```c
typedef struct
{
  uint64_t sbbResvBlocks;
  uint64_t sbbUsedBlocks;
  uint64_t sbbTotalBlocks;
  uint64_t sbbFreeHead;
  uint64_t sbbLastMountTime;
  uint64_t sbbLastCheckTime;
  uint64_t sbbRuntimeFlags;
} GXFS_SuperblockBody;
```

* The `sbbResvBlocks` field indicates how many of the first few blocks in the filesystem are reserved and must not be allocated to normal applications. This defaults to 8. This is also the index of the first non-reserved block.
* The `sbbUsedBlocks` field indicates the total number of blocks that are currently allocated for use, including the reserved once. This is used both for keeping a statistic, as well as for block allocation (described below).
* The `sbbTotalBlocks` field indicates the total number of blocks in the filesystem. This may increase of decrease when the partition is shrinked/expanded.
* The `sbbFreeHead` field specifies the block index for the top of the free block stack, explain below as part of the block allocation algorithm.
* The `sbbLastMountTime` is the UNIX timestamp indicating the last time the filesystem was mounted.
* The `sbbLastCheckTime` is the UNIX timestamp indicating the last time the filesystem was checked for consistency.
* The `sbbRuntimeFlags` field indicates the runtime state of the filesystem. Currently, only one flag is defined: `GXFS_RF_DIRTY` (bit 0) which is set when the filesystem is mounted, and cleared when unmounted; hence, if it's set when mounting, it means the filesystem was not cleanly unmounted.

## Allocation Algorithm
To allocate a block, first inspect the value of `sbbFreeHead`; if it is nonzero, then it points to a free block. The first 64-bit value (offset 0) within this block points to another free block, which must now be placed in `sbbFreeHead`. `sbbUsedBlocks` must now be incremented. If `sbbFreeHead` is zero, then there are no blocks on the "free block stack", so take the value `sbbUsedBlocks`, and that tells you the index of the next free block, then increment it. If `sbbUsedBlocks` is equal to `sbbTotalBlocks`, then there are no more free blocks.

To deallocate a block, overwrite its first 8 bytes with the value of `sbbFreeHead`, set `sbbFreeHead` to the block being freed, and decrement `sbbUsedBlocks`.

# Inode
An _inode_ is a block which stores information about a file, directory, or any other inode. An inode block contains a set of _records_ storing various pieces of information (some specific to various types of inodes). The block begins with an _inode header_:

```c
typedef struct
{
  uint64_t ihNext;
} GXFS_InodeHeader;
```

If the `ihNext` field is zero, this is the last block in the chain describing this inode; otherwise, it is the index of the next block in the chain. The bodies of all blocks in the chain are concatenated to get the whole set of records. This means that a record can span 2 or more blocks if large enough or near the end of a block.

A record is made up of a record header, followed by the body, followed by the next record etc. A record size must be a multiple of 8 bytes, and likewise each record must be 8-byte-aligned. The record header is:

```c
typedef struct
{
  uint32_t rhType;
  uint32_t rhSize;
} GXFS_RecordHeader;
```

The `thType` field specifies a record type (which is a 4-character ASCII string), and `rhSize` is the size in bytes, and must be a multiple of 8. If a driver encounters a record that it doesn't recognise, it must simply ignore it (as long as it has verified that it supports all required features, as per the superblock).

## The `ATTR` record
A record of type `ATTR` specifies basic attributes of the inode. It must only appear once for each inode.

```c
typedef struct
{
  uint32_t arType;  /* "ATTR" */
  uint32_t arRecordSize;  /* sizeof(GXFS_AttrRecord) */
  uint64_t arLinks;
  uint32_t arFlags;
  uint16_t arOwner;
  uint16_t arGroup;
  uint64_t arSize;
  uint64_t arATime;
  uint64_t arMTime;
  uint64_t arCTime;
  uint64_t arBTime;
  uint32_t arANano;
  uint32_t arMNano;
  uint32_t arCNano;
  uint32_t arBNano;
  uint64_t arIXPerm;
  uint64_t arOXPerm;
  uint64_t arDXPerm;
} GXFS_AttrRecord;
```

* `arLinks` specifies the number of hard links to this inode (the number of directory entries pointing to it).
* `arFlags` contains the mode in the bottom 16 bits, and other parameters in the top 16 bits. The top 4 bits of the mode, in turn, are the inode type (0 = regular file, 1 = directory, 5 = symbolic link).
* `arOwner` is the UID of the owner of this inode.
* `arGroup` is the GID of the group associated with this inode.
* `arSize` is the size of the inode's data. Only relevant for regular files.
* `arATime`, `arMTime`, `arCTime`, `arBTime` are the access, modification, attribute change, and birth times of the inode, as UNIX timestamps.
* `arANano`, `arMNano`, `arCNano`, `arBNano` are the nanosecond additions to the above timestamps, to increase their resolutions.
* `arIXPerm`, `arOXPerm`, `arDXPerm` are the inherited, own, and delegatable executable permissions of this inode if it is a regular file that is executable.

The currently-defined flags (other than type and mode) are:

* `GXFS_INODE_FIXED_SIZE` (bit 16) - if set, the inode cannot be resized, and the tree cannot be modified (but actual file contents can).

## The `DENT` record
For directory inodes, a `DENT` record specifies a directory entry. Multiple such records can exist in each directory inode (one per entry).

```c
typedef struct
{
  uint32_t drType;  /* "DENT" */
  uint32_t drRecordSize; /* sizeof(GXFS_DentRecord) + strlen(filename), 8-byte-aligned */
  uint64_t drInode;
  uint8_t drInoType;
  char drName[];
} GXFS_DentRecord;
```

* The `drInode` field specifies the inode number (specifically: the index of the block containing the relevant inode) describing the target inode.
* The `drInoType` field specifies the type of the target inode (0 = regular file, 1 = directory, 5 = symbolic link).
* The `drName` field contains the name of the entry. It does not necessarily end with a `NUL` byte; but, if necessary, it is padded with `NUL` bytes until the record size is a multiple of 8 bytes as required.

The `.` and `..` entries are _not_ explicitly listed on disk!

## The `LINK` record
The body of a `LINK` record specifies the destination of a symbolic link inode. There must only be one `LINK` record per symlink inode. The path does not have to end with `NUL`, but it is padded with `NUL`s if necessary to make the size a multiple of 8.

## The `TREE` record
The `TREE` record specifies the location of a regular file's data on disk. There can only be one such record for each regular file inode; if no such record exists, the file is either empty or filled with zeroes (up to the size specified in an `ATTR` record). The format is as follows:

```c
typedef struct
{
  uint32_t trType;   /* "TREE" */
  uint32_t trSize;   /* sizeof(GXFS_TreeRecord) */
  uint64_t trDepth;
  uint64_t trHead;
} GXFS_TreeRecord;
```

The `trDepth` and `trHead` fields are used together to locate a specific file offset on disk. A file offset on GXFS is at most 57 bits long (making the maximum file size 128 PB). The bottom 12 bits are the _block offset_, and the remaining bits are divided into 5 groups of 9 bits each, called (from left to right): L5, L4, L3, L2, L1.

If `trDepth` is 0, then `trHead` simply points to the one single block for this file (and all `L`s must be zero in the offset). If `trDepth` is 1, it points to a block containing an array of 512 entries called "L1 mappings"; L1 is used as an index into this array, and if the entry at that index is nonzero, it is the block containing the data for that value of L1. If `trDepth` is 2, then it contains an array that resolves L2 to a block containing an array for all the `L1`s for that L2, and so on.

Whenever a block cannot be resolved, it is treated as containing all zeroes. The _block offset_ (bottom 12 bits of file offset) specify the offset into the resolved block.

If the depth is less than an L value, then that L value must be 0 otherwise it can't be resolved; that is, if `trDepth` is 2, then L3, L4 and L5 must all be zero to be resolvable.

Thank to this system, small files don't have a lot of mapping overhead, and all offset lookups are O(1). If a file needs blocks that are currently unresolvable, they can be allocated. The depth may also increase as necessary: simply allocate another indirection block, set its first element to the current value of `trHead`, and the rest to zeroes, and set `trHead` to this new block and increment `trDepth`.

TODO: Perhaps include a diagram?

## The `_ACL` record
A single `_ACL` record may be attached to regular file or directory inodes. It contains an access control list, in the format that the [[VFS]] expects.

```c
typedef struct
{
  uint16_t ace_id;
  uint8_t  ace_type;
  uint8_t  ace_perms;
} AccessControlEntry;

typedef struct
{
  uint32_t crType;   /* "_ACL" */
  uint32_t crSize;   /* sizeof(GXFS_AclRecord) */
  AccessControlEntry crACL[256];
} GXFS_AclRecord;
```

## Terminating Record
A `NUL` byte at the position where a record should begin indicates the end of records.

# The Bootloader Inode
On a newly-created GXFS partition, there is currently one special file already present: `/boot/loader`. The `/boot` directory is stored in a normal inode. The `/boot/loader` entry points to inode 3, which is set up as follows:

* Its type is set to _block device_ (3) and permissions to read-write owner, none for others (`600`), and the "fixed size" (`GXFS_INODE_FIXED_SIZE`) flag is set. All-in-all, the `arFlags` attribute record field is set to `0x13180`.
* The `arSize` field is set to 2MB.
* It contains a tree record with depth 1, and its head set to block 4. In block 4, the block pointers are set to values from -512 to -1 inclusive, thus pointing to the _boot area_.

Thanks to this file, a bootloader can be installed on a live filesystem without having to unmount it.

# GXFS on Partition Tables
The "partition type" field of partition tables must not be used to definitively identify a GXFS partition; instead, you must actually read the partition contents to verify that it contains a valid GXFS superblock. However, when creating partitions, you must correctly mark a GXFS partition.

On an MBR partition table, a GXFS partition shall be marked with type `0x7F`. This type was unofficially reserved for "experimental operating systems"; since Glidix does not care about partition types anyway, this value was simply chosen because other operating systems would identify it as "unknown" instead of confusing it with something.

On a GPT, a GXFS partition shall be marked with _partition type GUID_ `a38a2f2e-61ee-496f-b19f-cda55d34c0f8`. This is important because a bootloader uses it to find the partition containing the kernel image. The following partition-type-specific attributes are defined for GXFS:

* `GXFS_PART_BOOTABLE` (bit 48) - if set, this partition is bootable (contains a `/boot/vmglidix.tar` file, for which it is the root filesystem).
* `GXFS_PART_MNTINFO` (bit 49) - if set, this partition is marked as containing "mount information". The partition name contains (UCS-2 encoded, of course) absolute path, where this partition expects to be mounted. This is useful for tools like the Glidix Installer to automatically detect mountpoints. If the partition name does not start with `/`, it means it does not expect to be mounted at startup.

All other flags are reserved.