*phoenix* supports parsing save-games created by Gothic and Gothic II as well. The API to do this is currently unstable and may change at any time. Every save-game stores relevant variables of the main script as well as a copy of every world the player has visited.

# 📃 Overview

*phoenix*' implementation of save-games lives in `include/phoenix/save_game.hh` and `source/save_game.cc`. The most important data structure here is `phoenix::unstable::save_game`. It represents an entire save-game including its metadata and visited worlds.

## Loading a save-game

Save-games can be loaded using the `save_game::parse` function. Its takes a `std::filesystem::path` to the directory containing the save-game. To be a valid save-game, this directory has to (at least) contain `SAVEINFO.SAV` and `SAVEDAT.SAV` which are parsed directly.

```cpp
#include <phoenix/save_game.hh>

int main(int, const char** argv) {
    [[maybe_unused]] auto sav = phoenix::unstable::save_game::parse("path/to/savegame1");
    return 0;
}
```

## Accessing script and metadata

The `save_game::metadata` field contains a `save_info` object which in turn contains metadata about the save, including its name, the version of Gothic it was created with and the world the player was in when the save was created.

The `save_game::script` fields contains a `script_state` object which contains the values of script variables, the pieces of information known to NPCs, the quest log, guild attitudes and the time of day which is the same as the time of day included in the `metadata` field.

The save-game's thumbnail is stored in the `save_game::thumbnail` member, should `THUMB.SAV` exist.

## Accessing saved world data

> ⚠️ The parsing logic for worlds does not currently work correctly with save-games! ⚠️

Using `save_game::open_world_save`, the data for a saved world can be obtained. It still has to be parsed using `phoenix::world::parse`.

```cpp
#include <phoenix/save_game.hh>

int main(int, const char** argv) {
    auto sav = phoenix::unstable::save_game::parse("path/to/savegame1");

    // Example: Get the saved world data for the world the player is currently in.
    [[maybe_unused]] phoenix::buffer current_world = sav.open_world_save(sav.current_world);

    // Example: Get the saved world data for any world
    [[maybe_unused]] [auto](phoenix::buffer) current_world = sav.open_world_save("NEWWORLD.ZEN");

    return 0;
}
```