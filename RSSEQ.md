# What is RSSEQ?

The RSSEQ (**R**ide / **S**ideshow **Seq**uence) format consists of two different types of file: RSE, and RSS.  It is used in order to give rides and sideshows their appropriate functionality, and includes audio, animation, and ride functions.

# RSS
RSS is a source file that is used in order to define a ride's behaviour before it is compiled into an RSE file.  These files use assembly-styled syntax; for example:
```asm
; *** Gate Closes ***
.closed	TEST		VAR_STATUS
	BRANCH_Z	loop
	TRIGANIM	ANIM_Main	0	0
	WAIT		500
	EVENT		OBJ_SOUND_LOC_AMB	1	EVT_UI_GATECLOSENORMAL
	WAIT4ANIM
	COPY		VAR_STATUS	0
	BRANCH		loop
```

# RSE
RSE is a file that encompasses compiled bytecode, the contents of which are decided by the appropriate RSS file.  These files follow a simple layout:

## File Format
### Header
* 5 bytes: Magic number - "RSSEQ"
* 3 bytes: ???
* 24 bytes: Unknown
* 16 bytes: Padding - "Pad Pad Pad Pad"

### Body
* 4 bytes: Instruction count
* n bytes: Instructions
  * Always in little endian.
  * Every 4 bytes will either:
    * End in 0080 (Opcode)
    * End in 0010 (String)
    * Or, otherwise, be a literal.

### String / variable table
* 4 bytes: String length
* n bytes: Null-terminated string of characters