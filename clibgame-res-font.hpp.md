### Documentation For `clibgame/res/font.hpp`

#### FontLib

The FontLib class is meant to provide a singleton instance to the `FT_Library` for FreeType.

`clibgame::FontLib::instance()`: Provides a singleton API to accessing an automatically created & destroyed `FT_Library`. It's provided in case a user requires FreeType functionality that's outside the Font class.

#### Font

The Font class is meant to be a convenient container for a `.ttf` font loaded from the file system.

`clibgame::Font::Font(std::string, int)`: This constructor takes a path to a `.ttf` as a string along with the font point.

`clibgame::Font::Font(const Font&)`: Copying this font into another font. Internals needn't be worried about. All should work normally.

`clibgame::Font::~Font()`: Destroying this font!

`float clibgame::Font::displayWidth(std::string) const`: This function takes in a string and returns the width of the string as it would appear on screen. The width is the number of pixels.

`float clibgame::Font::displayHeight(std::string) const`: This function is similar to `displayWidth` only it returns the height of a string.

`FT_Face clibgame::Font::getFontFace() const`: Returns the `FT_Face` object stored within this font. Used for rendering.

`int clibgame::Font::getPnt() const`: Returns the internally stored font point.

