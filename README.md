# MiSTerFPGA_KA-Core

[English](https://github.com/KAXVI/MiSTerFPGA_KA-Core/blob/main/README.md) / [日本語](https://github.com/KAXVI/MiSTerFPGA_KA-Core/blob/main/README-JA.md)

> [!CAUTION]
> These arcade and console cores were created for personal use on MiSTerFPGA.

> [!IMPORTANT]
> I love Taito Z.

- [NIGHT STRIKER (1989)](#night-striker-1989)
- [CHASE H.Q. (1988)](#chase-hq-1988)
- [Special Criminal Investigation / S.C.I. (1989)](#special-criminal-investigation--sci-1989)
- [Continental Circus (1987)](#continental-circus-1987)
- [Aqua Jack (1990)](#aqua-jack-1990)
- [Racing Beat (1991)](#racing-beat-1991)
- [Power Wheels / Double Axle (1991)](#power-wheels--double-axle-1991)

> [!IMPORTANT]
> I love Taito's Racing game.

- [Ground Effects / Super Ground Effects (1992)](#ground-effects--super-ground-effects-1992)

> [!IMPORTANT]
> I love Taito. I love Namco.

- [Let's! TV Play Classic (2006)](#lets-tv-play-classic-2006)

　　　<!-- ******************************************************************** -->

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

## Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - High score saving

## Supported Versions

| Region | Setname |
|-|-|
| Night Striker (World) | nightstr |
| Night Striker (Japan) | nightstrj |
| Night Striker (US) | nightstru |

## Game Support Features

 - Invert the vertical axis for player ship controls
 - Hold the player ship's position (behavior similar to the Sega Saturn version)

> [!NOTE]
> Recommended way to play
> - When playing on a CRT monitor, set gamma correction to 0.80 and contrast correction to 1.10 to recreate the experience of playing on an original arcade cabinet!
> - Try playing with a [Cyber Stick](https://www.micomsoft.co.jp/xe1aj-usb.html)!

　　　<!-- ******************************************************************** -->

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

## Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - Support for select USB steering wheel controllers
 - High score saving

## Supported Versions

| Region | Setname |
|-|-|
| Chase H.Q. (World) | chasehq |
| Chase H.Q. (Japan) | chasehqj |
| Chase H.Q. (Japan, Upright) | chasehqju |
| Chase H.Q. (US) | chasehqu |

## Game Support Features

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

　　　<!-- ******************************************************************** -->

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

## Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - Support for select USB steering wheel controllers
 - High score saving
 - Support for the Negro Torino hack version

## Supported Versions

| Region | Setname |
|-|-|
| S.C.I. (World set 2) | sci |
| S.C.I. (World set 1) | scia |
| S.C.I. (Japan) | scij |
| S.C.I. (US) | sciu |
| S.C.I. (Negro Torino hack) | scin |

## Game Support Features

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

　　　<!-- ******************************************************************** -->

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

## Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - Support for select USB steering wheel controllers
 - High score saving

## Supported Versions

| Region | Setname |
|-|-|
| Continental Circus (World) | contcirc |
| Continental Circus (Japan) | contcircj |
| Continental Circus (US set 1) | contcircu |
| Continental Circus (US set 2) | contcircua |

- Japanese version fix\
  In the Japanese version, the 3D effect is locked on, causing the course to always appear doubled in emulators such as MAME.\
This core allows the Japanese version to be played in 2D mode, just like the versions for other regions.

## Game Support Features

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

　　　<!-- ******************************************************************** -->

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

## Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - High score saving
 - Arcade colors reproduced by RTL circuitry

## Supported Versions

| Region | Setname |
|-|-|
| Aqua Jack (World) | aquajack |
| Aqua Jack (Japan) | aquajackj |
| Aqua Jack (US) | aquajacku |

## Game Support Features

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
  　
 - Auto fire\
When enabled, the player ship continuously fires its Vulcan cannon without requiring a button press, and "AUTO FIRE" is displayed as a HUD overlay. This feature is particularly useful when playing with a Cyber Stick, as you may not have enough buttons within easy reach.\
This feature can be configured in the OSD (default: OFF).\
The original ROM data is not modified.\
　　<img src="docs/image/AJ001.png" width="15%">

> [!NOTE]
> Recommended way to play
> - When playing on a CRT monitor, set gamma correction to 0.80 and contrast correction to 1.10 to recreate the experience of playing on an original arcade cabinet!
> - Try playing with a [Cyber Stick](https://www.micomsoft.co.jp/xe1aj-usb.html)!

　　　<!-- ******************************************************************** -->

# Racing Beat (1991)

<img src="docs\image\RB01.png" width="45%"> <img src="docs\image\RB02.png" width="45%">\
<img src="docs\image\RB03.png" width="45%"> <img src="docs\image\RB04.png" width="45%">

| Component | Processor / Chip | Implementation |
|-|-|-|
| Main CPU | 68000 16MHz | FX68K (in FPGA) |
| Sub CPU | 68000 16MHz | FX68K (in FPGA) |
| Sound CPU | Z80 4MHz | TV80 (in FPGA) |
| Sound chip | YM2610 8MHz | JT10 (in FPGA) |

- Roads, sprites, backgrounds, and screen layout are handled by RTL circuitry within the FPGA.
- No MAME source code or rendering logic is used.

## Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - Support for select USB steering wheel controllers
 - High score saving
 - Arcade colors reproduced by RTL circuitry

## Supported Versions

| Region | Setname |
|-|-|
| Racing Beat (World) | racingb |
| Racing Beat (Japan) | racingbj |

## Game Support Features

 - On-screen display of the current gear (HI/LOW)\
When enabled, this feature displays the current gear as a HUD overlay.\
This feature can be configured in the OSD (default: OFF).\
The original ROM data is not modified.\
　　<img src="docs\image\RB001.png" width="15%">
 - Automatic gear shifting\
When enabled, the core automatically switches between LOW and HI gears based on the current speed.\
This feature can be configured in the OSD (default: OFF, manual shifting).\
The original ROM data is not modified.\
　　<img src="docs\image\RB002.png" width="15%">
 - Color correction for specific on-screen elements\
This feature adjusts the colors of some text and other elements that were difficult to see in the arcade version's RGB output, making them easier to read.\
This feature can be configured in the OSD (default: original arcade colors).\
The original ROM data is not modified.

> [!CAUTION]
> - The network controller is not implemented.\
> Please set Network to OFF in the DIP switch settings before playing (default: OFF).

> [!NOTE]
> Recommended way to play
> - When playing on a CRT monitor, set gamma correction to 0.80 and contrast correction to 1.10 to recreate the experience of playing on an original arcade cabinet!
> - Try playing with a steering wheel controller!

　　　<!-- ******************************************************************** -->

# Power Wheels / Double Axle (1991)

<img src="docs\image\DA01.png" width="30%"> <img src="docs\image\DA02.png" width="30%"> <img src="docs\image\DA03.png" width="30%">\
<img src="docs\image\DA04.png" width="30%"> <img src="docs\image\DA05.png" width="30%"> <img src="docs\image\DA06.png" width="30%">

| Component | Processor / Chip | Implementation |
|-|-|-|
| Main CPU | 68000 16MHz | FX68K (in FPGA) |
| Sub CPU | 68000 16MHz | FX68K (in FPGA) |
| Sound CPU | Z80 4MHz | TV80 (in FPGA) |
| Sound chip | YM2610 8MHz | JT10/JT12/JT49 (in FPGA) |

- Roads, sprites, backgrounds, and screen layout are handled by RTL circuitry within the FPGA.
- No MAME source code or rendering logic is used.

## Features

 - DIP switch support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - High score saving
 - Support for select USB steering wheel controllers
 - Arcade colors reproduced by RTL circuitry

## Supported Versions

Power Wheels / Double Axle has two main variations with different gameplay styles.\
This core supports both variations.

The following two versions focus on completing laps, racing against the clock, and competing against rivals.

| Region | Setname |
|-|-|
| Power Wheels (Japan) | pwheelsj |
| Double Axle (US, linked) | dblaxleul |

<img src="docs\image\DA_PT01.png" width="35%"> <img src="docs\image\DA_PT02.png" width="35%">\
<img src="docs\image\DA_DT01.png" width="35%"> <img src="docs\image\DA_DT02.png" width="35%">

The following three versions feature finishing-position requirements, vehicle upgrades purchased with prize money, and other gameplay elements.

| Region | Setname |
|-|-|
| Double Axle (US, Rev 1) | dblaxle |
| Double Axle (US, Rev 1, set 2) | dblaxleua |
| Double Axle (US) | dblaxleu |

<img src="docs\image\DA_DA01.png" width="35%"> <img src="docs\image\DA_DA02.png" width="35%">\
<img src="docs\image\DA_DA03.png" width="35%"> <img src="docs\image\DA_DA04.png" width="35%">

## Game Support Features

 - On-screen display of the current gear (HI/LOW)\
When enabled, this feature displays the current gear as a HUD overlay.\
This feature can be configured in the OSD (default: OFF).\
The original ROM data is not modified.\
　　<img src="docs\image\DA001.png" width="15%">
 - Automatic gear shifting\
When enabled, the core automatically switches between LOW and HI gears based on the current speed.\
This feature can be configured in the OSD (default: OFF, manual shifting).\
The original ROM data is not modified.\
　　<img src="docs\image\DA002.png" width="15%">
 - Audio volume adjustment\
This game originally has very loud engine sounds and obstacle destruction sounds.\
This feature allows the BGM, sound effects, and ADPCM volumes to each be adjusted to four levels.\
This feature can be configured in the OSD.\
The original ROM data is not modified.

> [!CAUTION]
> - Output for the original cabinet's vibration motor is not implemented.\
> The Vibration-related DIP switch settings affect the in-game flags, but no feedback is sent to the game controller (default: OFF).
> - The network controller is not implemented.\
> When playing 'Double Axle (US, linked)' or 'Power Wheels (Japan)', please set Network to OFF in the DIP switch settings (default: OFF).\
> If the game is started with this setting ON, the original arcade design causes it to keep trying to access the network controller, leaving the game stuck on a black screen.

> [!NOTE]
> Recommended way to play
> - When playing on a CRT monitor, set gamma correction to 0.80 and contrast correction to 1.10 to recreate the experience of playing on an original arcade cabinet!
> - Try playing with a steering wheel controller!

　　　<!-- ******************************************************************** -->

　　　<!-- ******************************************************************** -->

# Ground Effects / Super Ground Effects (1992)

<img src="docs\image\GET01.png" width="45%"> <img src="docs\image\GET02.png" width="45%">

Ground Effects / Super Ground Effects is a Formula One-themed arcade racing game released in 1992.\
Released just before the industry transitioned to polygons, it can be considered one of the ultimate sprite-based 3D racing games.\
Through a partnership with Fuji TV, which broadcast Formula One at the time, the game also features T-SQUARE's classic "TRUTH", widely known in Japan as the Formula One theme.

<img src="docs\image\GEE01.png" width="30%"> <img src="docs\image\GEE02.png" width="30%"> <img src="docs\image\GEE03.png" width="30%">\
<img src="docs\image\GE01.png" width="30%"> <img src="docs\image\GE02.png" width="30%"> <img src="docs\image\GE03.png" width="30%">\
<img src="docs\image\GE04.png" width="30%"> <img src="docs\image\GE05.png" width="30%"> <img src="docs\image\GE06.png" width="30%">

| Component | Processor / Chip | Implementation |
|-|-|-|
| Main CPU | 68EC020 / 20MHz STEP-based timing | TG68KdotC / 68020 mode (in FPGA) |
| Sound CPU | 68000 / 16MHz STEP-based timing | TG68KdotC / 68000 mode (in FPGA) |
| Sound chip | ES5505 / 16MHz | Custom OTIS RTL (in FPGA) |
| Sound DSP | ES5510 / 106MHz | Custom ESP RTL (in FPGA) |

- Roads, sprites, backgrounds, and screen layout are handled by RTL circuitry within the FPGA.
- No MAME source code or rendering logic is used.

## Features

 - Service mode support
 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Analog controller support
 - Cyber Stick support
 - High score saving
 - Support for select USB steering wheel controllers
 - Arcade colors reproduced by RTL circuitry

## Supported Versions

| Region | Setname |
|-|-|
| Ground Effects (Japan) | groundfx |

- Ground Effects and Super Ground Effects differ in their cabinet configurations, with no major changes to the gameplay itself.
You can switch between them in service mode.

> [!CAUTION]
> - This core requires 128MB of SDRAM on MiSTerFPGA. It will not start with less than 128MB.\
> Loading also takes longer at startup while memory data is unpacked.
> - The communication controller is not implemented.\
> Even with this setting ON, the game starts in single-player mode without connecting, so gameplay is not affected.

> [!NOTE]
> Recommended way to play
> - When playing on a CRT monitor, set gamma correction to 0.80 and contrast correction to 1.10 to recreate the experience of playing on an original arcade cabinet!
> - Try playing with a steering wheel controller!

　　　<!-- ******************************************************************** -->

　　　<!-- ******************************************************************** -->

# Let's! TV Play Classic (2006)

Bandai's Let's! TV Play Classic is a series of plug-and-play game consoles released in Japan in 2006 that connect directly to a TV.\
Each game is a carefully crafted, custom port based on the arcade original, offering a gameplay experience that differs from both the arcade and Famicom versions.

<img src="docs\image\LTP001.png" width="40%">

## Lineup (4 Models)

### Namco Nostalgia 1

  - Xevious
  - Mappy
  - Xevious: Scramble Mission (Remix)
  - Mappy: Revenge of the Nyamco Gang (Remix)

<img src="docs\image\LTP_N101.png" width="40%"> <img src="docs\image\LTP_N102.png" width="40%">

<img src="docs\image\LTP_N1T1_01.png" width="20%"> <img src="docs\image\LTP_N1T1_02.png" width="20%"> <img src="docs\image\LTP_N1T2_01.png" width="20%"> <img src="docs\image\LTP_N1T2_02.png" width="20%">
<img src="docs\image\LTP_N1T3_01.png" width="20%"> <img src="docs\image\LTP_N1T3_02.png" width="20%"> <img src="docs\image\LTP_N1T4_01.png" width="20%"> <img src="docs\image\LTP_N1T4_02.png" width="20%">

### Namco Nostalgia 2

  - Dragon Buster
  - Gaplus
  - Dragon Buster: Hundred (Remix)
  - Gaplus: Phalanx (Remix)

<img src="docs\image\LTP_N201.png" width="40%"> <img src="docs\image\LTP_N202.png" width="40%">

<img src="docs\image\LTP_N2T1_01.png" width="20%"> <img src="docs\image\LTP_N2T1_02.png" width="20%"> <img src="docs\image\LTP_N2T2_01.png" width="20%"> <img src="docs\image\LTP_N2T2_02.png" width="20%">
<img src="docs\image\LTP_N2T3_01.png" width="20%"> <img src="docs\image\LTP_N2T3_02.png" width="20%"> <img src="docs\image\LTP_N2T4_01.png" width="20%"> <img src="docs\image\LTP_N2T4_02.png" width="20%">

### Taito Nostalgia 1

  - The Legend of Kage
  - Gladiator
  - The Legend of Kage: Kaiden (Remix)
  - Gladiator: Amazoness (Remix)

<img src="docs\image\LTP_T101.png" width="40%"> <img src="docs\image\LTP_T102.png" width="40%">

<img src="docs\image\LTP_T1T1_01.png" width="20%"> <img src="docs\image\LTP_T1T1_02.png" width="20%"> <img src="docs\image\LTP_T1T2_01.png" width="20%"> <img src="docs\image\LTP_T1T2_02.png" width="20%">
<img src="docs\image\LTP_T1T3_01.png" width="20%"> <img src="docs\image\LTP_T1T3_02.png" width="20%"> <img src="docs\image\LTP_T1T4_01.png" width="20%"> <img src="docs\image\LTP_T1T4_02.png" width="20%">

### Taito Nostalgia 2

  - KiKi KaiKai
  - Slap Fight
  - KiKi KaiKai: Kakurenbo (Remix)
  - Slap Fight: Tiger (Remix)

<img src="docs\image\LTP_T201.png" width="40%"> <img src="docs\image\LTP_T202.png" width="40%">

<img src="docs\image\LTP_T2T1_01.png" width="20%"> <img src="docs\image\LTP_T2T1_02.png" width="20%"> <img src="docs\image\LTP_T2T2_01.png" width="20%"> <img src="docs\image\LTP_T2T2_02.png" width="20%">
<img src="docs\image\LTP_T2T3_01.png" width="20%"> <img src="docs\image\LTP_T2T3_02.png" width="20%"> <img src="docs\image\LTP_T2T4_01.png" width="20%"> <img src="docs\image\LTP_T2T4_02.png" width="20%">

## Features

 - CRT monitor output with horizontal and vertical position adjustment
 - Gamma and contrast correction
 - Data saving

## Installation and Usage

- Copy the downloaded `LetsTVClassic.rbf` file to `/media/fat/_Console`.
- Create a `LetsTVClassic` folder in `/media/fat/games` and copy your ROM images into it.
- Launch the core, then select a ROM image using Load ROM in the OSD. The game will start.
- ROM images for MAME can be used.

## Supported Versions

| Title | Setname |
|-|-|
| Namco Nostalgia 1 | namcons1 |
| Namco Nostalgia 2 | namcons2 |
| Taito Nostalgia 1 | taitons1 |
| Taito Nostalgia 2 | taitons2 |
