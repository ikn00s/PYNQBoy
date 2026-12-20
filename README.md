# PYNQBoy: the original Game Boy chip, translated from its silicon to the PYNQ-Z2

🇪🇸 [Versión en castellano](README.es.md)

**PYNQBoy** recreates the original **Nintendo Game Boy** (DMG-01, 1989) in the programmable logic of the **TUL PYNQ-Z2** board (Zynq XC7Z020), following the architecture of the real hardware as closely as possible.

It is neither a software emulator nor a free hardware design «that behaves like» a Game Boy. The starting point is the **DMG-CPU B chip itself**, as reconstructed from photographs of its silicon by the community (Furrtek, msinger and others): its blocks, its buses, its internal signals and its clock phases. That circuit is **translated into synchronous, synthesisable SystemVerilog**, so that it can run in real time on an FPGA with the same cycle-by-cycle behaviour as the original chip.

The **B revision** is chosen because it is the one the community has reconstructed from the silicon. The original Game Boy went through several revisions of its chip (DMG-CPU, A, B, C and the resin-encapsulated «glop-top» version), which are not guaranteed to behave identically and use two different boot ROMs. PYNQBoy recreates exactly a DMG-CPU B: if a test shows behaviour specific to another revision, that is the reason.

Everything the Game Boy has is recreated as the Game Boy does it; only what the Game Boy does not have is added around it:

- **The console:** a DMG-CPU module with the **same pins as the real chip** (external bus, video bus, LCD signals, joypad lines and sound), and a **virtual board** around it with the WRAM, the VRAM and an emulated cartridge, connected through those pins with their original timing.
- **What the Game Boy does not have**, outside the console: adapters that turn the original LCD signals into **HDMI** and into an **LCD panel** connected to the board, the sound path to the **ADAU1761 codec**, and the **bare-metal ARM** of the Zynq (no operating system) as the system controller: it loads the game from the microSD card, initialises the peripherals and offers debugging on the real board.

> **Project status: just started.** The repository currently holds the reference documentation. The code will be added step by step as each milestone is reached.

## Why this project

The best toy I have ever had was a present from my parents on Three Kings' Day (6 January) 1991. You cannot imagine how excited I was, the hours I spent playing and the impact it had on my cultural development. Nintendo became part of my life as a great cultural influence, with values that, in my view, are the best in the whole video game industry. Over the years I have tinkered with the different Nintendo handheld consoles I have owned.

I have also always been interested in emulation: being able to write an emulator for the Z80, the Motorola 68000 and, of course, the Sharp LR35902. Well, the moment has come. I am really excited to embark on this project, and I hope it will not be my last one in the field of emulation.

My aim is to respect the SoC as much as possible and to give it an outer layer that lets us dive into the «retro-geekery» of fitting the Game Boy with something from the golden age of technology we are living in. Of course, AI will play a very important role in this project, but not as a code writer: I want to write that part myself, and I am really looking forward to doing all of it. If I manage to finish it, I hope you enjoy it as intensely as I am enjoying it.

— Javier Sanchis Muñoz

## Aim and novelty

