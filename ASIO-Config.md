ASIO support is still quite limited, but does work.

These settings aren't shown in the launcher UI, so you must edit DivaSound.ini to set them.

### Device
ASIO doesn't have a default device like regular audio, so the device id may have to be specified if you have multiple interfaces connected.

0=first device(...), -1=first available device -- others can be found by trial and error, or possibly from other applications.

### Show Config
If this is set to 1, the ASIO driver config window will open along with the game. You can use this to set the latency.
Once configured, you should disable this then restart the game (re-initialisation after launch isn't implemented).