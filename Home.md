# Worlds Hardest Game on an FPGA
ECE 287 Digital Systems Design   -   Dr. Jamieson   -   Fall 2026   -   Jackson Adams and Garrett Moore

## Demo Video
[Video Demo](https://youtu.be/1flJScHKXeo)

## Overview
Over this semester, we have built a clone of the well-known flash game: _The Worlds Hardest Game_. This was done entirely in Verilog on an Altera (Intel) Cyclone V SoC FPGA. The goal is to guide your player (the red square) through the blue enemies while grabbing coins and checkpoints, and make it to the finish. Our game includes 5 levels, all of which are (near) direct copies from the original game. A big goal of the project was to try and build the module in a way that makes implementing more levels easier, with tile mapping and predefined enemy movement patterns, you simply have to place the coordinates of coins and enemies in the level_settings.v file, and lay out a new level in the level_rom.v file.

<p align="center">
  <img src="https://github.com/user-attachments/assets/94db952a-d555-4ad6-b2d5-fa231146110f" alt="Level with coins full view" width="600" />
</p>
<p align="center"><em>Full view of a level with coins and moving enemies</em></p>

## Background
### The Original Game
The Worlds Hardest Game is a Flash Game made by Stephen Critoph in 2007. In the game, the player must control a red square through blue enemies, and collect coins and checkpoints on their way to the finish. The original game contains 30 levels ramping up in difficulty.

### Hardware: DE1-SoC (Cyclone V)
**Board Interfaces:** Includes VGA video output, composite video input (ADV7180 decoder), audio CODEC (WM8731), PS/2, and 40-pin GPIO expansion headers.\
**Clock:** 50MHz\
**Ports:** VGA DAC + DB-15 port

<p align="center">
  <img src="https://github.com/user-attachments/assets/c7e77ef7-a599-4e85-9b8e-316baeb938b7" alt="DE1-SoC board overview" width="55%" />
  <img src="https://github.com/user-attachments/assets/9c54ebdb-8194-498e-a8c6-b9b721b2e157" alt="DE1-SoC GPIO wiring to breadboard" width="30%" />
</p>
<p align="center"><em>Left: DE1-SoC board running the game. Right: GPIO wiring to the breadboard.</em></p>

### GPIO Controller

<p align="center">
  <img src="https://github.com/user-attachments/assets/213e65e4-3485-431e-a1ba-d6ba95143ec4" alt="Breadboard push-button controls" width="600" />
</p>
<p align="center"><em>Breadboard push-button controls wired to the DE1-SoC GPIO header</em></p>

### VGA and the Frame