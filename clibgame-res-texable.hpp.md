### Documentation For `clibgame/res/texable.hpp`

#### Texable

The Texable class (more of an interface) is meant to provide an API for which one can write generic rendering functionality upon. It should have all of the necessary information for the direct rendering of a texture-based datatype.

A number of classes implement this, `clibgame::Texture` - a simple texture, `clibgame::TexSheet` - a sheet of textures, and `clibgame::Animation` - a set of textures (stored in a TexSheet) that are iterated through at a given rate.

`virtual GLuint getTextureID() const`: Getting the texture ID for this texable. It should represent the ID of a texture generated from `glGenTextures`.

`virtual std::vector<GLfloat> getTextureCoords() const`: Returning the current set of texture coordinates. Often used for passing them into shaders.