ANMP uses fluidsynth to synthesize MIDIs. Simply place a SF2 in the file of the directory that contains the MIDIs you want to play. If these are MIDIs from Rareware's N64 games, I suggest you apply the following settings to fluidsynth > 2.1.0:

Reverb:
 * roomsize: 0.65
 * damping: 0.0
 * width: 1
 * level: 1

Alternatively (may cause low frequency resonances in fluidsynth>2.1):
 * roomsize: 0.8
 * damping: 0.1
 * width: 0
 * level: 0.8

Alternatively:
 * roomsize: 0.7
 * damping: 0.1
 * width: 100
 * level: 0.3

