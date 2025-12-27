# Basic concepts
- Sector: Physical blocks of data stored and managed by the disk device.
- Block: A multiple of sectors managed by the operating system. This concept is used by the kernel's file system to abstract away the concept sector, since sector's size is vendor-specific and the OSes are designed (and expected) to be as vendor-neutral as possible.
# Physical layout of the disk managed by xv6’s fs

The disk device manages a contiguous array of sectors, and a sector is the atomic unit that the kernel can access via the disk driver.
On the kernel’s side, we want to support as many disk devices as possible, and the sector’s size varies across disk manufacturers. Hence, another logical unit is devised to abstract away the concept of disk sector – a block, which is typically a multiple of a disk sector size.
Physical layout of the disk:
- Block 0: contain the boot loader code, which is the logic that loads the kernel code to the memory, so the CPU can execute it
- Block 1: This is the superblock, which contains the metadata of the file system itself. Some metadata includes:
- Magic number
- Logical pointer to the block bitmap array
- Logical pointer to the Redo log 
- Logical pointer to the very first available block
# Xv6’s filesystem interface
Xv6’s filesystem interface complies with UNIX’s file system interface. It supports the following system calls:
- `open()`: Open a file. Returns a process-scoped file descriptor, which can be considered a unique id for the opened file among the files currently opened by the process.
- `close()`, Close a file given its file descriptor.
- `seek()`: Move the file pointer to a specific position.
- `unlink()`: unlink a file path from the underlying file, which is identified by an inode number. This is simply what the command rm does under the hood – unlink a path from the file, instead of actually deleting the file from the disk.
- `link()`: assign a file path to a file.
# Architecture of the xv6's file system
Core components:
- Buffer cache: A cache layer for disk blocks.
- Logging: A simple redo log for crash recovery. When the system recovers from a crash, e.g., a laptop is out of battery, it redoes what was logged before the crash happens. A commit **is only considered successful** only when changes are safely logged in the redo log.
- Disk block allocator: this component is responsible for tracking which blocks are in-use, which are not and provide a simple interface for block allocation/deallocation.
- I-node: Responsible for i-node allocation/deallocation, tracking file's metadata and which on-disk blocks a file holds.
- System call interface: Primitives for user-space programs to interact with the file system: Create files, remove files, etc.
## Buffer cache

This component lives in the RAM, which stores the content of commonly accessed blocks.
How common a block is accessed is defined by the Least-Recently-Used (LRU policy).
The main idea: The more recent the point in time, at which a block is accessed, is, the less likely it is evicted from the block cache.
## Logging

A simple redo log, i.e, when the file system recovers from a crash, it would replay the logs persisted on the disk to recover a committed transaction. The counterpart version is undo log.
Buffers in this redo log are only persisted once the operation commit happens static void commit().
Log header’s structure is defined as `struct logheader`, which contains metadata about the log section: number of log blocks, index of the starting block of the section, etc.
Prototype:
- `begin_op()`: begin a transaction. If the redo log is full, it would wait until there is an available slot.    
- `log_write(struct buf* b)`: Add a block to the redo log by simply adding the blockno to the block index array. The function’s name is misleading to me since it writes nothing to the disk, but rather performs a ‘logical write’. The reason is to reduce I/O overhead by avoiding disk write. Similar to a git add.
- `read_head()`: load the content of the log header block to the global variable struct log log.
- `write_head()`: write the content of struct log log to the log header block on the disk.
- `write_log()`: persist the log blocks to disk.
- `install_trans()`: stands for ‘install transaction’. This function applies changes to the blocks targeted by the transaction. Similar to a git commit.
## Block allocation
Mechanism: A bitmap array arr where `arr[i]` indicates whether block i is already allocated, starting at block `sb->bmapstart`.
Prototype:
- `balloc(dev, blockno)`: Allocate a block. Set the bit at `blockno` in the bitmap array to 1..
- `bfree(dev, blockno)`: Deallocate a block. Set the bit at `blockno` in the bitmap array to 0, and add (add, not write) `blockno` to the redo log.  
# Index node (i-node)

I-node is a data structure representing a single unnamed file (ref: `kernel/fs.c:107`). It contains:
- Metadata about the file/directory it points to: name, permissions, etc.
- Locations to the content blocks of that file/directory.
On the disk, I-nodes are structured as a contiguous array.
NOTE:
- The terms get and put are originated from the naming convention of Unix: [https://gemini.google.com/u/1/app/08dba81509ce98a8](https://gemini.google.com/u/1/app/08dba81509ce98a8) and they don’t carry similar semantics with HTTP's `GET` or `PUT`).
Prototype:
- `iget(uint dev, uint inum)`: Get an i-node from the array of in-memory copies of i-nodes. Reference count of the i-node will be incremented to indicate that there is another caller using it.
- `iput(uint dev, uint inum)`: When the caller is done using the i-node, it should call this function to release the i-node. Ref count of the i-node will be decremented. If there are no callers using the i-node, it would be recycled. 
- `iupdate(struct inode *ip)`: Update the on-disk i-node to be up-to-date with its in-memory counterpart.
# Path lookup
The following APIs provide means to access i-node given a path.
Prototype:
- `namei(path)`: stands for "(path) name to i-node" . It returns the in-memory i-node representation of a file or directory given its path in the directory tree. The path is relative to the current working directory of the process.
- `nameiparent(path)`: Similar to `namei(path)` but it returns the i-node to the parent of the file/directory. e.g., if the path is `projects/helloworld.py`, this function returns the (in-memory) i-node of the folder `.../projects`.

# System call interface
System call interface:
- `link(new, old)`: Link a name to the i-node referred by the name `old`, in the process' `cwd`. Under the hood, it calls the `dirlink(struct inode *ip, char *name, uint inum)`, which literally creates a mapping entry in the directory's mapping table.
- `unlink(name)`: Clear the mapping entry of the name `name` in the process' `cwd`.
- `open(path, flags)`
- `close(fd)`