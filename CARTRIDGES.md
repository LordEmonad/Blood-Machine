# BM-32 cartridge interface

Use the [BM-8 workshop](README.md#workshop-and-terminal) for the programs you type with **F4**. It saves assembly in `.bm8src` files. The binary ROM inspector saves a `.bm8` file. Both formats belong to the BM-8. The BM-32 has a separate loader for compiled RISC-V code.

The optional **Cartridge** entry runs a little-endian, flat RV32IM binary named `Cartridge.rv32` from the app's working directory. Place the file there before launch. A raw binary has no ELF or DOS header. Link the entry at 0x00010000. The stack pointer starts at 0x00EFFFF0 and other general registers start at zero. Maximum image size is 0xDF0000 bytes. An optional file named `Cartridge.dat` provides a read-only data bank.

The machine implements the integer and multiply/divide instructions used here. It does not implement compressed instructions, floating-point instructions, privileged mode or OS calls. Instructions are 4-byte aligned. The RAM array occupies 0x00000000 through 0x00FFFFFF. A slice executes up to 250,000 instructions or stops on a present call or trap. One CPU step executes exactly one instruction, including any device action it requests.

## Memory map

| Address | Contents |
| --- | --- |
| 0x00010000 | Cartridge entry point and image |
| 0x00F00000 | Video RAM, one palette index per pixel, 320 × 200, top left first |
| 0x00F0FA00 | Input bit mask, 32 bits. Bits 0–6 are left, right, up, down, F, C, X |
| 0x00F0FA04 | Program ID, 0 Vault Run, 1 Bit Catch, 2 Reactor, 3 Afterglow, 5 DOOM, 6 Cartridge, 7 Nova, 8 Coil |
| 0x00F0FA08 | Conventional guest frame counter connected to the drum display |
| 0x00F0FA40 | Number of 32-bit command words. Set to zero for direct framebuffer use |
| 0x00F0FA44 | Optional buffer of up to 4,096 command words |
| 0x00F18000 | Simulation time in milliseconds, updated at the start of a slice |
| 0x00F18004 | Size in bytes of the optional data bank |

## Device calls

Set a7, then execute ECALL. Call 0 submits graphics commands and yields until the next guest update. The host clears the command count after presenting. Calls 1 and 2 implement memory move and fill with destination in a0, source address or fill byte in a1 and length in a2. Call 3 copies up to 1 MiB from the data bank. Set a0 to the RAM destination, a1 to the file offset and a2 to the length. It returns the byte count in a0 or zero if out of range.

Each drawing command uses two 32-bit words. The first contains x in bits 0–15 and y in 16–31. The second contains width in 0–11, height in 12–23 and color in 24–31. A width of zero draws a 5 × 7 glyph, with its ASCII code in bits 12–19 and scale in 20–23. The palette uses the upper nibble for hue and the lower nibble for intensity. Banks 0–5 are white, mint, amber, red, ice and violet.

A trap stops the guest. Codes 1–7 mean bad instruction address, invalid data address, unsupported instruction, unsupported ECALL, invalid cartridge, breakpoint and invalid command count.

## DOOM device

The separate DOOM slot loads `doom/DOOM.rv32`. It has a budget of 2,300,000 instructions per slice, a default clock of 35 game ticks per second, an indexed framebuffer and a 256-entry RGB palette. [Port notes](doom/PORT.md) cover the extra device calls and signal page. External cartridges retain the standard device interface above.

## How the bundled cartridges are built

See [the arcade entry](cartridges/game.blood), [Vault Run](cartridges/vault.blood) and [Nova and Coil](cartridges/extra.blood) for examples of the shared memory layout.

The [Blood builder](build/cartridges.blood) retargets compiler output to RV32IM with Clang and LLD. It embeds the resulting image in `source/rom.blood`. The arcade entry receives the board address in a0. The built-in cartridges use four device addresses. A call to 0xFF0000 passes the service number in a0 and arguments in a1 through a7. Addresses 0xFF0004 and 0xFF0008 provide memory copy and fill. A call to 0xFF000C signals a runtime check failure. Normal returns use ra. The [interpreter](source/rv.blood) implements these calls in Blood. External programs still use ECALL and retain ordinary RAM at those addresses.

The program counter starts at 0x10000, so the following four words form a minimal test. In little-endian byte order they load the framebuffer address, select mint, write one pixel and present.

```
B7 02 F0 00   13 03 F0 01   23 80 62 00   73 00 00 00
```

This test submits one frame. Append `6F 00 00 00` for an idle loop if you continue execution. The guest tests in [source/rv.blood](source/rv.blood) step through the four instructions and check the stored byte and frame count.