Gate-level models of the DMG-CPU derived from its silicon already exist, but as **simulation models** (GateBoy, dmg-sim, Gekkio's SM83 model, emu-russia/dmgcpu); none of them runs on an FPGA. The Game Boys that do run on FPGAs, including one on the PYNQ-Z2, are **designs of their own** that reproduce the behaviour, not the circuit.

The aim of PYNQBoy is to fill that gap: **the complete DMG-CPU, SM83 core included, translated from the schematics reverse-engineered from the die into synchronous logic, running in real time on an FPGA.** As of 19 December 2026, no earlier public work doing this has been found. The claim will only be made in this repository once the design works and its accuracy has been measured.

## Documentation

| Document | Spanish | English |
|---|---|---|
| Infographic: inside the Game Boy DMG (blocks, acronyms, buses, memory map, registers; 2 sheets) | [Infografia_GameBoy_DMG_ES.pdf](docs/Infografia_GameBoy_DMG_ES.pdf) | [GameBoy_DMG_Infographic_EN.pdf](docs/GameBoy_DMG_Infographic_EN.pdf) |

## Method

- **Translation from the silicon, block by block.** The author writes the RTL himself, reading the schematics, with the original gate names (Furrtek's four-letter codes) in the comments, so that every line can be traced back to the die.
- **From asynchronous to synchronous logic.** The original chip uses latches, several clock phases, precharged buses and dynamic latches. The FPGA version uses a single fast clock; each original phase becomes a clock enable, and each latch becomes a flip-flop that captures in the right phase, without changing the cycle-by-cycle behaviour seen from outside.
- **A golden reference model.** Every block is co-simulated against a gate-level simulation model of the original chip, comparing signals cycle by cycle, before moving on to the next block.
- **Test ROMs as a second safety net** (Blargg, mooneye-test-suite, `dmg-acid2`), with a public table of results.
- **The board only after the simulation matches.**

## Roadmap

| # | Milestone | Status |
|---|---|---|
| 0 | Study of the chip: partitioning into blocks, clock generation, phases and reset | Pending |
| 1 | Verification environment: Verilator, co-simulation against the reference model and comparison of signals | Pending |
| 2 | Video infrastructure on the board: HDMI output and capture of the original LCD signals into a framebuffer | Pending |
| 3 | Clock and reset generator translated to synchronous logic | Pending |
| 4 | Timer and `DIV` | Pending |
| 5 | Interrupts, address decoding, HRAM and boot ROM interface | Pending |
| 6 | OAM DMA | Pending |
| 7 | PPU and the LCD signals, shown on HDMI | Pending |
| 8 | SM83 core translated from its schematics | Pending |
| 9 | Complete DMG-CPU with the virtual board (WRAM, VRAM, emulated cartridge); test ROMs | Pending |
| 10 | APU and sound through the ADAU1761 codec | Pending |
| 11 | Joypad, LCD panel, MBC cartridges loaded from the microSD card | Pending |

## Structure

```
docs/       Reference documentation in PDF (Spanish and English)
```

Planned as the project grows: `rtl/` (SystemVerilog), `tb/` (testbenches), `sim/` (Verilator and co-simulation), `vivado/` (constraints and block design), `sdk/` (C code for the processing system) and `figures/`.

## Hardware and tools

- TUL PYNQ-Z2 board, microSD card, HDMI monitor and an LCD panel (to be chosen)
- Vivado 2018.2 and Xilinx SDK 2018.2
- Verilator for simulation

**No commercial games or Nintendo boot ROM are included.** Use free homebrew or test ROMs, or dumps of cartridges you own.

## Related work

- **Gate-level simulation models derived from the silicon:** [GateBoy](https://github.com/aappleby/metroboy) by Austin Appleby, [dmg-sim](https://github.com/msinger/dmg-sim) by msinger, the SM83 model in [Gekkio's gb-research](https://github.com/Gekkio/gb-research/tree/main/sm83-cpu-core) and [emu-russia/dmgcpu](https://github.com/emu-russia/dmgcpu).
- **Game Boys on FPGA designed from the behaviour:** on the PYNQ-Z2, [gameboy-fpga](https://eli.lipsitz.net/posts/fpga-gameboy-emulator/) by Eli Lipsitz (Chisel, under PYNQ Linux); on other boards, the MiSTer Game Boy core, [VerilogBoy](https://github.com/zephray/VerilogBoy), [FPGABoy](https://github.com/trun/fpgaboy) and the original [IceBoy](https://iceboy.a-singer.de/) by msinger, whose author plans to reimplement it after his research on the schematics.
- **On the PYNQ-Z2 with high-level synthesis:** [augustye/gameboy](https://github.com/augustye/gameboy), a C emulator synthesised with HLS and driven from a PYNQ overlay.

## Third-party material and credits

This project builds on the work of the Game Boy research community. Any third-party material used is cited and used under the terms of its licence.

| Material | Author | Use in this project | Licence |
|---|---|---|---|
| [DMG-CPU-Inside](https://github.com/furrtek/DMG-CPU-Inside): die overlay and schematics of the DMG-CPU B | Furrtek | Reference for the translation of the chip | CC BY-SA 4.0 |
| [dmg-schematics](https://github.com/msinger/dmg-schematics): corrected schematics of the DMG-CPU B and of the SM83 core, and netlists | msinger and contributors | Main reference for the translation, SM83 included | Derived from Furrtek's work (CC BY-SA 4.0); see the repository |
| [dmg-sim](https://github.com/msinger/dmg-sim): gate-level simulation model | msinger | Golden reference model in the testbenches; not copied into the RTL | CC BY-SA 4.0 |
| [Pan Docs](https://gbdev.io/pandocs) and *Game Boy: Complete Technical Reference* | gbdev community; Gekkio | Technical reference for the documentation | See each source |
| Test ROMs (Blargg, mooneye-test-suite, `dmg-acid2`) | Their authors | Verification; not redistributed | See each source |

## Context

Personal project developed while studying the Multinational Master's Degree in Microelectronics at the Universitat de València. It is not part of any course assignment. The PYNQ-Z2 is the board used in the master's Embedded Systems course. The aims are to understand a real chip down to its gates, to learn how to translate legacy asynchronous logic into synchronous logic for an FPGA, and to practise hardware/software co-design step by step.

## Authorship and origin of the material

The RTL translation, the code, the verification environment and the decisions are the author's own work. The translation is based on the third-party schematics listed above, which are cited; no code from other cores or simulation models is copied into the RTL. The documentation describes the Game Boy hardware in the author's own words and layout.

## Use of artificial intelligence

In this project an AI assistant (Claude, by Anthropic) is used **as a consultant and for documentation**, not to write the code:

- **Consultation:** explaining the Game Boy architecture and the reverse-engineered schematics, proposing the method, the roadmap and the design decisions, researching related work and its licences, and reviewing the author's designs and code when asked.
- **Documentation:** preparing the infographic and the reference documents, writing the READMEs and preparing and uploading the material to GitHub.
- **Code:** the SystemVerilog and C code is written by the author, step by step. The AI may review it and suggest corrections, but it does not write it.

**Why I use AI.** Working with an AI assistant lets me reach places I could not reach on my own, or at least not in such a short time. I see it as an exoskeleton for the brain: the difference between ploughing with a hoe and ploughing with a tractor. The tractor does not decide what to sow or where; those decisions, running the work on the real tools and the responsibility for the result remain mine. That is why I always state which parts of my work were done with AI assistance: I do not intend to claim AI work as my own.

## License

- **Original code** (written from scratch, not derived from the schematics: video adapters, verification environment, scripts and C software): [Apache 2.0](LICENSE). Keep the [NOTICE](NOTICE) file in any redistribution.
- **RTL translated from the DMG-CPU schematics:** it will be distributed under terms compatible with the CC BY-SA 4.0 licence of those schematics (ShareAlike), crediting their authors. The exact licence will be fixed before the first file of this kind is added.
- **Documentation and figures** (`docs/`, `figures/`): [CC BY 4.0](LICENSE-docs). Figures derived from the third-party schematics, if any, will carry CC BY-SA 4.0 and the corresponding credit.

Game Boy and Nintendo are trademarks of Nintendo Co., Ltd. This is an independent project, not affiliated with, sponsored or endorsed by Nintendo, AMD/Xilinx or TUL. No Nintendo boot ROM, game ROM or other copyrighted game data is distributed with this project. Everything is provided "as is", without warranty of any kind.

## How to cite

> Sanchis Muñoz, J. (2026). *PYNQBoy: the original Game Boy chip, translated from its silicon to the PYNQ-Z2.* https://github.com/ikn00s/PYNQBoy

See also [CITATION.cff](CITATION.cff).

## Author

**Javier Sanchis Muñoz** · javio@javio.org · [github.com/ikn00s](https://github.com/ikn00s)
