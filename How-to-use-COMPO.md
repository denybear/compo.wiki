# Keypad is used to access COMPO functions
Keypad layout is as below:
![](https://github.com/denybear/compo/blob/main/pictures/Picture6.png)

In color, this is something like:
![](https://github.com/denybear/compo/blob/main/pictures/Picture7.png)


## Functions description
* Shift: switch between functions for a single key
* Load: load a song
* Instr: change instrument for a track
* Save: save current song
* Add bar: add a bar at cursor location
* Delete bar: delete the bar at cursor location
* Transpose -: transpose track down 1/2 tone
* Transpose +: transpose track up 1/2 tone
* Tap tempo: press twice to set a new tempo to song, according to time between keypress
* Tempo -: decrease current tempo of 10%
* Tempo +: increase current tempo of 10%
* (shift) Tempo reset: set tempo back to its original value (used to reset tempo -/+)
* Metronome: metronome on/off
* Copy
* Cut
* Fixed velocity: set velocity of all notes to 64 (ie. mid-velocity)
* (shift) Quantify: change quantifying value from (EIGHTH, SIXTEENTH, THIRTY-SECOND, FREE-TIMING, QUARTER)
* Paste: erase bars before pasting new bars
* (shift) Paste with overdub: do not erase bars; perform overdub when pasting new bars
* Color: apply new pad color to selected bars (useful to isolate chorus from verse)
* Rec: record song on/off; cursor changes to red (rec on), back to green (rec off). Record only works when song is playing
* Play: play song, starting at the cursor location

# MIDI control surface is used as main UI
![](https://github.com/denybear/compo/blob/main/pictures/Picture4.png)
* Track selection is the top row: press button to select track; press again to mute track; press again to solo the track; press again to go back to normal.
* Page selection is the right column: press to select a "page" of 64 bars, per track. Song is 8 tracks, then 8 pages * 64 bars per page = 512 bars per track.
* Bar selection is the main pad: cursor is green is normal mode (REC off), red when REC is enabled. Pressing any pad will position the cursor to that bar. Pressing and holding allows to select multiple bars, for copy/cut/paste functions.


# MIDI control surface is used to select songs in case of load/save

# MIDI control surface is used to select songs in case of instrument selection for a track



