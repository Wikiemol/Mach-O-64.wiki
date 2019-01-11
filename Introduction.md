Introduction
=============
Why have I made this?
----------------------
There are currently very few (cheap) resources that teach Assembly programming well that are both for beginners and geared towards OS X.

Furthermore, despite Mach-O being the standard executable file format for OS X, there's very little written about this file format on the internet.  The official Apple website has removed their documentation regarding this file format and the documentation they did have is outdated. Furthermore, most books on assembly language programming seem to be so theoretical that they are labeled computer systems books, or so practical that they become outdated within the week they are published (a bit of an exaggeration, but you get my point). This tutorial aims to meld the two, leaning towards the practical side of things. I explain this more in the "Who is this for" section.

I am doing this in part as a resource for others and in part as a way of teaching myself, so none of this is meant to be taken as gospel. However, as I update this with information that I have learned, I hope it will help people who, like me, want to understand whats going on when they compile and run a program.


Who is this for? The n00bs of the past, the present, and future
-----------------------

After spending hours reading through outdated books and documentation on the subject of the Mach-O file format and Mac OSX ABI, and after hours on IRC trying to weasel information out of the type of folks that respond to every question with "RTFD", or "Let me google that for you" links, I have found that there is a fundamental disconnect between the experts and the 'n00bs' (like me).

What the "RTFD" and "LMGTFY" people don't understand, and what many writers of outdated tutorials and books failed to take into consideration, is that a lack of precise terminology can make it difficult to search through documentation and use google to find relevant results. Many resources simply do not provide the correct terminology, or do not explain concepts with a mind toward making it easy to search documentation or to search google and find meaningful and helpful results. If you see the color red and want to know more about red things, but do not know the word "red", it will be very difficult and frustrating to find other red things in a google search.

This document is written with searching the internet in mind. I have often chosen specific words and phrases carefully to yield the best results in search engines, and I make a point of making those phrases clear. Im addition, I chose the concepts explained so that, when understood, they will make it easier to yield accurate and up to date results in a google search, so that if push comes to shove, you won't sound stupid on stack exchange or IRC, and so that even if something I say is innacurate or becomes outdated in the future, you can still fill in the gaps with your own independent research. These concepts should help you no matter what architecture and ABI you are learning.

