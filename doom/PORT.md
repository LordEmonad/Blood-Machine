# DOOM on the BM-32 · Blood edition

Launch **Play DOOM.exe** from the extracted project, or press **F9** in Blood Machine. Keep the `doom` directory beside BloodMachine.exe. The monitor displays the guest's 320 × 200 framebuffer and its live palette. The eight brass drums show the low byte of the actual bullet counter. Press **F2**, click a drum, press **Space** to resume, then tap **F** and watch the game spend a round.

## Source and provenance

The engine in [guest/](guest/) is a Blood translation of the single-player Linux DOOM 1.10 port. The starting point was the id Software source archive supplied for this project. The one-time conversion used an intermediate representation of that code to translate functions, control flow, initial data and callback references. Most translated functions retain low-level address arithmetic and numbered control-flow sections. The editable Blood files are now the build inputs. Rebuilding requires no original engine sources, translator, C object files or native game library.

| What to inspect | Blood source |
| --- | --- |
| Main loop, keyboard commands, 16.16 arithmetic | [doom.blood](guest/doom.blood) |
| Tick scheduling and actor lifetime | [p_tick.blood](guest/p_tick.blood) |
| Enemy decisions and movement | [p_enemy.blood](guest/p_enemy.blood), [p_mobj.blood](guest/p_mobj.blood) |
| Collision, weapons, damage and pickups | [p_map.blood](guest/p_map.blood), [p_pspr.blood](guest/p_pspr.blood), [p_inter.blood](guest/p_inter.blood) |
| Level loading and triggers | [p_setup.blood](guest/p_setup.blood), [p_specials.blood](guest/p_specials.blood) |
| BSP traversal, walls, planes and sprites | [r_bsp.blood](guest/r_bsp.blood), [r_segs.blood](guest/r_segs.blood), [r_plane.blood](guest/r_plane.blood), [r_things.blood](guest/r_things.blood) |
| Menus, HUD, map, intermission and ending | [m_menu.blood](guest/m_menu.blood), [st_stuff.blood](guest/st_stuff.blood), [am_map.blood](guest/am_map.blood), [wi_stuff.blood](guest/wi_stuff.blood), [f_finale.blood](guest/f_finale.blood) |
| Platform, WAD cache, heap, strings and formatting | [bm32.blood](guest/bm32.blood), [z_zone.blood](guest/z_zone.blood), [runtime.blood](guest/runtime.blood) |
| Callback dispatch, global addresses and initial data | [actions.blood](guest/actions.blood), [addresses.blood](guest/addresses.blood), [initial.blood](guest/initial.blood) |
| CPU, 16 MiB RAM and devices | [rv.blood](../source/rv.blood), [doom.blood](../source/doom.blood) |
| Sound names, sample mixer and device output | [effect_names.blood](../source/effect_names.blood), [mix.blood](../source/mix.blood), [sound.blood](../source/sound.blood) |
| CRT and palette | [monitor.blood](../source/monitor.blood) |

The `d_` functions operate on the guest's 32-bit address space. The `g_` constants name data addresses. The `id_d_` constants identify actions that the Blood dispatcher invokes. For example, the thinker list stores an action ID for each active object. The player, monster and moving-sector routines share the same memory the machine inspector displays. Initial data includes text, animation states and fixed-point trigonometric tables. The only external service declared by the DOOM guest is the BM-32 device call. Loads and stores use Blood pointer operations in the guest address space.

## Build boundary

[The builder](../build/cartridges.blood) requests 32-bit LLVM intermediate representation from Blood 0.0.22. It removes the frontend target metadata and makes the guest entry visible to the linker. Clang selects RV32IM. LLD places the entry point first and resolves the device addresses. The builder checks the ELF target and start address, then exports a flat cartridge. No C game source, startup object or external game DLL is used.

The Windows application uses Win32 and OpenGL. Blood expressions define the hall lighting and CRT effects. [The shader backend](../source/shader.blood) emits GLSL 1.20 for the driver.

See [the build instructions](../README.md#rebuild-and-verify). The resulting `doom/DOOM.rv32` is a flat RISC-V executable. It starts at 0x10000. Static data starts at 0x180000. The purgeable zone spans 0x300000 through 0xCFFFFF. The temporary arena and CPU stack share the next two MiB. VRAM starts at 0xF00000.

## Verification

Place the original shareware version 1.9 DOOM1.WAD in the working directory as the only IWAD. Run `.\BloodMachine.exe --episode-test` for the replay or use the builder’s `--episode` option to make the build fail if any map differs. [episode.blood](../source/episode.blood) applies the same inputs for 160 frames on each of E1M1 through E1M9. The test checks the level number and an Adler-32 checksum of every frame's pixel indices, palette and 32 bytes of game status. Reference values were recorded with the earlier hybrid build. The test runs 1,440 frames in total. It does not play the levels to completion.

The separate `--doom-test` check exercises movement, turning, firing, the automap and game menu with the installed IWAD. Create `.work` first for its screenshots. The `--fixture` test forces the original five-target test range and also verifies a click on the mechanical bullet counter. The range is packaged as game data in Range.bmwad.

## Signals and device calls

The keyboard lives at 0xF0FA00, the palette at 0xF14000 and the signal page at 0xF19000. The validated lump directory starts at 0xF20000.

| Signal byte offset | Meaning |
| --- | --- |
| 0, 4, 8 | Lump count, game mode, test range flag |
| 12, 16 | Game state, player health |
| 20, 24, 28 | Player X, Y and facing angle |
| 32, 36, 40, 44 | Menu active, bullets, targets destroyed, automap active |
| 48 | Address of the live bullet counter |
| 52 | Initial map request for episode replay, default zero |
| 56, 60, 64 | Current map, episode and level time |

Calls 0 through 3 present frames, copy memory, fill memory and read the data bank. DOOM also uses 16 and 17 for high-detail columns and spans, 18 for WAD name lookup, 19 for sound effects, 21 for engine errors and 22 for close. The host implementations are in Blood. A normal game tick targets 35 Hz and the host schedules rendering separately.

### Sound effects

For service 19 the guest puts an effect ID from 1 to 108 in `a0`. The host queues up to 16 requests at a time. With a player-supplied IWAD the mixer looks up the corresponding `DS*` sample, checks its length and sample rate, then mixes it into the 48 kHz stereo output. The test range uses original effects from `assets/press.pcm`. **F7** toggles audio.

Run `.\BloodMachine.exe --sound-test` to check the sound bank, in-game requests and mixed output. This check submits muted device buffers and inspects the audio data in memory. To check speaker output, open the range and fire with **F**.

## Scope and licensing

Use an original DOOM.WAD, DOOM1.WAD or DOOM2.WAD in the project folder. The loader checks those names in order, followed by the same names in the doom subfolder. With no external IWAD, it starts the test range. The port supports single-player games with sound effects. Music, multiplayer, save files, demo playback, Linux configuration and extra patch WADs are disabled. Only the shareware episode and the range have been tested with actual game data.

DOOM engine copyright 1993–1996 id Software, Inc. The translated source and BM-32 adaptations are supplied under the included [GNU General Public License version 2](LICENSE.TXT). The Blood translation was made on 2026-12-24. The distribution excludes DOOM IWADs and their audio samples.
