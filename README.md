# Slight Mechanical Destruction (Yamagi Quake II Fork)

[![Windows MinGW-w64 Build](https://github.com/eremitecurmudgeon/slightmechanicaldestruction/actions/workflows/windows-mingw.yml/badge.svg)](https://github.com/eremitecurmudgeon/slightmechanicaldestruction/actions/workflows/windows-mingw.yml)
[![Linux Build](https://github.com/eremitecurmudgeon/slightmechanicaldestruction/actions/workflows/linux-build.yml/badge.svg)](https://github.com/eremitecurmudgeon/slightmechanicaldestruction/actions/workflows/linux-build.yml)
[![macOS Build](https://github.com/eremitecurmudgeon/slightmechanicaldestruction/actions/workflows/macos-build.yml/badge.svg)](https://github.com/eremitecurmudgeon/slightmechanicaldestruction/actions/workflows/macos-build.yml)

Community fork of Slight Mechanical Destruction (SMD) for Yamagi Quake II,
maintained by **Eremite Curmudgeon**.

## Summary of Fork Updates

- Linked Linux builds with `-Wl,-Bsymbolic` and renamed `clone()` to
  `target_clone()` to prevent symbol collisions with libc `clone(2)`.
- Replaced deprecated `gl_clear` / `lazarus_gl_clear` cvars with `r_clear` /
  `lazarus_r_clear` and stopped server code from overwriting client `cl_gun`.
- Fixed NULL-pointer, operator-precedence, array-bounds, and inventory-loop
  bugs across `src/g_monster.c`, `src/g_tracktrain.c`, `src/m_infantry.c`,
  `src/g_target.c`, `src/p_client.c`, and `src/p_hud.c`.
- Added random baseq2 music track fallback (`2-11`) when map or `target_cd`
  track values are unset, and replaced unsafe path formatting with `snprintf()`.
- Consolidated legacy release notes into `CHANGELOG`.

## Build

```sh
make clean && make
```

## Credits

- **id Software** (including John Sheley, 1998-08-15) - Quake II game source
- **ZOID** and **PGM** - CTF and Ground Zero code inherited via Lazarus
- **David Hyde** (`DWH`) - Lazarus 2.1 source (`2001-09-22`)
- **FireLight Multimedia** (`1999-2001`) - `src/fmod.h` header
- **mr. ed** - mappack model code adapted for Tremor by David Hyde
- **psychospaz** - reflection code (`src/g_main.c`, `src/g_reflect.c`)
- **Musashi** (`CW`, `CSW`) - SMD gameplay, monster, and entity modifications
- **Knightmare** - savegame and FMOD compatibility updates
- **Alan "Alkaline" Cofer** - Yamagi Quake II port (Releases 1 and 2)
- **Yamagi Quake II contributors** (`thinkbyte1024`, `Dremor8484`, winbuild)
- **Eremite Curmudgeon** (`EC`, 2026-12-20) - Linux/64-bit and GCC 15 fixes
