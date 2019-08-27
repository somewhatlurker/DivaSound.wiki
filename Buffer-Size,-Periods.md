**Note: The ASIO backend does not use these settings. See [ASIO Config](https://github.com/somewhatlurker/DivaSound/wiki/ASIO-Config) for details.**

### Buffer size
Buffer size is the amount of audio that Windows (or audio hardware) should temporarily store for processing before outputting it. It relates to latency, but isn't exactly the same.

WASAPI actually provides a different buffer size than specified in many cases (one that better suits your hardware may be chosen). You can check the actual buffer size by enabling debug_component.  

Larger buffers should help to avoid stutters or desyncs if they occur, but will negatively impact gameplay. The default 10ms is a good starting point.

### Periods
The output buffer can actually be filled with data several times per repetition. Using more periods may improve stability somewhat, but it may increase latency too.

Setting it below 2 isn't recommended, and increasing it probably isn't necessary.