# NTDExplorer File Format Support
The page consists of a list of all formats that are currently supported or queued for support to be implemented.
Common and console standard formats are prioritized for support implementation.

Rows in _italic_ are planned/partially implemented formats and not fully available yet.

## Game Image Types

| Type | Common Ext | Console(s) | Auto-Banner |
| --- | --- | --- | --- |
| _GameCube Disk Image_ | .gcm, .iso | DOL | Partial |
| NDS/DSi Cartridge/Game Image | .nds | NTR, TWL | Yes |
| _Wii Disk Image_ | .wii, .iso | RVL | Partial |
| _Wii Binary File System_ | .wbfs | RVL | Partial |
| _3DS Cartridge/Game Image_ | .3ds | CTR | Yes |
| _Wii U Disk/Game Image_ | .wud | WUP | Yes |
| _PlayStation 1 Disk Image_ | .iso | PSX | No |

## Compression Schemes

| Type | Family | Common Ext | Console(s) | Decode | Encode |
| --- | --- | --- | --- | --- | --- |
| DS Run Length Encoding | RLE | (Unmarked) | NTR, TWL | Yes | No |
| Nintendo Yaz0/LZ | LZSS | .lz, .yaz, .szs, .carc | NTR, TWL, DOL, RVL | Yes | Yes |

## Archive Types

| Type | Common Ext | Console(s) | Mount to Tree | Write |
| --- | --- | --- | --- | --- |
| _GameCube RARC Archive_ | .rarc, .arc | DOL, RVL | _Yes_ | No |
| Nitro Binary Archive | .narc, .carc, .arc | NTR, TWL | Yes | No |
| _Wii "U8" Archive_ | .arc | RVL | _Yes_ | No |

## Binary Code Types

### Main Executable

| Type | Common Ext | Arc Family | Console(s) | Header Parse | Disassembly |
| --- | --- | --- | --- | --- | --- |
| _PlayStation 1 Executable_ | .##, .psxexe | MIPS | PSX | Yes | Yes |
| NDS ARM9 Executable | .arm9 | ARM | NTR, TWL | N/A | No |
| NDS ARM7 Executable | .arm7 | ARM | NTR, TWL | N/A | No |
| DSi ARM9i Executable | .arm9i | ARM | TWL | N/A | No |
| DSi ARM7i Executable | .arm7i | ARM | TWL | N/A | No |
| _Dolphin Executable_ | .dol | PowerPC | DOL, RVL, WUP | _No_ | _No_ |

### Code Library

## Sound Types

### Sound Archive

### Sound Stream

### Wave Archive

### Sound Wave

### Sound Sequence

### Soundbank