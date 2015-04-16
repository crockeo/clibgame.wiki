### Documentation For `clibgame/engine.hpp`

In this header there's only one publicly exposed function:

```cpp
void clibgame::startEngine(clibgame::EngineConfig, clibgame::ECP&, std::string) throw(std::runtime_error)
```

This is the primary function to start the engine-portion of *clibgame*. You must provide a `clibgame::EngineConfig`, a reference to a `clibgame::ECP` (though here it's intended to be some classed deriving from `clibgame::ECP`), and a file path to an asset specification.

**todo** more