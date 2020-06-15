Below is the list of known bugs or points where improvements are needed. Priority is highly variable.

# Backend General
Issues with the main part of the program.

## General
- Issues loading large files from ROM into preview (eg. main archive in NTR-CFIE-USA crashes program for some reason). 
- Path saving (for open/load/export whatever) flaky. JFileChooser is told to initiate at last saved path, but sometimes it doesn't.
- !HIGH PRIORITY! Changing over the file definition loading broke the file type detection entirely. Now won't load ANY definitions into maps.

## File Detection
- NARC detector is missing standard DS LZ compressed NARCs with the .bin extension (in NTR-BKIE-USA)

# GUI
Issues with the GUI or Swing. 

## General
- If a type-specific file preview fails, should default to hex preview.
- Open window should spawn higher up. I hate it going off the screen and hanging off the corner of the main form.
- Font size for top preview window makes it difficult to distinguish some numbers. Up it 1-2 pts.
- Textbox for renaming files or assigning titles or names needs to load with existing name in. Pain to retype just to change one letter.
- Tree re-collapsing every time it's modified is a pain in the ass. Make it reopen to where it was when it refreshes.

## Sequence Player
- Possible memory leakage on close. Perhaps not all components are being properly disposed of.
- Clicking buttons too fast can cause freezing and crashing. Should disable buttons while player is busy.
- Should spawn larger.
- It's just ugly, man.

## Preview Panels
- Soundbank keyboard should be weighted less on resize.
- Soundbank keyboard has serious lag between key down on GUI and playback of note.
- SF2 export buttons don't do anything for SWD files (possibly all banks)

# File Types
Bugs specific to reading, converting, or writing specific file types.

## Parsers
- Some SDAT files can't be read. Likely compression or internal indexing variation.
- NARCs with only the GMIF compressed not tested

## Conversion
- SWD -> SF2 outputs have weird pan values for some reason.
- SWD -> SF2 envelopes should be scaled to sound about the same with fixed SF2 shapes on export.
- SWD -> SF2 should encode oscillators as mods.

## View
- SDAT players are mounted to tree. These are not files, so perhaps shouldn't mount.

## Encryption
- Modcrypt routine is implemented but not fully tested. Having trouble correctly generating key.

# Seq Playback
Bugs specific to the music synthesizer. There are many.

## General
- The interpolator can't handle rapid pitch changes. Chokes, hangs, or outputs silence.
- The interpolator is still producing some buzzing for some shifts. Check sine, cosine, and log tables. Could also be algorithmic issue.
- All LPF variants output silence. Need dedicated testing and debugging.

## SSEQ
- Some pitch bend instructions, especially set before start of notes, are ignored. Test case: NTR-APHE-USA (KYOUKOKU)
- Issues with rapid notes getting eaten. Receiving double note-on warnings. Test case: NTR-APHE-USA (TENKUU_01), rapid high percussion near end is not playing.
- Volume balance issues. Some instruments sound far too loud (particularly bass), some far too quiet.
- Many instructions have not been implemented yet. Modulator and ADSR change instructions queued, others TBD.

## SMD
- Tempo changes seem to really mess up the pacing. Test case: NTR-YFTE-USA (TAKITSUBO) 
- Pan & Volume oscillators are not fully tested. Don't seem to be messing anything up.
- Pitch oscillators are unimplemented due to interpolator's rapid pitch change issues.
- LPF oscillators are unimplemented due to LPFs being non-functional.
- Envelopes are estimation.
- Modulation instructions are unimplemented.
- Many instructions remain unknown, and are thus ignored.
- Volume balance issues. Some instruments sound far too loud (particularly bass), some far too quiet.
- Bad tuning in some songs. Test case: NTR-YFTE-USA (ISONODOUKUTSU_01) 
- Tick counter hangs at some point in song for some songs. Test case: NTR-YFTE-USA (JIGENNOTO_01) 