# MIDIPlayer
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
void Stop() - uses to stop MIDI player
```
# MIDIFile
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
# RawMIDIFile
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
# MIDIInstrument
Converted Minecraft analogue of MIDI instrument. Uses to adjust octaves and notes for current note<br>
<br>
Minecraft Note system has only 24 notes within range of F#0 to F#2, so if you try to add more than 2 octaves, the note will not be changed.
Octave has 12 notes, so adding 1 octave adds 12 notes, adding 2 octaves adds 24 notes and so on.<br>
<br>
Octave adjustment example:
|Start Note|Adjustment|Final Note|
|----------|----------|----------|
|0 (F#0)   |1         |12 (F#1)  |
|13 (G1)   |2         |13 (G1)   |

***
**Constructor:**
```
MIDIInstrument(Instrument instrument, int octave)

Instrument instrument - native Minecraft instrument to play sounds on
int octave - octave adjustment for current instrument
```
**Static methods:**
```
MIDIInstrument FromPercussion(int note) - return instrument for percussion, because it depends on note pitch

int note - current raw note that will be played

Returns MIDI percussion instrument
```
**Non-static methods:**
```
Instrument GetInstrument()

Returns current MIDI instrument
```
```
int GetOctave()

Returns octave adjustment value for current instrument
```
# MIDIChannel
Variety on MIDIFile that contains notes only for specific channel (0-16)

***

**Constructor:**
```
MIDIChannel(int channel, int size, MIDINote[] notes)

int channel - current channel
int size - amount of notes in channel
MIDINote[] notes - notes for current channel
```
**Non-static methods:**
```
int GetChannel()

Returns current channel
```
Other methods same as in MIDIFile
# MIDINote
Essential class for working with MIDI, contains all info about one note.
