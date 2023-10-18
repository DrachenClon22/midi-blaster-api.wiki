**MIDI Blaster API documentation**
# TL;DR
Use code below to play music:<br>
```java
MIDIPlayer.init(_plugin);

MIDIPlayer player = new MIDIPlayer();
MIDIFile file = MIDIDecoder.Decode("path to .mdi file here");
player.Play(file, target player);
```
# Getting Started
## Initializing
To start using API, first thing you need to do is to init core class of API, this should be done once and before any API interactions.<br>
It is recommended using init in onEnable method of your plugin<br>
```java
MIDIPlayer.init(JavaPlugin plugin)
```
Note: all active players stops when onDisable method fires, so no needs to do this manually.
## Creating MIDIPlayer instance
To play music, obviously you need a player for that, be sure to contain instance of created player in a variable to have ability to stop it when you want it to.
```java
MIDIPlayer player = new MIDIPlayer()
```
## Decoding file
MIDIPlayer only can handle MIDIFile type of variable, so to decode your .mid file into MIDIPlayer MIDI file, convert it with MIDIDecoder class, that has static method .Decode(String)<br>
```java
MIDIDecoder.Decode(String path)
```
Method returns ready-to-use MIDIFile that can be next handeled to instance of created MIDIPlayer
## Playing music
One last thing to do is to use player.Play(MIDIFile, Player) method to play music to player or players.<br>
To play file only to one specific player use:
```java
MIDIPlayer.Play(MIDIFile, Player)
```
This method has overloaded version for multiple players:
```java
MIDIPlayer.Play(MIDIFile, Player[])
```
After using .Play(MIDIFile, Player) method, music will play automatically to chosen player(s).
# Debug mode
It is available to enable or disable debug mode. If debug mode is active, when music playing to specific user and if user is
opped, all current playing notes and delays will be shown to player in chat.<br>
<br>
To enable or disable debug mode, use:
```java
MIDIBlasterAPICore.SetDebugMode(boolean newState)
```
