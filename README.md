Doesn't matter if Click Between Frames is on.

## Build (GD 2.2091 / Geode v6.0.0)
`geode sdk install` + `geode sdk update` (needs v6.0.0), then `geode build` (Windows, MSVC/clang-cl).
Or push to GitHub: the included workflow builds a `.geode` for you.

F6 cycle: 2/2 -> 4/4 -> 8/8 -> 16/8 -> 24 -> 32 -> 48 -> 54 -> 60 -> OFF (ticks; 4 ticks = 1 frame @ 60fps).

Fully off (inputs pass straight through) in Ball, Spider, Swing, and near any orb or Ball/Spider/Swing portal.

F7 (in a level) opens/closes the live console window. It no longer opens at game launch. Close it with F7, not the X button.

F8 (in a level) hides/shows the built-in CPS label (top-left; size, opacity and position are in the mod settings). It counts only your real presses, not the buffer's simulated/re-fired clicks.
