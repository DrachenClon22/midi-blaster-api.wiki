# General
## MIDIPlayer
MIDIPlayer uses to play music files to player.<br>

***

**Static methods:**<br>
```
void init(JavaPlugin plugin) - uses to init player functionality of API

JavaPlugin plugin - core plugin that uses API
```
Note: method uses only once in onEnable() method of your plugin<br>

**Non static methods:**
```
void Play(MIDIFile file, Player player) - uses to play MIDI files to player
Overloads:
void Play(MIDIFile, Player[] players)

MIDIFile file - file that will be played
Player/Player[] player - player(s) that music will be playing for
```
```
.Stop() - uses to stop MIDI player
```
## MIDIFile
Decoded and sorted .mdi file in ready-to-use format for API<br>
<br>
Note: this MIDI file should contain notes in sorted position relative to position in MIDI file.<br>

***

**Constructor:**
```
MIDIFile(int size, MIDINote[] notes)
Overloads:
MIDIFile(MIDINote[] notes) - amount of notes calculates automatically

int size - amount of notes in file
MIDINote[] notes - decoded MIDI notes from .mdi
```
**Non-static methods:**
```
int GetSize()

Returns amount of notes in file
```
```
MIDINote[] GetNotes()

Returns notes from file
```
## RawMIDIFile
Just decoded .mdi file in raw format, not ready to use in API<br>

***

**Constructor:**
```
MIDIFile(MIDINote[] notes)

MIDINote[] notes - raw MIDI notes from .mdi
```
**Non-static methods:**
```
MIDINote[] GetRawNotes()

Returns raw MIDI notes
```
## MIDIInstrument
## MIDIChannel