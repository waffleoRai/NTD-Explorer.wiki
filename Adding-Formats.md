# How to Add New File Format Definitions - A Guide

There are many file explorers for game images that are far superior to this little number, but one of the main reasons I decided to write my own explorer anyway was because I found myself constantly writing new parsers and packages for file formats I came across that I wanted to probe into and figured it would be kind of nice to be able to integrate them into a single nice GUI-based app instead of constantly extracting entire game file systems to local disk and whipping up little Main scripts specific to each file and compression type every time I wanted to mess with something.

As part of this endeavor, I have tried to make it easy to integrate new type definitions and parsers. I'm not a terribly organized programmer, so the process is still a little messy and brimming with the artifacts of approaches I tried and abandoned, but I think I've rigged up a way to utilize external JARs as plugins and keep it from being too much of a headache. I've written up this guide so that if you want to add a format definition yourself, you know what interfaces you need to implement and how the app scans for type definitions.

## Things to keep in mind

1. This guide only applies to writing definitions and handlers for encryption, compression, and format types WITHIN a game file system type the application already recognizes.
I did write it so that it could recognize new ROM types so that additional consoles could be added, but especially with the GUI integration required, it's still more hard-coded than it should be and is kind of a mess to do. I'd rather not delegate additional ROM type recognition to plugins for now.

2. The only security you get is what Java covers. Adding new type definitions involves implementing a few interfaces, and anyone could in theory do whatever the hell they want in their function implementations. If you didn't write the plugin yourself, add at your own risk.

3. Right now, it only recognizes Java .class modules. So you'd probably have to write at least the interface implementations in Java. I also can't guarantee that your classes will be properly found if not JAR'd, so make sure you do that. Also, it's just more polite.

4. If you have any suggestions for how to make this process cleaner or more efficient, feel free to let me know! It might take me a while to fix, though.

## How it Works
Reflection. When the program is launched, the method `NTDProgramFiles.registerTypeDefinitions()` is called. This in turn calls methods that search the containing JAR or directory for .class files that are implementations of `NTDTypeLoader`, `NTDCompTypeLoader` (for compression definitions), or `NTDEncTypeLoader` (for encryption definitions). It then saves the type UIDs, definitions, and type managers in static maps.

This mapping was initially hard-coded with a line of code being directly added to `NTDProgramFiles.registerTypeDefinitions()` and `TypeManager.buildDetectorMap()`, but that was like really stupid, man. So I finally got off my lazy butt and changed it. It's still under testing, but hopefully I'll iron out all the kinks.

Now what does this mean for plugins?
Basically, it means that custom implementations of `NTDTypeLoader`, `NTDCompTypeLoader`, or `NTDEncTypeLoader`can be loaded from external JARs placed in the ${INSTALLDIR}/plugins folder.

## What A Plugin Needs
Obviously, you will need to create an implementation of `NTDTypeLoader`, `NTDCompTypeLoader`, or `NTDEncTypeLoader` as that is what the launcher will detect and load. However, as the goal is essentially to tell the program how to read a file format, how to display a preview of the file format, and how to export the format to a more common type, we're going to have to go over a lot more than just these three interfaces to get a good idea of how to properly implement all the methods that need to be implemented.

### Implementing NTDTypeLoader (Format Type)
An `NTDTypeLoader` implementation must have two methods: `getTypeManager()` and `getDefinition()`
This naturally leads to a discussion of the primary three interfaces that should be implemented for NTDExplorer to fully handle a file:

- `FileTypeDefinition`
- `TypeManager`
- `Converter`
