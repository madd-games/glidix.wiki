The **Virtual File System** (**VFS**) is an abstraction provided by the Glidix kernel to allow it to access files on various different types of filesystems, including virtual files that do not actually exist on storage devices. This works by storing (part of) the filesystem tree in the ''VFS cache'', operating on it as necessary, and when needed, asking filesystem drivers to fill or flush the cache. Mount points differentiate between filesystem drivers in different parts of the tree. All relevant structures and procedures are defined in `<glidix/vfs.h>`.

# FileSystem Structure
The `FileSystem` structure represents a filesystem driver, and contains various function pointers necessary to fill and flush the cache.

# Inode
An `Inode` structure describes a file, directory, or any other component of a filesystem. Each one is associated with a `FileSystem` structure to describe which driver handles it. An inode contains all the file attributes, as well as either a `FileTree` to describe the data cache of this file, or `pread()` and `pwrite()` implementations for non-random-access files.

# Dentry
The `Dentry` structure describes a ''directory entry'' or ''dentry'', and is the most important piece connecting together all nodes of the filesystem tree. If an inode is a directory, it contains a list of dentries. Each dentry contains a name, inode number on the directory's filesystem, and the target `Inode` structure (if cached). The target inode may be `NULL`, in which case when the dentry is accessed, the kernel requests that the driver loads the inode into the cache.

# Mount Points
When a mount occurs, the filesystem driver is asked to open the specified filesystem image (such as a disk), and if valid, set up the `FileSystem` structure and load the `Inode` representing its root directory. Then, the dentry of the mountpoint gets this root inode attached to it, instead of its normal target, and the dentry is marked as a mountpoint. This is how the newly-mounted filesystem gets attached to the tree.