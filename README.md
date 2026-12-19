# DREAM LAB

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/DreamLab.png" height="380" alt="DREAM LAB in VCV Rack">

A BACKDROP expander that dreams up new backgrounds. Drop in one picture (or none) and its colours lead; set BRIGHT, BUSY, SYMMETRY, DEPTH and DIMENSION, press DREAM, and DROP IT puts the dream on the rack and in your images. Until you dream, its viewer shows the rack's background. CV inputs trigger a new dream, flash the background, shift its tint and zoom or drift it.

## In this repo

Module: **DREAM LAB**. Code as in SynTHBloK 2.4.1:

- [`src/BackdropOrder.hpp`](src/BackdropOrder.hpp)
- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/DreamEngine.hpp`](src/DreamEngine.hpp)
- [`src/DreamLab.hpp`](src/DreamLab.hpp)
- [`src/DreamMath.hpp`](src/DreamMath.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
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