So if you are a n00b of the past, someone who, for example, is interested in learning about the now ancient 32 bit PowerPC architecture for whatever ungodly reason, this document should help you out (even though there are probably better references for you to use and you shouldn't be trying to resurrect voldemort). If you are a n00b of the present (living in a time near 2019), then this document will definitely help you out, because thats what I am – a n00b of the present – so I feel you. If you are a n00b of the future, and the future is a post apocalyptic wasteland devoid of detailed documentation, then this should help you wade through the scattered puddles of information found throughout the internet so that you can quickly find the puddles which are most relevant and helpful, and turn those puddles of information into oceans of understanding.

IMPORTANT 
---------
So from now on, anything in ***in bold*** is a googlable phrase that can be used to find good alternatives to fill in the knowledge dependencies of this document should any of this information be innacurate, become innacurate, should the hardware mentioned become non standard, or should any of the relevant software become unusable (or expensive) for any reason (PowerPC, I am glad you're dead and I hope there is never another outdated book written about your stupid architecture. Heres to hoping that all of the links to your documentation send back 404s). Theoretically, my hope is that it makes it easier for people to port this information to another operating system/file format/hardware architecture if they so choose.

In a addition, I have taken the liberty of taking snapshots of the links which I have deemed the most fragile using the [wayback machine](https://archive.org/web/).

What you will need to follow this tutorial
=======================
You should have some knowledge of high level programming languages already. You should be at the point where learning (not mastering) a new high level language is relatively easy. Specifically, you should be familiar with C and perhaps a few other languages.

To follow this document, it's highly recommended that you use a **[hex editor](https://en.wikipedia.org/wiki/Hex_editor)** with the ability to create custom **binary templates** or **[grammars](https://en.wikipedia.org/wiki/Formal_grammar)**. If you do not have access to this, you should still be able to write a program in your language of choice that prints the relevant information fairly easily.

What I am using and currently recommend is [Hex Fiend](https://github.com/ridiculousfish/HexFiend/), which is a free open source hex editor for Mac OS X that allows you to create binary templates in Tcl. 

In addition, you will need an **assembler** with the ability to produce **debug information**/**debug symbols** and a **debugger** that can understand this debug information. A problem that I faced early on was that many tutorials used NASM, and although NASM can assemble to Mach-O, it does not know how to provide debug information for the Mach-O format. 

We will be using the default assembler `as`, and the built in debugger `lldb`. If these have become obsolete or deprecated (like `gdb` has on mac), don't worry, there should be another one that took its place that will probably do the same things, and who's commands may even be a superset of the commands in `lldb`.

"DoCuMeNtAtIoN"
----------------
As mentioned earlier, as of the time of writing, there is no official documentation for the Mach-O file format. However, the Mac OSX Kernel is open source, (the source code is currently located [here](https://opensource.apple.com/)) and as such, we can examine the source code to see how the loader handles this file type. Luckily, there is a convenient header in the source that is fairly well commented called "loader.h". This file seems to act as some form of documentation. It's currently located [here](https://web.archive.org/web/20190109201612/https://opensource.apple.com/source/xnu/xnu-4903.221.2/EXTERNAL_HEADERS/mach-o/loader.h.auto.html). But make sure yours is up to date by going into the correct repository for whatever time period you live in. The link to the source code [https://opensource.apple.com](https://opensource.apple.com) has remained the same for decades, so hopefully it won't be too different for you. This isn't strictly necessary, but it will certainly be helpful so that you can parse the meanings of specific field values, as there are many constants used and defined that I haven't added to this document.

One more important concept to understand
-------------------
Many file format specifications use C structs as a way to talk about the structure of a file. We'll do that here.

Structs are represented in the file as they would normally appear in memory. Each field of the struct is layed out one after the other, and each field uses the **byte order** (aka **Endianness**) that your processor uses unless stated otherwise. So, for example, this struct:

```c
struct a_structure {
	uint32_t field1; //A four byte field
	char16_t field2; //A two byte field
	char field3;     //A one byte field
}
```
Would be represented like this in the file:

|Byte 1  |Byte 2|Byte 3|Byte 4|Byte 5  |Byte 6|Byte 7  |
|:------:|------|------|------|:------:|------|:------:|
|`field1`|      |      |      |`field2`|      |`field3`|

Lets begin: The Header
==========
```c
typedef int	cpu_type_t;
typedef int	cpu_subtype_t;

struct mach_header_64 {
	uint32_t	magic;		/* mach magic number identifier */
	cpu_type_t	cputype;	/* cpu specifier */
	cpu_subtype_t	cpusubtype;	/* machine specifier */
	uint32_t	filetype;	/* type of file */
	uint32_t	ncmds;		/* number of load commands */
	uint32_t	sizeofcmds;	/* the size of all the load commands */
	uint32_t	flags;		/* flags */
	uint32_t	reserved;	/* reserved */
};
```

The `mach_header_64` **header** (shown in the struct above) is the first thing in the file (file types almost universally have a header of some sort at the start of the file, which is why header is a good google search word if you are stuck because something has changed). So the first 32 bytes of every mach-o 64 file are used entirely for the header.

We can use the hex editor to see this first hand. 

`magic` Field
--------
Open up the `example/main.o` file in your hex editor. You can see the first 4 bytes are a **Magic Number**. Most files have a magic number as the first thing in the file so that the file type is easy to identify. In this specific file, the 4  bytes are `CF FA ED FE`. I compiled this on a little endian machine. Little endian just means that the processor assumes that bytes it handles are ordered from least significant byte to most significant byte. To phrase this in less technical words, little endian processors read numbers from right to left. 

So The magic number would be read as `FE ED FA CF` even though it is stored in the file `CF FA ED FE`. This number comes from the fact that the Magic number for 32 bit mach-o is `FEED FACE`. So they simply incremented the number for 64 bit mach-o.

`cputype` and `cpusubtype` Fields
----------

The `cputype` and `cpusubtype` seem pretty self explanatory from their names. But there is a bit more to these fields than it may seem. The first field, `cputype` indicates both the **ABI** or **Application Binary Interface** (see the extremely important aside below) that the file is catering to and the **Instruction set** that the machine code is using. The first byte of `cputype` is the ABI address size, which can currently take on three possible values in mac os x. `CPU_ARCH_ABI64 = 0x01`, `CPU_ARCH_ABI64_32 = 0x02` or `0x0` which (I am guessing) represents a 32 bit ABI. In this case the ABI is `CPU_ARCH_ABI64` which means that it is a 64 bit ABI, and the instruction set is i386 (AKA `x86`). Taken together, this represents `CPU_TYPE_X86_64` or the `x86_64` instruction set (which is essentially a super set of i386/x86 that adds 64 bit instructions). 

`cpu_sub_type` is the specific processor architecture and family that the file was compiled for. The values in this field are not very general, and can define anything from a specific processor to essentially restating the instruction set depending on what the `cputype` is. In this case, the subtype is `CPU_SUBTYPE_X86_64_ALL`. 

Extremely important aside: What do we mean by an operating system's ABI?
--------------
It is important to understand what an operating system ABI entails, because it is a concept that was, for me at least, somewhat confusing. It was confusing mainly because an operating system's ABI is often conflated with what is essentially an API in binary format. However, although related, an operating system's ABI is a bit more than that. We will define an Operating system's ABI as *everything that defines how you tell the operating system what to do.*  

Phrased in a different way, *the ABI is what defines the space of valid binary executables.* A valid binary executable is any binary file that can be loaded and run without loader errors or throwing system faults. (Its worth noting that a 'valid binary executable' is more like a platonic ideal, like a perfect circle or Nicolas Cage, something to work towards, but will probably never be reached, at least in complicated programs)

This is super important to understand because it defines everything that is possible for you to do as a programmer in user mode.

Another, perhaps more useful way to define an ABI is to list everything that an operating system's ABI is generally composed of, I.e. everything that defines the structure of an executable:

- The interface with the operating system's **loader** (this interface is just a fancy way of referring to the executable file format that the operating system accepts)
- The **system calls** available on the operating system.
- The **calling convention** that the system calls use.
- The **instruction set** that the operating system supports and the instructions that the operating system exposes (intentionally or [not intentionally](https://www.youtube.com/watch?v=_eSAF_qT_FY)).
- The **security features** on the operating system.
- The pre compiled tools that come with the operating system that are *extremely important* or even *necessary* for many executables to run. (E.g. linkers, dynamic linkers, and debuggers).

No matter what operating system you are on, understanding the above will give you Keanu Reeves level control over everything on your computer (not Neo. Neo is fictional, Keanu Reeves is real and all powerful). 


`filetype` Field
-----------------

This is another field that seems pretty self explanatory. However, unlike the `cputype` field, it actually is self explanatory. This just describes what type of mach-O file it is. Is it an object file? Is it an executable? There are currently 11 possible values for this field. `loader.h` defines the 11 possible values and briefly describes them. 

```c
/*
 * Constants for the filetype field of the mach_header
 */
#define	MH_OBJECT	0x1		/* relocatable object file */
#define	MH_EXECUTE	0x2		/* demand paged executable file */
#define	MH_FVMLIB	0x3		/* fixed VM shared library file */
#define	MH_CORE		0x4		/* core file */
#define	MH_PRELOAD	0x5		/* preloaded executable file */
#define	MH_DYLIB	0x6		/* dynamically bound shared library */
#define	MH_DYLINKER	0x7		/* dynamic link editor */
#define	MH_BUNDLE	0x8		/* dynamically bound bundle file */
#define	MH_DYLIB_STUB	0x9		/* shared library stub for static */
					/*  linking only, no section contents */
#define	MH_DSYM		0xa		/* companion file with only debug */
					/*  sections */
#define	MH_KEXT_BUNDLE	0xb		/* x86_64 kexts */
```

`ncmds` and `sizeofcmds` Fields
-----------------------------
The overall structure of the mach-O file type is as follows: 

|Mach-O Header        |
|:-------------------:|
|Load Command[1]      |
|Load Command[2]      |
|....                 |
|Load Command[`ncmds`]|
|Memory Image         |
|         ...         |
|EOF                  |

The first cell represents the `mach_header_64` struct. Every "Load Command[`i`]" cell represents a load command struct of varying size, but each struct has at the top a field that records which command it is, and the size of the struct.

Finally, you have the **Memory Image**.

The load commands are located right after the header. The load commands are like a map that tells the loader how to navigate the memory image located after the load commands. The memory image is what will be loaded into memory by the loader right before the executable starts to run. 

The `ncmds` field is how many load commands there are, and the `sizeofcmds` field tells you the combined size of all the load commands in bytes. It is the sum of the size of all of the load commands. 

There are 4 load commands in the `main.o` file, and their combined size is 520 bytes. 

`flags` Field
---------------

The `flags` field is where a lot of miscellaneous information about the file is stored. Each bit in the field represents a statement about about the file. If the bit is 1, then the corresponding statement is true. In `loader.h` the **bit masks** for each bit are defined and described.

```c
/* Constants for the flags field of the mach_header */
#define	MH_NOUNDEFS	0x1		/* the object file has no undefined
					   references */
#define	MH_INCRLINK	0x2		/* the object file is the output of an
					   incremental link against a base file
					   and can't be link edited again */
#define MH_DYLDLINK	0x4		/* the object file is input for the
					   dynamic linker and can't be staticly
					   link edited again */
#define MH_BINDATLOAD	0x8		/* the object file's undefined
					   references are bound by the dynamic
					   linker when loaded. */
#define MH_PREBOUND	0x10		/* the file has its dynamic undefined
					   references prebound. */
#define MH_SPLIT_SEGS	0x20		/* the file has its read-only and
					   read-write segments split */
#define MH_LAZY_INIT	0x40		/* the shared library init routine is
					   to be run lazily via catching memory
					   faults to its writeable segments
					   (obsolete) */
#define MH_TWOLEVEL	0x80		/* the image is using two-level name
					   space bindings */
#define MH_FORCE_FLAT	0x100		/* the executable is forcing all images
					   to use flat name space bindings */
#define MH_NOMULTIDEFS	0x200		/* this umbrella guarantees no multiple
					   defintions of symbols in its
					   sub-images so the two-level namespace
					   hints can always be used. */
#define MH_NOFIXPREBINDING 0x400	/* do not have dyld notify the
					   prebinding agent about this
					   executable */
#define MH_PREBINDABLE  0x800           /* the binary is not prebound but can
					   have its prebinding redone. only used
                                           when MH_PREBOUND is not set. */
#define MH_ALLMODSBOUND 0x1000		/* indicates that this binary binds to
                                           all two-level namespace modules of
					   its dependent libraries. only used
					   when MH_PREBINDABLE and MH_TWOLEVEL
					   are both set. */ 
#define MH_SUBSECTIONS_VIA_SYMBOLS 0x2000/* safe to divide up the sections into
					    sub-sections via symbols for dead
					    code stripping */
#define MH_CANONICAL    0x4000		/* the binary has been canonicalized
					   via the unprebind operation */
#define MH_WEAK_DEFINES	0x8000		/* the final linked image contains
					   external weak symbols */
#define MH_BINDS_TO_WEAK 0x10000	/* the final linked image uses
					   weak symbols */

#define MH_ALLOW_STACK_EXECUTION 0x20000/* When this bit is set, all stacks 
					   in the task will be given stack
					   execution privilege.  Only used in
					   MH_EXECUTE filetypes. */
#define MH_ROOT_SAFE 0x40000           /* When this bit is set, the binary 
					  declares it is safe for use in
					  processes with uid zero */
                                         
#define MH_SETUID_SAFE 0x80000         /* When this bit is set, the binary 
					  declares it is safe for use in
					  processes when issetugid() is true */

#define MH_NO_REEXPORTED_DYLIBS 0x100000 /* When this bit is set on a dylib, 
					  the static linker does not need to
					  examine dependent dylibs to see
					  if any are re-exported */
#define	MH_PIE 0x200000			/* When this bit is set, the OS will
					   load the main executable at a
					   random address.  Only used in
					   MH_EXECUTE filetypes. */
#define	MH_DEAD_STRIPPABLE_DYLIB 0x400000 /* Only for use on dylibs.  When
					     linking against a dylib that
					     has this bit set, the static linker
					     will automatically not create a
					     LC_LOAD_DYLIB load command to the
					     dylib if no symbols are being
					     referenced from the dylib. */
#define MH_HAS_TLV_DESCRIPTORS 0x800000 /* Contains a section of type 
					    S_THREAD_LOCAL_VARIABLES */

#define MH_NO_HEAP_EXECUTION 0x1000000	/* When this bit is set, the OS will
					   run the main executable with
					   a non-executable heap even on
					   platforms (e.g. i386) that don't
					   require it. Only used in MH_EXECUTE
					   filetypes. */

#define MH_APP_EXTENSION_SAFE 0x02000000 /* The code was linked for use in an
					    application extension. */

#define	MH_NLIST_OUTOFSYNC_WITH_DYLDINFO 0x04000000
					/* The external symbols listed in the nlist
   					   symbol table do not include all the symbols
					   listed in the dyld info. */

#define	MH_SIM_SUPPORT 0x08000000	
```

In `main.o` the flags field reads `0x2000` which is `MH_SUBSECTIONS_VIA_SYMBOLS`. This just means that it is okay for the linker to strip out code which is unreachable or not used, (e.g. ```if(0) {printf("I'm dead");}```

`reserved` field
-----------------
The last thing in the header file is the `reserved` field. As far as I am aware, this field is not currently used for anything, but it is here in case Apple decides to use it for something in the future. By adding this field in advance, they won't have to worry as much about backwards compatibility issues. 