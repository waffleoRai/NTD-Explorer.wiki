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

| Type | Family | Common Ext | Console(s) | Decode | Encode | Auto Detect |
| --- | --- | --- | --- | --- | --- | --- |
| DS Run Length Encoding | RLE | (Unmarked) | NTR, TWL | Yes | No | Usually |
| Nintendo Yaz0/LZ | LZSS | .lz, .yaz, .szs, .carc | NTR, TWL, DOL, RVL | Yes | Yes | Usually |

## Archive Types
Marked with "ARC" icons.

| Type | Common Ext | Console(s) | Mount to Tree | Write | Auto Detect |
| --- | --- | --- | --- | --- | --- |
| _GameCube RARC Archive_ | .rarc, .arc | DOL, RVL | _Yes_ | No | Yes |
| Nitro Binary Archive | .narc, .carc, .arc | NTR, TWL | Yes | No | Yes |
| _Wii "U8" Archive_ | .arc | RVL | _Yes_ | No | Yes |

## Binary Code Types

### Main Executable
Marked with "EXE" icons.

| Type | Common Ext | Arch Family | Console(s) | Header Parse | Disassembly | Auto Detect |
| --- | --- | --- | --- | --- | --- | --- |
| _PlayStation 1 Executable_ | .##, .psxexe | MIPS | PSX | Yes | Yes | Yes |
| NDS ARM9 Executable | .arm9 | ARM | NTR, TWL | N/A | No | Main |
| NDS ARM7 Executable | .arm7 | ARM | NTR, TWL | N/A | No | Main |
| DSi ARM9i Executable | .arm9i | ARM | TWL | N/A | No | Main |
| DSi ARM7i Executable | .arm7i | ARM | TWL | N/A | No | Main |
| _Dolphin Executable_ | .dol | PowerPC | DOL, RVL, WUP | _No_ | _No_ | Yes |

### Code Library
Marked with "LIB" icons.

## Graphics Types
Broad category including any graphics asset, 2D or 3D.

### Palette Data
Marked with "PLT" icons.

| Type | Common Ext | Console(s) | BitDepth | Viewable | Export | Write | Auto Detect |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Nitro Color Resource | .nclr | NTR, TWL | 15bit color for 4/8 bit images | Yes | PNG, _CSV_ | No | Yes |

### Image Data
Can be different icons depending on what type of asset the format is used for. Includes "IMG" (image), "ICO" (icon), "SPR"(sprite/spritesheet), "TLE" (tile/tileset), "TLM" (tile map), and "TXR" (texture). A format may be used for multiple things, but the classification will try to reflect its most common usage.

| Type | Common Ext | Console(s) | Subtype | BitDepth | Requires External Data | Viewable | Export | Write | Auto Detect |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Nitro Character Graphics Resource | .ncgr | NTR, TWL | TLE | 4bit, 8bit | Yes (PLT) | Yes | PNG | No | Yes |
| Nitro Screen Resource | .nscr | NTR, TWL | TLM | 4bit, 8bit | Yes (PLT,SPR,TLE) | Yes | PNG | No | Yes |

## Sound Types

### Sound Archive
Marked with "SAR" icons.

A sound archive may not necessarily be the same as a regular archive though a regular archive can contain sound files. Nintendo uses a lot of special sound archive types that contain metadata about which sound files match to each other and often contain many link nodes allowing the same sound data to be referred to by multiple paths with multiple file names.
These _can_ be rendered to file trees, but their internal complexity should not be ignored.

| Type | Common Ext | Console(s) | Tree Extraction | Has Multi Name | Auto Detect |
| --- | --- | --- | --- | --- | --- |
| Nitro Sound Data Archive | .sdat | NTR, TWL | Group, Type | Yes | Yes |
| _GameCube JSound Archive_ | .aaf, .baa | DOL | _TBD_ | _?_ | _?_ |
| _Binary Revolution Sound Archive_ | .brsar, .rsar | RVL | Group, Node Data | Yes | Yes |

### Sound Stream
Marked with "STM" icon.

| Type | Common Ext | Console(s) | Encodings | Playback | To WAV | Write/Encode | Auto Detect |
| --- | --- | --- | --- | --- | --- | --- | --- |
| _PlayStation 1 CD-XA Stream_ | .str | PSX | VAG-ADPCM | _Yes_ | _Yes_ | No | Partial |
| _GameCube Audio Stream_ | .ast | DOL, RVL | ? | _Yes_ | _Yes_ | No | _TBD_ |
| Nitro Sound Stream | .sstm | NTR, TWL | PCM8, PCM16, IMA-ADPCM | Yes | Yes | No | Yes |
| _Binary Revolution Sound Stream_ | .brstm, .rstm | RVL | PCM8, PCM16, DSP-ADPCM | Yes | Yes | No | Yes |

### Wave Archive
Marked with "WAR" icon.

| Type | Common Ext | Console(s) | Tree Extraction | Write | Auto Detect |
| --- | --- | --- | --- | --- | --- |
| Nitro Wave Archive | .swar | NTR, TWL | Index | No | Yes |
| _Binary Revolution Wave Archive_ | .brwar, .rwar | RVL | Index | No | Yes |

### Sound Wave
Marked with "WAV" icon.

| Type | Common Ext | Console(s) | Encodings | Playback | To WAV | Write/Encode | Auto Detect |
| --- | --- | --- | --- | --- | --- | --- | --- |
| _PlayStation 1 VAG Wave_ | .vag, .vagp | PSX | VAG-ADPCM | Yes | Yes | No | Yes |
| _GameCube Audio Wave_ | .aw | DOL, RVL | DSP-ADPCM | Yes | Yes | No | Yes |
| Nitro Sound Wave | .swav | NTR, TWL | PCM8, PCM16, IMA-ADPCM | Yes | Yes | No | Yes |
| _Binary Revolution Sound Wave_ | .brwav, .rwav | RVL | PCM8, PCM16, DSP-ADPCM | Yes | Yes | No | Yes |

### Sound Sequence
Marked with "SEQ" icon.

| Type | Common Ext | Console(s) | Playback | To MIDI | Write/Encode | Auto Detect |
| --- | --- | --- | --- | --- | --- | --- |
| _PlayStation 1 Sound SEQ_ | .seq, .seqp | PSX | Yes | Yes | Yes | Yes |
| _GameCube Jaiseq_ | .jaiseq | DOL | _Yes_ | _Yes_ | _No_ | _Yes_ |
| Nitro Composer Sequence | .sseq | NTR, TWL | Mostly | Mostly | No | Yes |
| Procyon SMD Sequence | .smd | NTR | Yes | Yes | No | Yes |
| _Binary Revolution Sequence_ | .brseq, .rseq | RVL | Mostly | Mostly | No | Yes |

### Soundbank
Marked with "BNK" icon.

| Type | Common Ext | Console(s) | Structure | Playback | To SF2 | Write/Encode | Auto Detect |
| --- | --- | --- | --- | --- | --- | --- | --- |
| _PlayStation 1 VAB Soundbank_ | .vab, .vh/.vb, .vabp | PSX | 1 Level w/ reg | Yes | Mostly | No | Yes |
| Nitro Composer Soundbank | .sbnk | NTR, TWL | Tree | Yes | Mostly | No | Yes |
| Procyon Soundbank/Wave Archive | .swd | NTR | 1 Level w/reg | Yes | Mostly | No | Yes |
| _Binary Revolution Soundbank_ | .brbnk, .rbnk | RVL | Tree | Yes | Mostly | No | Yes |
