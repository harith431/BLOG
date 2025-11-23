
----
_A hardware engineer’s journey into reconstructing a 1989 handheld in pure software_


![[Pasted image 20251123105556.png]]
## Introduction

Retro gaming has become a refreshing break from modern digital noise. Instead of scrolling endlessly, I wanted to build something that blends my interests in **embedded systems, digital logic, and electrical engineering**.

That project became a **Game Boy emulator written entirely in C++**.

The emulator today is **fully functional** in terms of CPU, GPU, memory, and I/O.  
It includes:

- Cycle-accurate CPU execution
    
- PPU graphics with correct scanline timing
    
- Memory-mapped I/O emulation
    
- DMA behavior
    
- SDL-based LCD display output
    
- Keyboard → Game Boy input mapping
    

**Sound (APU)** is currently under development.

What started as a hobby side project became one of the most educational engineering experiences I’ve had — both for understanding old hardware and demonstrating system-level thinking that applies directly to embedded systems and low-level programming roles.

All source code and instructions are available on my GitHub. https://github.com/harith431

---

## Overview of the Emulator Architecture

My goal was to build the emulator the way a hardware engineer views the Game Boy:  
**as interacting subsystems tied together by timing, buses, and interrupts.**

### 1. CPU — Emulating the Sharp SM83 Microarchitecture

The Game Boy runs on a modified Z80 variant called the **Sharp SM83**, and I re-implemented it opcode by opcode.

Key features of my CPU core:

- ~245 total opcodes supported (unprefixed + CB-prefixed)
    
- Complete register file (AF, BC, DE, HL, SP, PC)
    
- Accurate flag calculations (Z, N, H, C)
    
- Proper 4.19 MHz cycle timing
    
- Memory-mapped I/O access
    
- HALT and EI timing behavior, including the classic **HALT bug**
    
- Stack operations, branching, relative jumps, and conditional logic
    

To keep the implementation clean and extensible, I used a **JSON-based opcode table** that the CPU decodes dynamically. This matches how real microcontrollers fetch → decode → execute instructions, except in software form.

![[Pasted image 20251123105740.png]]
_Opcode table for Gameboy_

### 2. PPU / GPU — Re-creating the Pixel Pipeline

The Pixel Processing Unit (PPU) ended up being the most complex subsystem — and the most satisfying one to get right.

The real Game Boy PPU doesn’t simply render a framebuffer.  
It has a **cycle-locked pipeline** made of modes and hardware circuits:

- **Mode 2:** OAM scan (checking which sprites appear on the current line)
    
- **Mode 3:** Pixel transfer (drawing the line)
    
- **Mode 0:** HBlank
    
- **Mode 1:** VBlank
    

I reproduced the entire flow:

- Tile fetching logic
    
- 2-bit tile decoding
    
- Background & window layers
    
- Sprite rendering with X/Y flip, priority, and palette selection
    
- A pixel FIFO that builds each scanline
    
- VRAM access restrictions based on mode
    
- Interrupt triggering for STAT and VBlank
    

Everything is synchronized to real Game Boy timing: **456 cycles per line**, **154 lines per frame**, outputting ~59.7 FPS.

This section taught me more about graphics pipelines, timing, and display logic than any textbook.

### 3. Memory System — Rebuilding the Game Boy Bus

The Game Boy has a beautifully structured memory layout.  
I emulated:

- ROM bank 0 and switchable bank
    
- VRAM (with mode-based access rules)
    
- Work RAM
    
- Echo RAM behavior
    
- OAM memory
    
- High RAM (HRAM)
    
- I/O registers (joypad, timers, LCD, serial, etc.)
    
- MBC0 cartridge behavior
    
- DMA transfers blocking CPU access
    

This subsystem behaves like a **bus controller** in a microcontroller, routing reads and writes based on address range, device state, and active PPU mode.

This helped me sharpen my understanding of memory-mapped hardware systems — exactly what embedded firmware engineers work with in real microcontrollers.

