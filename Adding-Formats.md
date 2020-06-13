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

`waffleoRai_Files.FileTypeDefinition` primarily just lets a program know that the file type exists. Some abstract implementations I have already written demand additional methods for data interpretation (which I will get to shortly), but for the most part the purpose of a `FileTypeDefinition` is to give a format UID (for noting in the saved file tree so that type detection doesn't need to be done every time the tree is loaded) and format family (is it an audio stream, an image, an archive, what?). This is the only implementation that I would say is really mandatory.

`waffleoRai_NTDExCore.filetypes.TypeManager` is an abstract class that essentially tells NTDExplorer whether a file (or stream of data) may be of a certain type, and how the backend and GUI should handle files that have been tagged as this type. This determines the type's preview panel, for example. If you just want your type to be recognized and tagged by the program, but don't need the program to generate previews do anything with the file in particular, then you don't need to write a custom subclass.

`waffleoRai_Files.Converter` is what is says on the box, a type conversion interface. Selecting the general "Export..." option on a file in the tree will cause NTDExplorer to find the `TypeManager` for the tagged type (if nonnull) which in turn can provide a default `Converter` that will take the file data from the ROM, convert it, and rewrite it to disk at the specified path in the format defined by the `Converter`. For example, an audio stream format in a game would do well to provide a `Converter` that exports to a .wav file. Implementing `Converter` for a type is also optional. If there isn't really an appropriate common format to export to or your main intent is tagging the type rather than manipulating data of that type, then it is appropriate to simply return a null `Converter`.

#### FileTypeDefinition
A FileTypeDefinition must implement 6 methods:
- `public int getTypeID()` - This is what returns the 31-bit GUID of the type definition. A good choice would be the magic number of the file type or perhaps a hash of the description or extension. Since it's a GUID, it must not conflict with the GUID of any other type (existing GUID table in wiki). Additionally, the highest bit must be _unset_. This bit is used to tell NTDExplorer whether the GUID belongs to a compression (set) or format (unset) definition.
- `public String getDescription()` - This retrieves the description displayed in the file information box in the GUI. This basically tells a user what a file of this type is. An example might be "Binary Revolution Sound Archive" or "Nitro Color Resource".
- `public void setDescriptionString(String s)` - This method is mandated in case multilingual support is added. This is here so that the description string can be defined by an external file and set at runtime rather than being hard-coded into the definition class.
- `public Collection<String> getExtensions()` - Get all string extensions that have been associated with this file type. In many cases, there will only be one. However, there are also a fair few cases where a single file type has been seen with different extensions depending upon who encoded it or what subtype it has. For example, the standard extension for the DS Nitro Archive is .narc, but NTR-AMCE-USA uses .carc as the extension for its LZ compressed NARCs. This method is called by NTDExplorer to use as a "hint" for what formats a file might be and what to check first. It is appropriate to return null or an empty collection. List elements should _not_ include the leading '.'. Not case sensitive, ie. "NCLR" and "nclr" are treated the same. There is no point in including "bin" in this collection, as it will be ignored.
- `public String getDefaultExtension()` - Get what could be considered the primary single default extension string for this file type. This method is utilized for auto file-renaming in the event that the user wants the name extensions to reflect their type. This method IS case-sensitive. Return value should _not_ include the leading '.'.
- `public FileClass getFileClass()` - This is used to determine what _kind_ of data a file of this format would be holding. In the GUI, this is reflected by the icons that appear next to the file nodes on the explorer tree. For example, a sseq file would be of the `SOUND_SEQ`, whereas a brres file might be a `_3D_MODEL`. `waffleoRai_Files.FileClass` is itself an enum, so to see what options are available, check out the source.

I have also included some abstract subtypes of `FileTypeDefinition` as well for particular kinds of files. They usually go ahead and implement `getFileClass()` as they are meant for certain kinds of formats, but require additional data processing methods instead.

| Subclass | FileClass | Additional Interfaces/Classes |
| ----- | ----- | ----- |
| `waffleoRai_Containers.ArchiveDef` | ARCHIVE | DirectoryNode |
| `waffleoRai_Executable.BincodeTypeDef` | CODELIB (Unless overridden) | BinInst |
| `waffleoRai_Image.PaletteFileDef` | IMG_PALETTE | Palette, FileNode |
| `waffleoRai_Image.PalettedImageDef` | N/A | Palette, FileNode |
| `waffleoRai_Containers.SoundArchiveDef` | SOUND_ARC | N/A |
| `waffleoRai_SeqSound.SoundSeqDef` | SOUND_SEQ | N/A |
| `waffleoRai_Sound.SoundFileDefinition` | N/A | Sound, FileNode |
| `waffleoRai_Sound.WaveArcDef` | SOUND_WAVEARC | Sound, FileNode |
| `waffleoRai_soundbank.SoundbankDef` | SOUNDBANK | SynthBank, FileNode |

#### TypeManager
TypeManager is an abstract base class. A subclass of TypeManager must implement 5 methods:
- `public boolean isOfType(FileNode node)`
- `public FileTypeNode detectFileType(FileNode node)`
- `public Converter getStandardConverter()`
- `public List<FileAction> getFileActions()`
- `public JPanel generatePreviewPanel(FileNode node, Component gui_parent)`

#### Converter

### Implementing NTDCompTypeLoader (Compression Type)

### Implementing NTDEncTypeLoader (Encryption Type)

## The FileNode Tree & FileNode Metadata