# NTD Explorer - Encryption/Key Guide
Here is the list of keys that NTDExplorer currently recognizes (though some are not implemented) for decrypting secure regions of game ROM images.

The keys are NOT included with the Java package. You must obtain each key yourself, by dumping from a console you legally own, and load the data into the Explorer.

## What Do I Need For...
Here's the TL;DR rundown for which keys you would need to look at what kinds of files or images.

The following types of images are not encrypted (in any standard manner) - you need no keys to pop them open in NTDExplorer and look at their files.
- PS1 Disc Images
- GameCube Disc Images
- NDS/DSi Cartridges
- Wii Disc Partition Tree (But not contents of partitions)
- 3DS Cartridge External NCSD (But contained NCCH's are almost always encrypted)
- Switch Cartridge Container (But contained NCAs are almost always encrypted)

The following types of files or images ARE encrypted. You will need a key for NTDExplorer to read their filesystems, files, or other data.

| Image File/Type | Required Key(s) | Description |
| --- | --- | --- |
| NDS/DSi ARM9 Main | `ntr_blowfish` | Beginning of NDS ARM9 main executable is usually blowfish encrypted. If you want to disassemble, will have to account for that. |
| DSi ARM9 Main | `twl_blowfish` | Beginning of NDS ARM9 main executable is usually blowfish encrypted. If you want to disassemble, will have to account for that. |
| DSi ARM9i Main | `twl_common` | Large section of DSi ARM9i main also usually has a layer of modcrypt. |
| Wii Disc Partition | `rvl_common` | Need common Wii key to actually read file systems/files of disc partitions. |
| Wii Raw Save | `rvl_sd_common`, `rvl_sd_iv` | Raw save files are encrypted using the Wii SD key. If want to import banner, need to decrypt. |
| 3DS Game Cart NCCH | `ctr_common9`, `ctr_25X` | File systems are contained within encrypted NCCH carts on 3DS carts. Need boot9 and 25X keys to read. |
| New3DS Game Cart NCCH | `ctr_common9`, `ctr_25X`, `ctr_18X`, `ctr_1BX` | Same story as w/ standard 3DS carts, but with two new keyslots. |
| 3DS Cartridge Savegame | `ctr_common9`, [ctr_cartromid] | Savedata on 3DS gamecarts are also encrypted because Nintendo hates you. If the savefile dump is raw, requires an ID number that's hardcoded into the cartridge and has to be dumped along with the other cart data.|
| Wii U Disc Image | `wup_common` | Common Wii U disc key is needed to derive GM partition keys. |
| Switch Cart Image | `hac_common`, (`hac_title`) | NCA header key and table of common keys needed to decrypt NCA contents. Sometimes a title key is needed for an NCA, but for some reason the goods on cart images tend not to use title specific keys. |
| Switch Patch (NSP) | `hac_common`, (`hac_title`) | Same as cart image (this applies to any NCA container) |

## Nintendo DS/DSi
NDS/DSi ROM images can be dumped either via hardmod for the ECE competent (ie. not me) or via a homebrewed 3DS using gm9. Resulting images are mostly plaintext, and if one was only interested in mining the filesystem for assets, DS/DSi encryption is probably a nonissue.
The most common regions to be encrypted on a DS/DSi ROM are parts or all of the ARM9, ARM9i, and sometimes ARM7i executables. If you wanted to disassemble the game code or boot routine, then this could be an issue.

### DS Blowfish Encryption
DS ROMs contain a "secure area" at 0x4000 - 0x7FFF IF that region contains the ARM9 entry code (ie. the file that NTDExplorer calls "main.arm9"). 
Now, this entire region is encrypted for transfer to the DS system when the game boots, but my understanding is that when sitting on the ROM only the first 2kb are encrypted? (see http://problemkaputt.de/gbatek.htm#dscartridgesecurearea)
I also haven't studied the DS cart boot procedure that closely, so I don't know that main.arm9 is copied to memory and read as code exactly as is or if there's some shenanigans going on. However, if you're in a position where disassembled DS code is meaningful to you, you probably already know a lot about the DS and what you are looking for. That said, I am extremely happy to take corrections to this documentation and make improvements to the program.

**-- Key --**

```
DS Mode - ntr_blowfish
DSi Mode - twl_blowfish
```

These keys are `0x1048 bytes` (4168 bytes).
They can be found on the BIOS of your DS or DSi. I'm looking into where to find them on the 3DS. They can be dumped via hardmod or probably using gm9 on a homebrewed 3DS.

According to nocash...

ntr_blowfish location:
```
DS/DS Lite -- ARM7 ROM (0x00000030 - 0x00001077)
DSi/DSiXL  -- ARM9 ROM (0xFFFF99A0 - 0xFFFFA9E7)
```

twl_blowfish location:
```
DSi/DSiXL  -- ARM7 ROM (0x0000C6D0 - 0x0000D717)
```

**-- NTDExplorer Implementation --**

_Incomplete_

There's an encryption definition in the NDS class with a skeleton decryption routine (that will probably be deleted and rewritten completely in a new class), but currently both NTDExplorer and the NDS ROM parser ignore it completely. In other words, DS Blowfish is NOT automatically detected by NTDExplorer - if you wish to examine main.arm9, you have to know whether it is there, extract main.arm9, and run it through another program that can do the full decryption.

It will however recognize and save `ntr_blowfish` and `twl_blowfish` if provided by user.

### DSi Modcrypt
DSi cartridges can also have up to 2 regions covered by an additional AES-CTR encryption scheme termed "Modcrypt".
Fortunately, it seems that Modcrypt does not require a BIOS/firmware key to unlock. All keys and IVs (initialization vectors) are derived from data on the cart.

**-- NTDExplorer Implementation --**

_Incomplete_

The encryption definition is applied to main.arm9i, main.arm7i, or theoretically any other files on a ROM covered by either modcrypt region. The AES-CTR encryption/decryption routine (in DSModcrypt.java) appears to work accurately. However, I am still having difficulty getting the key to generate correctly. The key pair is derived from data on the cart, but it isn't entirely clear to me how the key pair is combined into a single key to use for AES. 

As such, if you are interested in disassembling DSi code sitting behind a layer of modcrypt decryption, right now my suggestion is to extract the file of interest (probably main.arm9i) and run it through a tool that can decrypt modcrypt. Then please tell me what that tool is because I would like to look at its code to see wtf they did to get the key.

### DSi Additional AES (SD Card)

## Nintendo Wii
Wii software can either be dumped directly from discs using the CleanRip homebrew (usually), or directly from a Wii NAND image. Save files can also be dumped via homebrew or from a NAND image.
Most Wii files, both on NAND and from a Wii DVD require decryption to read fully. The encryption keys required to simply read the data are common to all Wii consoles.

### Wii Disc Encryption
The data in Wii disc partitions are encrypted via AES-128-CBC using a key found in the partition ticket that is in turn encrypted using the common Wii disc key.

**-- Key --**

The key is called `rvl_common` in NTDExplorer.
This common key is 16 bytes (128 bits) and its hash values are as follows:

```
SHA-1 -- ebeae6d2762d4d3ea160a6d8327fac9a25f8062b
MD5  -- 8d1a2ebcd82a3469b77facf15d9c8e50
```

This key can be dumped from a homebrewed Wii.

**-- NTDExplorer Implementation --**

_Wii Discs Only_

Without `rvl_common`, imported Wii disc partition trees will simply have a file named `data.aes` which contains the encrypted partition data as-is from the disc image.
If `rvl_common` is present, the partition data will be decrypted to a buffer on disc and a GameCube file tree will be created referencing this buffer file and mounted to the tree in place of `data.aes`.

### Wii Save Encryption

### Wii NAND Encryption

## Nintendo 3DS
The 3DS uses 64 AES-CTR key slots to store keys/key X-Y pairs for various operations including decrypting NAND files, save files, and game carts. Some of these keys are common to all 3DS systems (2D, 3D, Old and New), while some of them are specific to the individual console.
These are initialized by boot9 (the 3DS ARM9 bootloader) and the firmware when the 3DS boots.

### 3DS Common Keys - Firmware Independent
Most of the common keys can be obtained from a boot9 ROM image which can in turn be obtained from a brewed 3DS (eg. using gm9). The file accepted by NTDExplorer is just an array of the 64 keyslot structures (X, Y, Normal) with all non-common keys left zeroed. Many game carts can be read using these common keys, though SD and NAND data should not be readable without the console-specific keys for the system that produced them.

**-- Key --**

The key is called `ctr_common9` in NTDExplorer.
A `ctr_common9` file that is importable to NTDExplorer should be `0xc00` bytes in length - there are 64 (0x40) keyslots, each 0x30 bytes long (0x10 for keyX, 0x10 for keyY, and 0x10 for normal key).
`ctr_common9` only has values set for keyslots that are initialized by boot9 - anything initialized by the firmware (which is loaded by boot9 and runs afterward) is going to be zeroed out in this file, including 0x25 keyX which is required for decrypting many game carts.

Hash values:
```
SHA-1 -- 214a27108f924938b3b5c97afba147b806dfceac
MD5  -- 7dd88cb8a266bb013187ba5a5d7df9c2
```
I will add a tool to the key import menu options that generates `ctr_common9` given a boot9.bin.

### 3DS Common Keys - Firmware Dependent
As most of the common AES keys when the 3DS was first released can be pretty easily dumped off of the boot9 ROM if you know where to look, Nintendo probably decided that the 3DS could do with some beefed up security. Thus, with the release of firmware version 7, they added a new keyslot that could be used for software NCCHs (slot 0x25). Later firmware versions added two more keyslots. 
The X key for these slots is common to all 3DS systems, but because their initialization is handled by the firmware and not the bootrom, they are a much more massive pain in the ass to derive via reverse engineering. I eventually plan to write methods that mimic the firmware key generation so that they can be derived from a boot9 ROM or firmware image like the others, but because the documentation I have is a little light on the details this will probably have to involve me digging through the firmware file for the responsible functions myself. It is known that the 0x25 X key is derived using the same function as the savegame Y key, but I can't seem to get a straight answer on what parameters are used to call this function for 0x25X - what data do I hash over, what key do I use for CMAC etc. 

Therefore for now, these three keys will need to be provided as-is separately. Slots 0x18 and 0x1B are exclusive to the New3DS, so while I've allotted names for the key files, they are only as well supported as New3DS software. Slot 0x25 is very commonly used for retail carts made after 2013 or so, so it would probably be good to have.

**-- Key --**

Although manually entering the 16 byte value into keyslot 0x25 in your `ctr_common9` file will have the same effect, until the firmware method for deriving 0x25X has been emulated, NTDExplorer will look for this X key under `ctr_25X`.

Hash values:
```
SHA-1 -- 4231f2b435ec7a456c0acc5fafcd4cb949f83bc0
MD5  -- 817fd1bffba60f79cf8cdf19caf28923
```

The New3DS has two additional keyslots for use in cartridge/NCCH encryption. Until integrated with `ctr_common9`, these keys will be known to NTD Explorer as `ctr_18X` (SHA1: `fbeaa933dc7d4997463e8973ad1867c0b245e0bd`) and `ctr_1BX` (SHA1: `1e96be527ac64e6f6929b38760b1a4873d051b96`).

All three of these files are the raw X keys and should be 0x10 bytes.

### 3DS Console Specific Keys
In addition to the keys common to all 3DS console, every 3DS console has several console-specific keys for encrypting data that is only meant to be read by that individual 3DS. These are used to encrypt the NAND and SD card.
There are two main types of console-specific keys. The main set is derived from the OTP memory region (hard coded into a given 3DS) and used for the NAND. OTP can be dumped using gm9. The other set is derived from the movable.sed file and used to encrypt files on the SD card.

**-- NTDExplorer Implementation --**

_TBD_

I may add support for scanning SD cards and NAND images for importable 3DS software. This would involve building console profiles from dumps of movable.sed and otp.bin and using those to read SD cards and NAND images from those consoles. Though I've already gone ahead and added the methods to generate the console keysets from otp.bin and movable.sed, fully implementing SD/NAND decryption is a low priority since plaintext files from NAND or SD cards can already be dumped directly from a brewed 3DS.

### 3DS Cartridge IDs

Savegames stored on 3DS cartridges are usually encrypted and require not only 3DS common keys to decrypt, but sometimes the cartridge instance specific output of the system function getRomId(). In other words, if you want to work with a raw save, you will have to remember to dump an additional file from the cart - in gm9 these data appear to be dumped in the small <PARTID>_v<VER>-priv.bin files. Remember to nab those when you do your dumping, never know if you'll need them.

## Nintendo Wii U
Only two keys appear to be required to read the system info and game data partitions on Wii U discs (WUD images): the disc common key and the game specific key. I don't know at this point where these come from on the Wii U since the homebrew dumper I use automatically dumps these keys with the WUD and fan documentation for the Wii U is lacking compared to other consoles (not surprisingly).
I haven't figured out how to read the update partitions yet, so maybe those have other keys.

### Wii U Disc Encryption
Like Wii discs, Wii U discs are separated into partitions, most of which are AES-CBC encrypted. The partition table and the SI partition are encrypted with the game key. The SI (probably "System Info") partition contains the tickets and certificates for all game data (GM) partitions. There are also usually a couple of other partitions, probably updates. 

**-- Key --**

The key is called `wup_common` in NTDExplorer.
This common key is 16 bytes (128 bits) and its hash values are as follows:

```
SHA-1 -- 6a0b87fc98b306ae3366f0e0a88d0b06a2813313
MD5  -- a243bc56da48bd4eb55c726ecd758d49
```

If you use the WUD dumper homebrew application, it will dump the disc image in (usually) 12 2GB parts along with the common and game keys. Import common.key from any dump (it's common, so it's the same for any disc) into NTDExplorer and it will register this as `wup_common`.

**-- NTDExplorer Implementation --**

_Wii U Discs Only_

The WUD importer will user to browse for the game key before attempting to load the WUD. Upon failure to provide the game key, the importer will simply exit without importing. The game key is needed to read the partition table, so if it isn't present, then nothing can be read from the disc.
If the game key is provided, but `wup_common` is not registered with NTDExplorer, the imported tree will consist of the decrypted SI partition with the other partitions being "[PARTNAME].aes" file nodes.

## Nintendo Switch
The Switch, like the 3DS, has a battery of keys and key tables for various specific functions. In order to read NCAs (containers within cartridge images or patches that contain the actual data of interest, akin to the 3DS's NCCHs), NTDExplorer uses the NCA header key (256-bit, used to read NCA headers), the title KEK keytable (used for to derive keys for partitions that were encrypted with a title key) and the Key Area keytable (used to decrypt partition keys that are stored in the NCA header). 
If you have used something like lockpick_rcm to dump your Switch keys, you probably have two text files: prod.keys (which includes common and console specific keys) and title.keys (which includes title keys stored on your console). NTDExplorer can generate its `hac_common` and `hac_title` from these files. It only reads the keys it needs at this time, so console specific keys will not be imported.

## What about other consoles?
As I know more about older systems, I will add additional decryption routines. However, encryption is far less common in older consoles. Though encrypted files and regions can certainly pop up in individual games, disc/cart/BIOS encryption isn't generally standard. That is, if you have a dumped game image, the version you have is probably either already plaintext or simply compressed and doesn't require a key from the system.

## Key List

| NTDEx Key Name | Description | Size | SHA1 Hash | MD5Sum |
| --- | --- | --- | --- | --- |
| ntr_blowfish | DS Blowfish Key - Decrypts first 2kb of main.arm9 | 0x1048 | - | - |
| twl_blowfish | DSi Blowfish Key - Decrypts first 2kb of main.arm9i | 0x1048 | - | - |
| rvl_common | Wii Common Disk Key - Decrypts Wii Disc Partitions | 0x10 | ebeae6d2762d4d3ea160a6d8327fac9a25f8062b | 8d1a2ebcd82a3469b77facf15d9c8e50 |
| rvl_sd_common | Wii Common SD Key - Decrypts Wii Save Data | 0x10 | 1037d880102ff021c22ba8f5df53d798cf44dd0b | ef33e224e45c8d8c35ce32d8a810b603 |
| rvl_sd_iv | Wii Common Disk IV - Decrypts Wii Save Data | 0x10 | 25aeef2e601ede3e1617543beb2edeb08af87da8 | d9f2b2e045d22d3805a67fe0c340ccd2 |
| ctr_common | 3DS Common Keys | 0xc00 | - | - |


## Sources

[Nocash GBATEK Document](http://problemkaputt.de/gbatek.htm)
[DSiBrew](https://dsibrew.org/wiki/Main_Page)
