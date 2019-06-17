# What is BFMU?

The BFMU (Bullfrog Multibyte <-> Unicode) file format is used in order to convert the game's strings to their correct character encoding.
In each BFST file, the multi-byte encoding is used; in-game, Unicode encoding is used.  Therefore, there must be some way of converting from multi-byte to Unicode, and vice-versa: this is where BFMU comes in.

There are typically two BFMU files in each Theme Park World installation:
* MBtoUni.dat
* UnitoMB.dat

The contents of these may differ depending on the language that is being used and depending on which characters are required.
The offset of each of these characters is then specified within a BFST file, so that it can either be displayed in-game (MBtoUni.dat) or used in a save file (UnitoMB.dat).

# File Format

The file format itself is extremely simple:
* 4 bytes: Magic number - "BFMU".
* 2 bytes: Likely specifies the character encoding - 0x00 in MBtoUni.dat, 0x09 in UnitoMB.dat.
* 2 bytes: Character count.
* For each character:
  * 2 bytes - The character itself in either Unicode or multibyte form.