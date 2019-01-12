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

So if you are a n00b of the past, someone who, for example, is interested in learning about the now ancient 32 bit PowerPC architecture for whatever ungodly reason, this document should help you out (even though there are probably better references for you to use and you shouldn't be trying to resurrect voldemort). If you are a n00b of the present (living in a time near 2019), then this document will definitely help you out, because thats what I am - a n00b of the present - so I feel you. If you are a n00b of the future, and the future is a post apocalyptic wasteland devoid of detailed documentation, then this should help you wade through the scattered puddles of information found throughout the internet so that you can quickly find the puddles which are most relevant and helpful, and turn those puddles of information into oceans of understanding.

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
Many file format specifications use C structs as a way to talk about the structure of a file. We'll do that in this wiki.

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

