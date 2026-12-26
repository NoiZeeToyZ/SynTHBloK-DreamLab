# DREAM LAB

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.3, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/DreamLab.png" height="380" alt="DREAM LAB in VCV Rack">

Draws new backgrounds for your rack, in the colours of your own picture or colours it makes up. It works together with [BACKDROP](https://github.com/NoiZeeToyZ/SynTHBloK/blob/master/docs/modules/Backdrop.md).

## First use

1. Press **DREAM** on BACKDROP. DREAM LAB opens right beside it.
2. Drop a picture on **DROP IMAGE HERE**, or click it to choose one. DREAM LAB uses only its colours. You can skip this step.
3. Press **DREAM**. A new picture appears in the big view. Press it again for another.
4. When you like one, press **DROP IT**. It is drawn at full size, put on your rack, and saved with your BACKDROP images.

## Controls

| Control | What it does |
|---|---|
| Colour squares | Click to shuffle the colours |
| **BRIGHT** | Darker or brighter |
| **BUSY** | Calm or full of detail |
| **SYMMETRY** | Loose or mirrored |
| **DEPTH** | Flat or deep |
| **DIMENSION** | How often it draws shapes from higher dimensions |

Drag a bar to set it.

## Jacks

Each jack except the first two has a **TRIM** knob for how much it does, and in which direction.

| Jack | What it does |
|---|---|
| **DREAM** | A trigger draws a new dream and fades it onto your rack |
| **DROP IT** | A trigger presses DROP IT |
| **BRIGHT**, **BUSY**, **SYMMETRY**, **DEPTH**, **DIMENSION** | Move those bars for the next dream, 0 to 10 V |
| **PULSE** | Flashes the background. Try your kick's envelope. |
| **TINT** | Changes its colour |
| **ZOOM** | Zooms in, up to twice the size |
| **DIM** | Makes it darker |
| **DRIFT X**, **DRIFT Y** | Slide it sideways, or up and down |

To go back to BACKDROP's own background, right-click and choose **Clear the dream on the rack**.

## In this repo

Module: **DREAM LAB**. Code as in SynTHBloK 2.4.3:

- [`src/BackdropOrder.hpp`](src/BackdropOrder.hpp)
- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/DreamEngine.hpp`](src/DreamEngine.hpp)
- [`src/DreamLab.hpp`](src/DreamLab.hpp)
- [`src/DreamMath.hpp`](src/DreamMath.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/MixLook.hpp`](src/MixLook.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztKnobLook.hpp`](src/NztKnobLook.hpp)
- [`src/NztLook.hpp`](src/NztLook.hpp)
- [`src/NztSoftKey.hpp`](src/NztSoftKey.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/NztWordKey.hpp`](src/NztWordKey.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/SynTHBloKBackdrop.cpp`](src/SynTHBloKBackdrop.cpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-DreamLab/commits): updates from SynTHBloK
- [Every change to `src/SynTHBloKBackdrop.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKBackdrop.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
