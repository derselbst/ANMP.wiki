ANMP uses fluidsynth to synthesize MIDIs. Simply place a SF2 in the file of the directory that contains the MIDIs you want to play. If these are MIDIs from Rareware's N64 games, I suggest you apply the following settings to fluidsynth:

Reverb:
 * roomsize: 0.8
 * damping: 0.1
 * width: 0
 * level: 1.0

Also to get proper volume attenuation, I suggest you recompile fluidsynth by changing its constant [FLUID_ATTEN_POWER_FACTOR](https://github.com/FluidSynth/fluidsynth/blob/0edbe06621e8c9cc10837a754af14c645bf6ed60/fluidsynth/src/utils/fluid_conv.h#L36) to its previous value.