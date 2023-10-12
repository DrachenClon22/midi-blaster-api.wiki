# Entities of API
## General
### MIDIPlayer
MIDIPlayer uses to play music files to player.<br>
<br>
**Static methods:**<br>
```
.init(JavaPlugin) - uses to init player functionality of API.

JavaPlugin - core plugin that uses API
```
Note: method uses only once in onEnable() method of your plugin<br>
<br>
**Non static methods:**
```
.Play(MIDIFile, Player) - uses to play MIDI files to player

Overloads:
.Play(MIDIFile, Player[])
```
```
.Stop() - uses to stop player
```
### MIDIFile