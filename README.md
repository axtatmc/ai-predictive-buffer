Doesn't matter if Click Between Frames is on.

## Build (GD 2.2091 / Geode v6.0.0)
`geode sdk install` + `geode sdk update` (needs v6.0.0), then `geode build` (Windows, MSVC/clang-cl).
Or push to GitHub: the included workflow builds a `.geode` for you.

F6 cycle: 2/2 -> 4/4 -> 8/8 -> 16/8 -> 24 -> 32 -> 48 -> 54 -> 60 -> OFF (ticks; 4 ticks = 1 frame @ 60fps).
