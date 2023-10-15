# MIDIDecoder
Decoder class uses for decoding raw MIDI files (.mdi) to ready-to-use in API

***
**Static methods**
```
MIDIFile Decode(String path) throws InvalidMidiDataException, IOException - turns .mdi files into an instance of MIDIFile

String path - full path to .mdi file

Returns ready-to-use MIDIFile, all decoded and converted
```
```
MIDIChannel[] SeparateToChannels(MIDIFile file) - uses to separate MIDIFile into channels

MIDIFile file - initial MIDIFile to separate

Returns an array of MIDIChannels
```

# MIDIConverter
Converter class uses for converting something into ready-to-use format and RawMIDIFile to regular MIDIFile. Also uses for converting channels into MIDI instruments etc.

***

**Static methods**
```
MIDIInstrument ConvertChannel(int channel, int note) - converting channel into MIDI instrument

int channel - note channel
int note - note that will be playing

Returns instance of MIDIInstrument with right chosen Minecraft native instrument and proper octave adjustment value
```
```
Note FinalizeNote(int raw, int octave) - uses to apply to note all adjustment values

int raw - raw note, with no adjustments
int ictave - note adjustment, value from instrument

Returns adjusted and ready to play instance of Note
```
```
MIDIFile ConvertFromRaw(RawMIDIFile input) - uses to convert RawMIDIFile to regular MIDIFile

RawMIDIFile input - raw file that just decoded from .mdi

Returns ready-to-use MIDIFile with all conversions and adjustments applied
```