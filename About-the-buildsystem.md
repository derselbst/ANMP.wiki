
This pages describes the way I planned to set up the cmake build system. Listed below are the cmake variables used throughout the project to handle finding and compiling against 3rd party libraries, grouped by 3 stages that decide whether to use a certain library, and whether the underlying feature can be used ultimately.

ANMP provides several features, that support additional audio formats or playback methods. The Features are usually named after the main library or program that provides this feature.

So let `<FEATURE>` be the name of the functionality provided by ANMP, e.g. ALSA, JACK, PORTAUDIO, VGMSTREAM, LAZYUSF, CUE, GME, etc.

And let `<LIBNAME>` be the name of some library a certain feature depends on, e.g. ALSA, JACK, PORTAUDIO, VGMSTREAM, LIBSAMPLERATE, LIBCUE, LAZYUSF, LIBGME, etc.



1. user options, deciding on the functionality being built

  * `ENABLE_<FEATURE>` : whether the user wants to turn off or turn on using a functionality provided by the given library or program (defaults to TRUE)

2. locating dependent libraries necessary to support <FEATURE>
  * `<LIBNAME>_LIBRARIES` : path(s) to libraries for <LIBNAME> itself and all its depending libraries
  * `<LIBNAME>_INCLUDE_DIRS` : path(s) to directories where to find include files for <LIBNAME>
  * `<LIBNAME>_DEFINITIONS`  : preprocessor definitions and compiler flags needed by <LIBNAME>
  * `<LIBNAME>_FOUND` : set to true if <LIBNAME>'s include dirs and libraries were found

3. have we found all libraries at that point so we can support <FEATURE>?
  * `USE_<FEATURE>` : 