### Documentation For `clibgame/engineconfig.hpp`

#### EngineConfig

The `clibgame::EngineConfig` class lets a user of this library configure the engine when using `clibgame::startEngine`. It has a number of fields to configure different portions of the engine functionality:

* `std::string title` - This string will show up as the title of the window.
* `int width` - The horizontal resolution of the screen. If the fullscreen flag is set to false, the window borders may be larger, but the rendering space itself will be the specified width.
* `int height` - The vertical resolution of the screen. This functions similarly to the `width` flag.
* `bool fullscreen` - Whether or not GLFW should create a fullscreen window.
* `int ups` - The cap for updates per second on this app. If the update function is quick enough on a given machine to otherwise run more times per second than this number, it delays the thread.
* `int rps` - The cap for renders per second on this app. It functions similarly to the `ups` flag. Keep in mind that if set exactly to `60` it will not look completely smooth on 60fps screens. This is presumably because of rounding areas when attempting to measure delta time as a float.