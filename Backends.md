Audio backends are different ways of interfacing with audio hardware that may provide different capabilities. If you want, you can try changing the DivaSound backend by editing `DivaSound.ini`.  
DivaSound currently supports four backends: WASAPI, DirectSound, WASAPI_Exclusive, and ASIO.

### WASAPI (Recommended)
The WASAPI option uses WASAPI in shared mode. This is the usual way to output audio on Windows.  
WASAPI usually provides acceptable latency (<30ms) and uses any audio processing Windows usually applies to programs (eg. effects, EQ). Because it uses shared mode, audio from other programs can be heard and recording is possible using this backend.

### DirectSound
DirectSound is an older way to output audio on Windows. It should only be used if WASAPI doesn't work.  
DirectSound has high latency (>40ms), but otherwise should behave similarly to WASAPI mode.

### WASAPI_Exclusive
The WASAPI_Exclusive option uses WASAPI in exclusive mode. This is a special low-latency output and may not work on all hardware.  
WASAPI_Exclusive usually provides low latency (<10ms), but it isn't affected by Windows audio processing. Because it uses exclusive mode, audio from other programs cannot be heard and recording may not be possible without a splitter and cable connecting from the output jack to an input.

### ASIO
ASIO is a protocol usually found on professional-level audio interfaces. It requires special driver support that most systems don't provide. If you aren't sure about this, don't use it.  
ASIO usually provides low latency (<10ms), but like WASAPI_Exclusive mode it isn't affected by Windows audio processing. ASIO can behave like either a shared or exclusive mode depending on your hardware, but even in shared modes recording may not be possible without a splitter and cable.

**Warning: ASIO mode may not exit properly. Different drivers may handle this differently. If using a recent unstable version of PD Loader, double-tapping escape to quit works best. With older versions of PD Loader, you should close the game from the debug console window for best results.** (Tested using ASIO4ALL)  
**Task manager should be able to close the game if nothing else is working.**