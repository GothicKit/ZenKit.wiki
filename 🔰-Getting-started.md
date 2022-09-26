To get started using _phoenix_, you will first need to add it to your project as a library. This page will show you two ways of doing that but there are a lot more ways you can use. This page will also give you a brief overview of _phoenix_ and provide a simple example. You can find a list of file types and information about loading them with _phoenix_ in the [[📖 File type reference|📖-file-type-reference]].

**Feel free to ask any questions you might have over in the [discussions section](https://github.com/lmichaelis/phoenix/discussions) of the GitHub repository. I am always happy to help!**

## Adding _phoenix_ to your project

_phoenix_ uses the [CMake](https://cmake.org/) build system which also is the easiest way of adding to your project. There are two main ways of doing that: add _phoenix_ as a [Git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) or let CMake load it at configuration time.

To add _phoenix_ as a Git submodule, simply create a directory in your project to house submodules (common names are `vendor`, `3rdparty` or `lib`) and run the following commands:

```sh
# either this, to use the development version of phoenix
git submodule add https://github.com/lmichaelis/phoenix.git path-to-submodule-directory/phoenix

# ... or this to use a phoenix release (recommended)
git submodule add -b v1.0 https://github.com/lmichaelis/phoenix.git path-to-submodule-directory/phoenix

# and additionally to fetch phoenix' submodules (required)
git submodule update --init --recursive path-to-submodule-directory/phoenix
```

After doing this, open your `CMakeLists.txt` file and add a line `add_subdirectory(path-to-submodule-directory/phoenix)` to it. You can now add `phoenix` to your `target_link_libraries(...)`. Make sure to also commit the new directory to your repository, otherwise it will only exist in your local file system.

To add _phoenix_ to your project without using Git submodules, add the following lines to your `CMakeLists.txt`.

```cmake
include(ExternalProject)
find_package(Git REQUIRED)

ExternalProject_Add(
    phoenix
    GIT_REPOSITORY https://github.com/lmichaelis/phoenix
    UPDATE_COMMAND ${GIT_EXECUTABLE} pull
    LOG_DOWNLOAD ON
)
```

You can also do this without using Git by using CMake's [FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html) interface. Just point it to the URL of the source download of the [release](https://github.com/lmichaelis/phoenix/releases) of _phoenix_ you'd like to use. After doing either of these, you can add _phoenix_ as a library by adding it to your `target_link_libraries(...)`.`

## A basic example

This is a basic example of how to use _phoenix_. It opens a [[📁 Virtual Disk File\|📁-Virtual-Disk-File-(.VDF)]] (`.VDF`) and read a single entry from it. It then parses that entry as a [[📁 Font\|📁-format-fnt]] and prints the name of the associated texture file to the terminal.

```cpp
#include <phoenix/vdfs.hh>  // required to load VDF files
#include <phoenix/font.hh>  // required to parse fonts

#include <iostream>

int main(int argc, const char** argv) {
    if (argc < 2) {
        std::cerr << "please provide a textures.vdf file to read from\n";
        return 1;
    }

    // Open the VDF file
    phoenix::vdf_file vdf = phoenix::vdf_file::open(argv[1]);

    // Find the font entry in the VDF
    const phoenix::vdf_entry* font_file = vdf.find_entry("font_default.fnt");

    // Make sure the entry actually exists
    if (font_file == nullptr) {
        std::cerr << "FONT_DEFAULT.FNT was not found in the VDF\n";
        return 2;
    }

    // Open the file and parse a font from it
    phoenix::buffer font_data = font_file->open();
    phoenix::font font = phoenix::font::parse(font_data);

    // Print out the associated texture name
    std::cout << "The associated texture for FONT_DEFAULT.FNT is \"" << font.name << "\"\n";

    return 0;
}
```

To run this, compile it while linking against `phoenix` and execute the resulting binary in a terminal giving it the path to the `Data/textures.vdf` file in any Gothic or Gothic II installation like this:

```sh
./a.out /path/to/gothic/Data/textures.VDF
```

The most important data structure in _phoenix_ is the `buffer`. It encapsulates raw bytes and is used to read other primitive types from files. Basically every public parsing API in _phoenix_ accepts a `buffer` as input. As you can see, in this case we get a buffer by `open()`-ing a VDF entry, but we can also obtain one by calling `buffer::mmap()`, `buffer::read()` or `buffer::of()`. The functionality of each is described in the C++ documentation strings.

More examples can be found in the [examples/](https://github.com/lmichaelis/phoenix/tree/main/examples) directory of the project.