![Image](https://www.copetti.org/images/consoles/gameboy/dmg-ram.508559a884da32d397e33e09f7554778fcd28c322bca035924a19d9021debd43.png)
_Architecture of the system_
### 4. Input Subsystem — Hardware Matrix to SDL Keyboard

The real Game Boy reads inputs through a hardware matrix accessed via register `FF00`.  
My implementation mirrors this:

- SDL captures keyboard events
    
- Each button maps to GB’s action or directional group
    
- The row-selection logic (P14/P15 bits) determines which buttons respond
    
- Joypad interrupts trigger on state changes
    

This mimics the behavior of **GPIO inputs + interrupt logic** in embedded hardware.

### 5. Display System — SDL2 as the Game Boy’s LCD Driver

Even though SDL is a software library, I use it to mirror the **actual LCD pipeline** of the Game Boy.

How real hardware works:

- PPU outputs pixels sequentially per scanline
    
- LCD driver receives the pixel stream
    
- VBlank signals frame completion
    
- Display refreshes at ~59.7 Hz
    

How my emulator implements this:

1. The PPU pushes pixels into a **software framebuffer**, one scanline at a time
    
2. On VBlank, the frame is handed to an SDL texture
    
3. SDL renders the full 160×144 frame
    
4. The window is scaled cleanly while preserving pixel edges
    
5. Frame timing closely matches hardware refresh
    

So in a hardware analogy:

|Game Boy Component|Emulator Equivalent|
|---|---|
|LCD driver circuitry|SDL texture|
|Pixel bus|framebuffer array|
|Display controller|SDL renderer|
|VBlank interrupt|frame present event|

SDL is not “extra graphics” here — it is the **software version of a display driver**.

---

## Testing, Validation & Debugging

I validated against well-known test ROMs such as:

- `cpu_instrs.gb`
    
- `bgbtest.gb`
    
- `instr_timing.gb`
    
- `dmg-acid2.gb`
    
- Sprite priority tests
    

Using the **BGB Visual Debugger** was crucial.  
It let me inspect:

- VRAM tiles
    
- OAM contents
    
- CPU registers
    
- Scanline timing
    
- Interrupt logic
    

Comparing my emulator output with BGB helped catch small timing and flag bugs.
![[Pasted image 20251123105834.png]]
_BGB Debugger for debugging the emulator

---

## What I Learned (and Why This Matters Professionally)

This emulator helped me build and refine skills that are directly relevant to **embedded systems**, **firmware development**, and **low-level software engineering**:

### **1. Hardware-accurate design thinking**

Reproducing the exact behavior of CPU, PPU, DMA, and I/O taught me how real chips interact internally.

### **2. Timing-critical subsystem integration**

Understanding how CPU cycles synchronize with graphics, timers, and interrupts is the same skill used in:

- real-time firmware
    
- bare-metal ARM programming
    
- FPGA soft-core design
    

### **3. Memory-mapped peripheral modeling**

Exactly how microcontrollers expose UART, GPIO, timers, etc.  
The Game Boy does the same — just with vintage flair.

### **4. C++ systems programming**

Working with:

- bitwise operations
    
- endian handling
    
- state machines
    
- memory buffers
    
- low-level event loops
    

honed my low-level coding ability.

### **5. Debugging discipline**

Cycle-level debugging + comparing with hardware specs is a strong foundation for:

- hardware bring-up
    
- embedded debugging
    
- board-level validation
    
- system modeling
    

### **6. Demonstrating embedded engineering depth**

This project showcases that I can:

- Read hardware documentation
    
- Model real architectures
    
- Implement timing and logic accurately
    
- Build complex systems from scratch
    
- Deliver working, test-validated subsystems
    

All of which align perfectly with roles in:

- Embedded Systems Engineering
    
- Firmware Development
    
- Emulator/Tooling Development
    
- Systems Programming
    
- Chip/SoC Verification
    
- Robotics & Hardware Integration
    

---

## Future Work

- Full APU (Audio Processing Unit) implementation
    
- Support for more MBC types
    
- Advanced debugging UI
    
- Emulator performance optimization
    
- Potential FPGA soft-core version of the CPU (my long-term goal)
    

---

## Conclusion

Building this emulator taught me far more than I expected.  
What began as a curiosity became a deep dive into:

- CPU architecture
    
- digital logic
    
- display pipelines
    
- memory buses
    
- real-time timing
    
- system-level integration
    

It was a perfect blend of **software engineering** and **hardware understanding**, and it pushed me to think like the designers who created the original Game Boy.

This project significantly strengthened the same skills I bring to **embedded systems**, **digital design**, and **low-level engineering roles**.

If you want to try the emulator yourself or explore the source code, everything is on my GitHub.

---
## Resources
[My GitHub link ](https://github.com/harith431)
[Game Boy Architecture A Practical Analysis](https://www.copetti.org/writings/consoles/game-boy/)
[gbops, an accurate opcode table for the Game Boy](https://izik1.github.io/gbops/)



