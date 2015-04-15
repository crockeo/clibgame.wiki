### Documentation For `clibgame/delta.hpp`

`long clibgame::getCurrentTime()`: Returns the time since the last epoch.

`void delayThread(float)`: Delays the current thread by however many seconds as expressed as a float. For instance, if would you like to delay for a whole second, you would call it as `clibgame::delayThread(0.5f)`, or for a fullsecond: `clibgame::delayThread(1.f)`.

#### Delta

`clibgame::Delta::Delta()`: Constructing a new delta, setting the last and current time to `clibgame::getCurrentTime()`.

`float clibgame::Delta::since()`: Returns the amount of time since the last call to `clibgame::Delta::since()` has been made.