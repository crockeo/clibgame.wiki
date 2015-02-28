# clibgame Wiki


### Links

* [clibgame.hpp](http://github.com/crockeo/clibgame/wiki/clibgame.hpp) - The header that contains a reference to the rest of the project. One can import this and not worry which bits of the engine they can use.
  * [clibgame/delta.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-delta.hpp) - This keeps a bunch of functionality relating to time management.
  * [clibgame/ecp.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-ecp.hpp) - This header contains the set of functionality necessary for creating an entity component system. It's also critically important for using *clibgame* as an engine.
  * [clibgame/engine.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-engine.hpp) - The functionality to start the engine.
  * [clibgame/engineconfig.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-engineconfig.hpp) - A single class used for configuring the engine.
  * [clibgame/eventing.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-eventing.hpp) - A system to help implement global events between different locations in the game.
* [clibgame/res.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-res.hpp) - Similar to the `clibgame.hpp` header, this re-exports all of the code regarding resources.
    * [clibgame/res/animation.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-res-animation.hpp) **NEED TO IMPLEMENT THIS AND BELOW**
    * [clibgame/res/font.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-res-font.hpp)
    * [clibgame/res/shader.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-res-shader.hpp)
    * [clibgame/res/texable.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-res-texable.hpp)
    * [clibgame/res/texsheet.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-res-texsheet.hpp)
    * [clibgame/res/texture.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-res-texture.hpp)
  * [clibgame/timer.hpp](http://github.com/crockeo/clibgame/wiki/clibgame-timer.hpp)