# Segment command (`LC_SEGMENT_64`) and Section

So now we will take a look at our first load command, the `segment_command_64` command. This is probably the most common load command in Mach-O 64 bit files. 

```c
/*
 * The 64-bit segment load command indicates that a part of this file is to be
 * mapped into a 64-bit task's address space.  If the 64-bit segment has
 * sections then section_64 structures directly follow the 64-bit segment
 * command and their size is reflected in cmdsize.
 */
typedef int		vm_prot_t;
struct segment_command_64 { /* for 64-bit architectures */
	uint32_t	cmd;		/* LC_SEGMENT_64 */
	uint32_t	cmdsize;	/* includes sizeof section_64 structs */
	char		segname[16];	/* segment name */
	uint64_t	vmaddr;		/* memory address of this segment */
	uint64_t	vmsize;		/* memory size of this segment */
	uint64_t	fileoff;	/* file offset of this segment */
	uint64_t	filesize;	/* amount to map from the file */
	vm_prot_t	maxprot;	/* maximum VM protection */
	vm_prot_t	initprot;	/* initial VM protection */
	uint32_t	nsects;		/* number of sections in segment */
	uint32_t	flags;		/* flags */
};
```
Overview of the Segment Command and virtual memory
---------

For this section, it might be helpful to use your hex editor to examine `main.o`. If you have hex fiend, then you can use the template in the repository that this tutorial is attached to. To use it, just clone the repository into your templates folder.

In the `main.o` file, you will see the number 0x19 immediately following the `reserved` field of the header. This is the start of the `segment_command_64` structure. 

The segment command is a command that tells the loader to load a **segment** from the memory image (pointed to by the `fileoff` field) into **virtual memory**. 

A *segment* is just a chunk of bytes in the memory image usually corresponding to different parts of a program such as the machine instructions or data tables. 

Because `main.o` is a relocatable **object file**, this file only has one `segment_command_64` (we'll explain this in more detail), but other types of Mach-O files will have many more.

*Virtual memory* is how the operating system creates the illusion that the running program has complete control over RAM. 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/6/6e/Virtual_memory.svg/500px-Virtual_memory.svg.png)

On MacOSX (and most other operating systems), even if you have 8 gbs or 16 gbs of RAM installed, the operating system will give every process 4 gbs of virtual memory. The extra ram is used by the operating system so that pieces of virtual memory do not have to be placed on the hard disk in real memory as often, as retrieving data from disk is much slower than retrieving data from memory. 

If none of this makes sense, don't worry, it will make more sense before the end of this page. We will go into a debugger and look at how the file is mapped into virtual memory. 

Fields
--------

### `cmd` and `cmdsize`

As mentioned on the Load Commands page, the `cmd` and `cmdsize` fields are common to all load commands. 

### `segname` field

The next field is the `segname` field, which normally holds the name of the segment. However, for relocatable object files, such as `main.o`, the segment name is usually blank. We'll see why later on this page, when we talk about **sections**. 

