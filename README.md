# MiSTerFPGA_KA-Core

[English](https://github.com/KAXVI/MiSTerFPGA_KA-Core/blob/main/README.md) / [日本語](https://github.com/KAXVI/MiSTerFPGA_KA-Core/blob/main/README-JA.md)

> [!CAUTION]
> These arcade cores were created for personal use on MiSTerFPGA.

> [!IMPORTANT]
> I love Taito Z.

- [NIGHT STRIKER](#night-striker-1989)
- [CHASE H.Q.](#chase-hq-1988)
- [Special Criminal Investigation / S.C.I.](#special-criminal-investigation--sci-1989)
- [Continental Circus](#continental-circus-1987)
- [Aqua Jack](#aqua-jack-1990)

　　　

# NIGHT STRIKER (1989)

<img src="docs\image\NS01.png" width="45%"> <img src="docs\image\NS02.png" width="45%">\
<img src="docs\image\NS03.png" width="45%"> <img src="docs\image\NS04.png" width="45%">

| Component | Processor / Chip | Implementation |
|-|-|-|
| Main CPU | 68000 12MHz | FX68K (in FPGA) |
| Sub CPU | 68000 12MHz | FX68K (in FPGA) |
| Sound CPU | Z80 4MHz | TV80 (in FPGA) |
| Sound chip | YM2610 8MHz | JT10 (in FPGA) |

- Roads, sprites, backgrounds, and screen layout are handled by RTL circuitry within the FPGA.
- No MAME source code or rendering logic is used.

### Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - High score saving

### Supported Versions

| Region | Setname |
|-|-|
| Night Striker (World) | nightstr |
| Night Striker (Japan) | nightstrj |
| Night Striker (US) | nightstru |

### Game Support Features

 - Invert the vertical axis for player ship controls
 - Hold the player ship's position (behavior similar to the Sega Saturn version)

> [!NOTE]
> Recommended way to play
> - When playing on a CRT monitor, set gamma correction to 0.80 and contrast correction to 1.10 to recreate the experience of playing on an original arcade cabinet!
> - Try playing with a [Cyber Stick](https://www.micomsoft.co.jp/xe1aj-usb.html)!

　　　

# CHASE H.Q. (1988)

<img src="docs\image\CHQ01.png" width="45%"> <img src="docs\image\CHQ02.png" width="45%">\
<img src="docs\image\CHQ03.png" width="45%"> <img src="docs\image\CHQ04.png" width="45%">

| Component | Processor / Chip | Implementation |
|-|-|-|
| Main CPU | 68000 12MHz | FX68K (in FPGA) |
| Sub CPU | 68000 12MHz | FX68K (in FPGA) |
| Sound CPU | Z80 4MHz | TV80 (in FPGA) |
| Sound chip | YM2610 8MHz | JT10 (in FPGA) |

- Roads, sprites, backgrounds, and screen layout are handled by RTL circuitry within the FPGA.
- No MAME source code or rendering logic is used.

### Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - Support for select USB steering wheel controllers
 - High score saving

### Supported Versions

| Region | Setname |
|-|-|
| Chase H.Q. (World) | chasehq |
| Chase H.Q. (Japan) | chasehqj |
| Chase H.Q. (Japan, Upright) | chasehqju |
| Chase H.Q. (US) | chasehqu |

### Game Support Features

 - On-screen display of the current gear (HI/LOW)\
When enabled, this feature displays the current gear as a HUD overlay.\
This feature can be configured in the OSD (default: OFF).\
The original ROM data is not modified.\
　　<img src="docs\image\CHQ002.png" width="15%">
 - Automatic gear shifting\
When enabled, the core automatically switches between LOW and HI gears based on the current speed.\
This feature can be configured in the OSD (default: OFF, manual shifting).\
The original ROM data is not modified.\
　　<img src="docs\image\CHQ001.png" width="15%">

> [!NOTE]
> Recommended way to play
> - When playing on a CRT monitor, set gamma correction to 0.80 and contrast correction to 1.10 to recreate the experience of playing on an original arcade cabinet!
> - Try playing with a steering wheel controller!

　　　

# Special Criminal Investigation / S.C.I. (1989)

<img src="docs\image\SCI01.png" width="45%"> <img src="docs\image\SCI02.png" width="45%">\
<img src="docs\image\SCI03.png" width="45%"> <img src="docs\image\SCI04.png" width="45%">

| Component | Processor / Chip | Implementation |
|-|-|-|
| Main CPU | 68000 12MHz | FX68K (in FPGA) |
| Sub CPU | 68000 12MHz | FX68K (in FPGA) |
| Sound CPU | Z80 4MHz | TV80 (in FPGA) |
| Sound chip | YM2610 8MHz | JT10 (in FPGA) |

- Roads, sprites, backgrounds, and screen layout are handled by RTL circuitry within the FPGA.
- No MAME source code or rendering logic is used.

### Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - Support for select USB steering wheel controllers
 - High score saving
 - Support for the Negro Torino hack version

### Supported Versions

| Region | Setname |
|-|-|
| S.C.I. (World set 2) | sci |
| S.C.I. (World set 1) | scia |
| S.C.I. (Japan) | scij |
| S.C.I. (US) | sciu |
| S.C.I. (Negro Torino hack) | scin |

### Game Support Features

 - On-screen display of the current gear (HI/LOW)\
When enabled, this feature displays the current gear as a HUD overlay.\
This feature can be configured in the OSD (default: OFF).\
The original ROM data is not modified.\
　　<img src="docs\image\SCI002.png" width="15%">
 - Automatic gear shifting\
When enabled, the core automatically switches between LOW and HI gears based on the current speed.\
This feature can be configured in the OSD (default: OFF, manual shifting).\
The original ROM data is not modified.\
　　<img src="docs\image\SCI001.png" width="15%">

> [!NOTE]
> Recommended way to play
> - When playing on a CRT monitor, set gamma correction to 0.80 and contrast correction to 1.10 to recreate the experience of playing on an original arcade cabinet!
> - Try playing with a steering wheel controller!

　　　

# Continental Circus (1987)

<img src="docs\image\CC01.png" width="45%"> <img src="docs\image\CC02.png" width="45%">\
<img src="docs\image\CC03.png" width="45%"> <img src="docs\image\CC04.png" width="45%">

| Component | Processor / Chip | Implementation |
|-|-|-|
| Main CPU | 68000 12MHz | FX68K (in FPGA) |
| Sub CPU | 68000 12MHz | FX68K (in FPGA) |
| Sound CPU | Z80 4MHz | TV80 (in FPGA) |
| Sound chip | YM2610 8MHz | JT10 (in FPGA) |

- Roads, sprites, backgrounds, and screen layout are handled by RTL circuitry within the FPGA.
- No MAME source code or rendering logic is used.

### Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - Support for select USB steering wheel controllers
 - High score saving

### Supported Versions

| Region | Setname |
|-|-|
| Continental Circus (World) | contcirc |
| Continental Circus (Japan) | contcircj |
| Continental Circus (US set 1) | contcircu |
| Continental Circus (US set 2) | contcircua |

- Japanese version fix\
  In the Japanese version, the 3D effect is locked on, causing the course to always appear doubled in emulators such as MAME.\
This core allows the Japanese version to be played in 2D mode, just like the versions for other regions.

### Game Support Features

 - On-screen display of the current gear (HI/LOW)\
When enabled, this feature displays the current gear as a HUD overlay.\
This feature can be configured in the OSD (default: OFF).\
The original ROM data is not modified.\
　　<img src="docs\image\CC002.png" width="15%">
 - Automatic gear shifting\
When enabled, the core automatically switches between LOW and HI gears based on the current speed.\
This feature can be configured in the OSD (default: OFF, manual shifting).\
The original ROM data is not modified.\
　　<img src="docs\image\CC001.png" width="15%">

> [!NOTE]
> Recommended way to play
> - When playing on a CRT monitor, set gamma correction to 0.80 and contrast correction to 1.10 to recreate the experience of playing on an original arcade cabinet!
> - Try playing with a steering wheel controller!

　　　

# Aqua Jack (1990)

<img src="docs\image\AJ01.png" width="45%"> <img src="docs\image\AJ02.png" width="45%">\
<img src="docs\image\AJ03.png" width="45%"> <img src="docs\image\AJ04.png" width="45%">

| Component | Processor / Chip | Implementation |
|-|-|-|
| Main CPU | 68000 12MHz | FX68K (in FPGA) |
| Sub CPU | 68000 12MHz | FX68K (in FPGA) |
| Sound CPU | Z80 4MHz | TV80 (in FPGA) |
| Sound chip | YM2610 8MHz | JT10 (in FPGA) |

- Roads, sprites, backgrounds, and screen layout are handled by RTL circuitry within the FPGA.
- No MAME source code or rendering logic is used.

### Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - High score saving
 - Arcade colors reproduced by RTL circuitry

### Supported Versions

| Region | Setname |
|-|-|
| Aqua Jack (World) | aquajack |
| Aqua Jack (Japan) | aquajackj |
| Aqua Jack (US) | aquajacku |

### Game Support Features

 - Palette selection (Arcade/RGB Direct)\
Emulators such as MAME do not emulate the custom chip that adjusts the colors, so they display the raw RGB output. As a result, the colors differ significantly from those of the arcade version (most noticeably in the title logo and Stage 1).\
This feature lets you switch in real time between "Arcade", which reproduces the custom chip within the core to match the colors of the arcade version, and "RGB Direct", which displays the raw RGB output.\
This feature can be configured in the OSD (default: Arcade).\
The original ROM data is not modified.\
  　\
  Arcade\
  <img src="docs/image/AJA01.png" width="30%"> <img src="docs/image/AJR01.png" width="30%">\
  RGB Direct\
  <img src="docs/image/AJA02.png" width="30%"> <img src="docs/image/AJR02.png" width="30%">
  　\
 - Auto fire\
When enabled, the player ship continuously fires its Vulcan cannon without requiring a button press, and "AUTO FIRE" is displayed as a HUD overlay. This feature is particularly useful when playing with a Cyber Stick, as you may not have enough buttons within easy reach.\
This feature can be configured in the OSD (default: OFF).\
The original ROM data is not modified.\
　　<img src="docs/image/AJ001.png" width="15%">

> [!NOTE]
> Recommended way to play
> - When playing on a CRT monitor, set gamma correction to 0.80 and contrast correction to 1.10 to recreate the experience of playing on an original arcade cabinet!
> - Try playing with a [Cyber Stick](https://www.micomsoft.co.jp/xe1aj-usb.html)!
