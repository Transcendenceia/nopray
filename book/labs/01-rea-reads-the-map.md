# Lab 1 · A reverse engineer reads the map

> NOPRAY and reverse engineering run in opposite directions. One writes bytes and keeps their
> explanation. The other recovers an explanation from bytes that lost theirs. Give the
> reverse engineer bytes whose explanation we know, and we can score what it recovers.

## Question

What does a reverse-engineering tool that never saw `nopray.toml` recover from NOPRAY
binaries? What does it miss, and where does it go wrong? The answers decide how it helps this
method in two places:

- before a port, as the first draft of a map (chapter 5);
- after authoring, as an independent decoder (chapter 9).

## Setup

| | |
|---|---|
| Reverse engineer | [REA](https://github.com/morluto/rea) 6.8.0 (`rea-agents`), deep provider Ghidra 12.1.4 (`ghidra_12.1.4_PUBLIC_20260921.zip`, SHA-256 `ddac49f9…87d2d4db` checked against the GitHub release), OpenJDK 21.0.13 |
| Host | Debian 13 x86-64 |
| Targets | `build/` outputs of the examples below, copied unchanged into a scratch directory |
| Ground truth | each example's `nopray.toml` and `slots/`; each digest below equals the `sha256` in its `build/manifest.lock.json` |

| Binary | SHA-256 | Map |
|---|---|---|
| `nopray-doom` (32 KiB, x86-64 Linux ELF64) | `77aa83aa…776c156e` | 16 code slots, 6 interior `entry = true` labels, 15 contracts, 57 state fields |
| `nopray-qwen-tts.elf` (32 KiB, ELF32 Multiboot → 64-bit) | `014256c3…6fecf319` | 9 code slots, one `bits = 32`; 37 entries |
| `hello-aarch64` (384 B) | `83ad7aad…a6f8bdf9` | 1 code slot |
| `hello-riscv64` (384 B) | `c4eb6cd1…ec9444bd` | 1 code slot |

## Method

```bash
export GHIDRA_INSTALL_DIR=/path/to/ghidra_12.1.4_PUBLIC
rea decompile-all "$PWD/nopray-doom" --output "$PWD/out" --provider ghidra --format json
rea instructions "$PWD/nopray-doom" 0x402000 --provider ghidra --format json   # per function
```

Scoring rules (exact, so anyone can recompute them from `out/decompile-index.json`):

- **Entry**: a slot start, or a label with `entry = true`. A recovered function counts as
  found when its address equals an entry.
- **Exact body**: one contiguous range from the entry to the last byte before the next entry
  (or the slot end), excluding trailing NOP padding.
- **Instruction agreement**: same instruction start addresses as the slot listing that
  `nopray annotate` regenerates, and the same mnemonic up to aliases (`jz` = `je`).

## Results

### Functions

| Binary | Entries | Found | Exact bodies | Starts at no entry | Notes |
|---|---|---|---|---|---|
| DOOM | 22 | 21 | 20 | 0 | `exit_clean` absorbed into `start` |
| Qwen | 37 | 33 | 16 | 9 | 64-bit code decoded as 32-bit; 14 of 41 functions end at a bad instruction; `boot64` absorbed into `boot32` |
| hello-aarch64 | 1 | 1 | — | 0 | Decoding runs past the exit `svc` through the padding into the string |
| hello-riscv64 | 1 | — | — | — | Refused: REA's Ghidra RISC-V lane requires the double-float ABI flag in `e_flags` |

### Instructions (DOOM)

`rea instructions` was run on each of the 21 recovered functions and compared with the slot
listings of the 16 code slots.

| | Count |
|---|---|
| Instructions in NOPRAY's listing (code slots, padding included) | 2,844 |
| Instructions in Ghidra's 21 functions | 2,612 |
| Same start address in both | 2,595 |
| Same mnemonic, among those | **2,595 / 2,595** (aliases and `rep` prefix spelling normalized) |
| Listed only by NOPRAY | 249, all `nop` padding between interior functions |
| Listed only by Ghidra | 17, all `nop` padding after `exit_clean`, inside the merged `start` |

Every non-padding instruction in DOOM's slot listing was decoded by an independent
implementation, Ghidra's SLEIGH spec rather than iced-x86, with the same length and the same
mnemonic. Operands were not compared, because the two print them differently.

### What never comes back

| Map content (DOOM) | In the map | Recovered |
|---|---|---|
| Routine names | 22 | 0 (`FUN_00401080` …) |
| Contracts (inputs, outputs, clobbers, calls) | 15 | 0; signatures guessed from System V |
| State fields behind the base register (`r15`) | 57 | 0 names; they appear as `unaff_R15 + 0x3c` |
| Instruction intents | one per authored line | 0 |
| Purpose of each slot | 18 | 0 |

## What it teaches

1. **The bytes carry the instructions; the map carries everything else** (chapter 1). A good
   reverse engineer recovers almost all of the control structure of a NOPRAY binary. It gets
   none of what an agent needs in order to change it safely.
2. **A decoder's mode is a guess** (chapter 5, Traps). Ghidra took 32-bit from the ELF32
   header. `slot.bits` is the reason NOPRAY decodes the same image correctly.
3. **Code that does not return merges functions** (chapter 5, Traps). Exit syscalls, `exit`
   tails and far jumps are invisible as boundaries to a generic decompiler.
4. **An independent decoder is evidence, and so is each disagreement** (chapter 9). If
   agreement is high, the listing is not an artefact of one decoder. Every disagreement had a
   cause found in the map.
5. **Tool profiles refuse targets** (the RISC-V case). A refusal is a recorded result, not a
   reason to change the binary.

## Limits

- **One provider and one version.** Hopper, IDA or a later Ghidra may recover more, or less.
- **Small hand-written binaries.** None of them was stripped of anything, because NOPRAY
  output never has symbols. Compiler output behaves differently.
- **Xtensa not covered.** REA 6.8.0 opens raw images only for 6502, x86, x86-64, ARM, ARM64
  and 68k. Ghidra 12.1.4 ships an Xtensa module, but its use on the AgujaESP slots is
  UNVERIFIED.

## Problems

1. ★ **Score calc.**
   - Run the method on `calc-x86_64-cachyos`.
   - Accept: the three tables filled in, and every difference explained by an entry in the map.
2. ★★ **Fix the mode.** Re-run Qwen with the 64-bit regions declared to the decoder (a raw
   image of each region opened as x86-64, or a provider option).
   - Accept: exact bodies rise, and the remaining differences are explained.
3. ★★★ **Draft a map from REA.** Take a small compiled program you did not write. Turn REA's
   inventory into a draft `nopray.toml` (route B, chapter 5), then import it.
   - Accept: `import` is byte-identical.
   - Accept: a list of what you had to correct by hand, and why.
