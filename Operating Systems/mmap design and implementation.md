
# Implementation
## Virtual memory design
- Reserve a portion in the kernel's memory space for disk page cache.
- Reserve a portion in the process' memory space (e.g., ) for page cache directory, which contains metadata about the page cache like page cache offset, on-disk page's location.
- Use a software-reserved bit on page table entries to indicate whether the entry is mapped to a disk page.
## System call implementation
### `mmap()`
Prototype: `void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset)`
Arguments:
- `addr`: The expected virtual address to be mapped. Kernel only takes it as a hint.
- `length`: The length of the mapping.
- `prot`: protection policies for the mapping. Available values: `PROT_READ`, `PROT_WRITE`, `PROT_EXEC`, `PROT_NONE`.
- `flags`: The flags argument determines whether updates to the mapping are visible to other processes mapping the same region (`MAP_SHARED`), and whether updates are  carried  through to the underlying file (`MAP_PRIVATE`).
General flow:
1. Allocate an entry in the page cache directory containing:
	1. in-memory page number, 
	2. file descriptor,
	3. on-disk page number,
	4. protection policy (from `prot`)
	5. `mmap` flags
2. Allocate a PTE mapping to the allocated page in the page cache. set the Reserved-for-Software (RFW) flag (called on-disk flag) to 1, other flags (read, write, execute) to 0.
3. `MAP_SHARED` is set -> shared page cache is used to cache file's data. If the data is already in the page cache -> multiple processes' may share the underlying cached page frame under the same `mmap` region.
4. If flag `MAP_PRIVATE` is set -> process' private memory space is used to cache file's data.
Handle edge cases:
5. What if the mapped location in the file already contains data?
6. What if the mapped location doesn't exist in the file? e.g. the offset exceeds the file's length.
7. What if the `mmap` length is not a multiple of `PGSIZE`? -> return PAGE FAULT if the process tries to access the unmapped virtual memory region.
8. 
## Memory-read flow
Flow when the process tries to access the `mmap`-ed region:
Scenario 1: The page is not loaded to the page cache:
1. Page fault occurs. The kernel checks whether the `mmap` bit in the PTE is set. If it isn't => throws page fault.
2. The kernel looks up the VMA entries that corresponds with the virtual address from the [[#VMA table]] of the process. If there is no corresponding `mmap` -typed VMA entry => raise page fault.
3. Check whether the page corresponding to the `mmap`-ed area is already loaded to the[[#File-system page cache]]. If yes, make the PTE refers to that page.
4. Otherwise, allocate an entry in the page cache to put the data read from the file. In the case the page cache is full, the kernel has to evict items in the page cache to reserve space for the  page to load (**Question: What policy?**). The eviction procedure should be similar to this:
	1. Choose a page cache entry to evict using a policy, e.g., LRU.
	2. Invalidate *all PTEs* referring to the evicted page, in the case this page is **shared** (`MAP_SHARED`) There could be multiple processes using the same underlying cached pages, e.g., child processes may share the same cached pages with their parent.
5. Read the 4-KiB page from the mapped region on the disk and put it into the page cache, then update the PTE.
Scenario 2: The page is already loaded to the page cache: This scenario is trivial.
## Memory-write flow

## Data structure design
### VMA table
This is the data structure used to look up the on-disk `mmap` region given a `mmap`-ed virtual address.
Data structure design:
```c
#define VMA_MMAP 1

// replicate implementations of virtual memory area
// in production OS kernels, e.g. Linux.
// This implementation is designed specifically to complete
// the lab mmap.

struct vma {
	uint64 startvaddr; // starting virtual address
	uint64 foffset; // offset of the region in the file
	int vma_type; // should be VMA_MMAP
	int fd; // file descriptor
	uint64 length; // size of the mmap region
	uint64 mmap_prot; // protection mode
	uint64 mmap_flags; // flags set when `mmap` is called
	
	struct vma *prev_vma;
	struct vma *next_vma;
	
	struct spinlock *lk;
};

// vma table.
// A (should-be-balanced) binary search tree is used 
// as the underlying data structure.
// why use a tree?
// 1. Tree performs better in scenarios that require 
// concurrent access.
// if an array/linked list is used, the whole table
// must be locked. 
// 2. Add/remove operations perform better on binary
// search trees (The time complexity for read/write
// operations is O(log(n))).
struct vma_tbl {
	// the entries are sorted, (startvaddr, size) is used as the sort key.
	struct vma *vma_root;
};

// vma_tbl's operations

struct vma_tbl *vma_tbl_alloc();
void vma_tbl_dealloc(struct vma_tbl*);

// look up the mmap region covering the given 
// virtual address.
// used in the trap-handling logic triggered 
// when a process tries to access a mmap-ed
//  memory region.
struct vma *vma_tbl_lookup(mmap_tbl *tbl, uint64 vaddr);

// Add a new entry to the mmap table.
// used in the logic to create mmap region. 
int vma_tbl_mmap(mmap_tbl *tbl, uint64 vaddr, uint64 len, int fd, int foff, int mmap_flags, int mmap_prot);

// used in munmap
// edge case: partial ummap, e.g., unmap a
// 4-KiB region in a 16 kiB mmap region.
int vma_tbl_munmap(mmap_tbl *tbl, uint64 vaddr, uint64 size);

...

struct proc {
	// ... other fields
	struct vma_tbl *vma_tbl;
}
```
### File-system page cache
```c
// A simple mechanism to track referrers, which refer to a page.
struct fs_pgcache_referrer {
	uint pid; // process id
	uint vpgaddr; // address of the mmap-ed page in the process' vm space
	struct fs_pgcache_referrer *next;
};

struct fs_pgcache_ent {
	int inum; // i-node number
	int foffset; // must be a multiple of PGSIZE
	uint64 addr; // physical address of the page in the memory 
	uint8 dirty; // whether the page is modified from its initial state
	struct fs_pgcache_referrer *referrers; // used to track logical pages (pages in the processes' vm spaces) referring to this cached page
	struct spinlock *lk;
};

#define PGCACHE_MAXSIZE 64

struct fs_pgcache {
	struct fs_pagecache_ent entries[PGCACHE_MAXSIZE];
	uint size; // number of entries
};

// page cache interface

// initialize the page cache.
void fs_pgcache_init(struct fs_pgcache*); 

// fs_pgcache_ld_fpage: load the PGSIZE bytes page
// locating at 'foffset' in the file identified by
// inum to the page cache.
// return:
// uint64 *ret_phypg_addr* the physical address of
// the in-mem page frame in the page cache
// 0 if success, a negative integer if failure
void *fs_pgcache_ld_fpage(struct fs_pgcache*, int pid, uint64 vpgaddr, int inum, int foffset, uint64 *ret_phypg_addr);

// fs_pgcache_get_avail_ent: allocate an available
// entry in the cache. If the cache is full, evict
// an existing entry to reserve place for the new
// one.
static struct fs_pgcache_ent *fs_pgcache_alloc_ent(struct fs_pgcache*);
```