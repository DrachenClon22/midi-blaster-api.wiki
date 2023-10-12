# MIDI Blaster API documentation
This wiki shows basic API interaction and examples of usage
## TL;DR
Use code below to play music:<br>
```
MIDIPlayer.init(_plugin);

MIDIPlayer player = new MIDIPlayer();
MIDIFile file = MIDIDecoder.Decode("path to midi file here");
player.Play(file, target player);
```
## Getting Started
### Initializing
To start using API, first thing you need to do is to init core class of API, this should be done once and before any API interactions.<br>
It is recommended using init in onEnable method of your plugin<br>
`MIDIPlayer.init(JavaPlugin)`<br>
<br>
Note: all active players stops when onDisable method fires, so no needs to do this manually.
### Creating MIDIPlayer instance
To play music, obviously you need a player for that, be sure to contain instance of created player in a variable to have ability to stop it when you want it to.
`MIDIPlayer player = new MIDIPlayer()`
### Decoding file
MIDIPlayer only can handle MIDIFile type of variable, so to decode your .mid file into MIDIPlayer MIDI file, convert it with MIDIDecoder class, that has static method .Decode(String)<br>
`MIDIDecoder.Decode(String path)`<br>
Method returns ready-to-use MIDIFile that can be next handeled to instance of created MIDIPlayer
### Playing music
One last thing to do is to use player.Play(MIDIFile, Player) method to play music to player or players.<br>
This method have overloaded versions:
* `MIDIPlayer.Play(MIDIFile, Player)` - plays file only to one specific player;
* `MIDIPlayer.Play(MIDIFile, Player[])` - plays file to array of people.
After using .Play(MIDIFile, Player) method, music will play automatically to chosen player(s).