Fonts for use by the _ZenGin_ are saved in a custom format which maps sections of an image to each character of the alphabet. To that end, each font contains 256 glyphs which correspond to the characters of the [Windows-1252](https://en.wikipedia.org/wiki/Windows-1252) character encoding. For example, the glyph at index `0xE4` corresponds to the character `ä`.

## :page_with_curl: Overview

_phoenix'_ implementation of fonts lives in `include/phoenix/font.hh` and `source/font.cc`. Every font contains the name of the image containing the appearances of each glyph as well as a list of glyphs. Each glyph contains two coordinates which together form a rectangle around the glyph in the image. See [Dealing with glyphs](#Dealing-with-glyphs) for more details

### Loading a Font

Like most data structures in _phoenix_, fonts can be loaded using the `phoenix::font::parse()` function. It takes a `phoenix::buffer` as a parameter and loads the font from it.

<details open>
<summary>📎 Example</summary>

```cpp
#include <phoenix/font.hh>

int main(int, const char** argv) {
    auto font_buffer = phoenix::buffer::mmap("A.fnt");
    [[maybe_unused]] auto font = phoenix::font::parse(font_buffer);
    return 0;
}
```
</details>

### Dealing with glyphs

To render a font, first the font texture must be loaded. It 

<details open>
<summary>📎 Example</summary>

```cpp
#include <phoenix/font.hh>

int main(int, const char** argv) {
    auto font_buffer = phoenix::buffer::mmap("A.fnt");
    auto font = phoenix::font::parse(font_buffer)

    // The texture is loaded from some other location, probably the `Textures.vdf` file.
    auto font_texture = phoenix::texture::parse(phoenix::buffer::mmap(font.name));

    phoenix::glyph glyph0 = font.glyphs[0];

    // Each UV coordinate contains a value from 0 to 1 which is mapped to the actual with and height of the image
    int actual_top_x = glyph0.uv[0].x * font_texture.width();
    int actual_top_y = glyph0.uv[0].y * font_texture.height();

    int actual_bottom_x = glyph0.uv[1].x * font_texture.width();
    int actual_bottom_y = glyph0.uv[1].y * font_texture.height();
    
    return 0;
}
```
</details>