(You can see this if you open the `a.out` file in the hex editor.

### `vmaddr`, `vmsize`, `fileoff`, and `filesize`

The next field `vmaddr` represents where this segment will be loaded into virtual memory. Because relocatable object files are not loaded into virtual memory directly, for `main.o` this field represents an offset from the start of the memory image portion of the Mach-O file. In `a.out`, which is a loadable executable file that has more than one segment command, you can see this more clearly. The `__TEXT` segment has a `vmaddr` of 0x100000000, even though it starts at the beginning of the memory image portion of the file. 

`vmsize` represents how many bytes the segment will take up in memory once loaded. 

`fileoff` is the offset from the start of the memory image portion of the file where the data this command wants the loader to load into memory is located. `filesize` represents how many bytes the segment takes up in the file.

For many segments, `vmsize` will be the same as `filesize`. However, sometimes a segment command tells the loader to generate some data that is not present in the file. For example, there is a segment in `a.out` (where `segname` is `__PAGEZERO`) which tells the loader to fill a certain number of bytes in memory with 0s. This segment does not store these 0s in the file, that would be horribly inefficient, so the `filesize` is 0, but the `vmsize` is much larger.

### `maxprot` and `initprot`

The least significant three bits of these fields represent "read", "write", and "execute" permissions respectively. With a syscall, the program can change these flags at runtime, but the `maxprot` field dictates exactly which flags can be turned on and which can't.



### `nsects` field

This is the number of sections in the file. Exactly `nsects` `section_64` structs immediately follow the `segment_command_64` struct. These structs tell the loader where each section is in the segment. We will cover this in more details in a second.

### `flags` field


The flags field is defined by the following bit masks:

```c
/* Constants for the flags field of the segment_command */
#define	SG_HIGHVM	0x1	/* the file contents for this segment is for
				   the high part of the VM space, the low part
				   is zero filled (for stacks in core files) */
#define	SG_FVMLIB	0x2	/* this segment is the VM that is allocated by
				   a fixed VM library, for overlap checking in
				   the link editor */
#define	SG_NORELOC	0x4	/* this segment has nothing that was relocated
				   in it and nothing relocated to it, that is
				   it maybe safely replaced without relocation*/
#define SG_PROTECTED_VERSION_1	0x8 /* This segment is protected.  If the
				       segment starts at file offset 0, the
				       first page of the segment is not
				       protected.  All other pages of the
				       segment are protected. */
```

Section_64
-----------
```c
struct section_64 { /* for 64-bit architectures */
	char		sectname[16];	/* name of this section */
	char		segname[16];	/* segment this section goes in */
	uint64_t	addr;		/* memory address of this section */
	uint64_t	size;		/* size in bytes of this section */
	uint32_t	offset;		/* file offset of this section */
	uint32_t	align;		/* section alignment (power of 2) */
	uint32_t	reloff;		/* file offset of relocation entries */
	uint32_t	nreloc;		/* number of relocation entries */
	uint32_t	flags;		/* flags (section type and attributes)*/
	uint32_t	reserved1;	/* reserved (for offset or index) */
	uint32_t	reserved2;	/* reserved (for count or sizeof) */
	uint32_t	reserved3;	/* reserved */
};
```
There are `nsect` of these structs immediately following the `segment_command_64` struct. They are considered part of the over all segment command structure, in that their size is included in the `cmdsize` field. 

### `sectname` and `segname` fields

These are somewhat self explanatory, these fields contain the name of the section and the name of the segment. One thing to note, however, is that in relocatable object files such as `main.o`, `section_64.segname` is different than `segment_command_64.segname`, as the latter is empty, as discussed earlier. 

However, in `a.out`, `section_64.segname` is the same as `segment_command_64.segname`.


### `addr` field

This will be the address that the section will appear in virtual memory.

### `size` field, `offset` field

Size in bytes of the section, and offset from the start of the file respectively.

### `align` field

This field is the logarithm base 2 of the **memory alignment** of the section. For example, if the `align` field is 3, that means the section will be aligned to 2^3. 

Alignment means that the starting address will be a multiple of the memory alignment, and the section will be padded with 0s so that the end address of the section is also a multiple of the memory alignment. 

For example, in `main.o`, in the `__TEXT, __text` section, the starting address is 0, which is on the **alignment boundary** represented by the `align` field. 

However, it's size is 77 bytes, which is not a multiple of the **memory alignment**. To fix this, the compiler adds **padding bytes** to the end of the structure, which are all set to 0. These aren't considered to be part of any structure, but they ensure that the following struct is also on an alignment boundary.

The reason that this is done is that the processor actually accesses memory in chunks at a time. [Here](https://www.ibm.com/developerworks/library/pa-dalign/) is a very good article that explains it well. ([or here](https://web.archive.org/web/20190113155923/https://www.ibm.com/developerworks/library/pa-dalign/), if that link is dead)

### `reloff` and `nreloc` field

(... to be continued) This project is currently ongoing. I am working on it in my spare time. If you are interested in this project, email me at kingweko@gmail.com so I know that there is a demand.