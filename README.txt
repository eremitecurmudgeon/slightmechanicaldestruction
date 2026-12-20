Slight Mechanical Destruction (Yamagi Quake II Community Fork)
==============================================================

Fork maintainer: Eremite Curmudgeon (2026-12-20)
Target engine:   Yamagi Quake II (GAME_API_VERSION 3)

Overview
--------
Slight Mechanical Destruction (SMD) is a single-player Quake II campaign built
on the Lazarus 2.1 codebase and ported to Yamagi Quake II. This fork resolves
64-bit Linux crashes, dynamic linker symbol collisions, deprecated cvar writes,
unsafe path formatting, and GCC 14/15 compiler errors and warnings.

Build (Linux)
-------------
    make clean && make

Copy the compiled game.so into your Yamagi Quake II smd mod directory.
See CHANGELOG for the full revision history and preserved legacy release notes.

Credits and Source Attribution
------------------------------
- id Software (including John Sheley, 1998-08-15, src/q_shared.h)
  Original Quake II game codebase.
- ZOID (Dave Kirsch, src/g_weapon.c, src/q_shared.h) and PGM (src/g_ai.c,
  src/g_combat.c, src/g_func.c, src/g_spawn.c, src/m_gladiator.c, src/m_tank.c)
  CTF and Ground Zero code inherited through Lazarus.
- David Hyde (DWH, Lazarus 2.1, 2001-09-22)
  Lazarus mod framework and entity extensions.
- FireLight Multimedia (1999-2001, src/fmod.h)
  FMOD header definitions (disabled on non-Windows builds via DISABLE_FMOD).
- mr. ed (src/g_model.c)
  Mappack model code adapted for Tremor by David Hyde.
- psychospaz (src/g_main.c, src/g_reflect.c)
  Reflection code (https://telefragged.com).
- Musashi (//CW, //CSW tags; src/m_sentrybot.c and monster/entity changes)
  Slight Mechanical Destruction changes between Lazarus 2.105 and SMD.
- Knightmare
  Savegame integration, SetLazarusCrosshair(), and DISABLE_FMOD compatibility.
- Alan "Alkaline" Cofer (Makefile; imported 2017-10-31, commit 5dabb42)
  Yamagi Quake II Linux port (Releases 1 and 2).
- Yamagi Quake II contributors (including thinkbyte1024 and Dremor8484)
  Upstream repository maintenance and build system updates.
- Eremite Curmudgeon (//EC tags, 2026-12-20)
  Linux/64-bit fixes, -Wl,-Bsymbolic linkage, target_clone() rename, r_clear
  migration, cl_gun preservation, fallback music track selection, bounded path
  formatting, and consolidated CHANGELOG.
