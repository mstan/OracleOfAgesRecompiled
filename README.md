# The Legend of Zelda: Oracle of Ages

Build the original cartridge through the pinned shared GBCLLR engine. Game identity and artwork are kept in this repository; runtime services and build orchestration come from the engine.

## Build from source

Clone with submodules, or run `git submodule update --init --recursive` in an existing checkout. The engine gitlink and `games.json` record the same revision.

Use CMake 3.24+, Ninja, Python 3.11+ and a supported GCC/Clang desktop toolchain with SDL2/OpenGL. Supply the original game image to the shared build entry point:

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGAME=ages -DGBCLLR_ROM="/path/to/owned/game.rom"
cmake --build build --parallel 2
```

Use the generated `Play.cmd` on Windows or `Play.sh` on Linux. The launcher provides image selection, input/audio settings and Mods. Native saves and settings belong to the per-cartridge player profile; build-specific execution snapshots are disposable.

| Variant | Model | Original image SHA256 |
| --- | --- | --- |
| `ages` | CGB | `0b56b78a9e45452e98c33edd111234931f1e034dc097f6f23082eb8db6055474` |
