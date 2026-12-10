# CSGO_SIMPLE_EXTERNAL

An old (2020) learning project: a small Windows console program that reads and writes the memory of a running Counter-Strike: Global Offensive process from the outside, using the Win32 `ReadProcessMemory` and `WriteProcessMemory` calls. It was written to learn how external process memory access works.

It is kept for historical and educational interest only. CS:GO has since been replaced by Counter-Strike 2 and the hard-coded offsets are from 2020, so the program does not work against anything current. It is not maintained. See also [CSGO_SIMPLE_INTERNAL](https://github.com/mcrrobinson/CSGO_SIMPLE_INTERNAL), the later in-process version.

## What the code does

All of the logic is in `src/main.cpp` (about 150 lines):

1. Finds the game window by title and gets its process ID.
2. Walks the process's module list with `CreateToolhelp32Snapshot` to find the base addresses of `client_panorama.dll` and `engine.dll`.
3. Opens the process and runs a polling loop until End is pressed.
4. While the Delete toggle is on, walks the first 32 entity slots, skips dead or dormant entities, and writes a glow colour for each player into the game's glow object manager: green for team-mates, red for the other team.
5. While the Home toggle is on, writes zero to the local player's flash duration.

Small templated helpers (`read_memory_glow<T>`, `write_memory_glow<T>`) wrap the two Win32 calls.

## Layout

| Path | Contents |
| --- | --- |
| `src/main.cpp` | The program |
| `src/setting_off.h` | Table of netvar and signature offsets for a 2020 game build |
| `src/main.exe` | A binary committed at the time; provenance not verified |

## Building

There are no build files in the repository. The source needs a Windows C++ compiler and must be built as 32-bit, since the game was a 32-bit process and pointers are read with the program's own pointer size. It includes `d3dx9.h` from the legacy DirectX SDK (June 2010), although nothing from that header is used. Building it has not been tested recently.

## Status and limitations

- The offsets in `setting_off.h` and the `client_panorama.dll` module name match a 2020 game build only.
- `GetModuleBaseAddress` returns nothing if the module is not found, and there is no error handling if the game is not running.
- The polling loop has no sleep, so it uses a full CPU core.

## Licence

MIT, see `LICENSE`.
