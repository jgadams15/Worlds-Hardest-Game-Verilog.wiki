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

## Table of Contents

- [1. Introduction & Background](https://github.com/jgadams15/Worlds-Hardest-Game-Verilog/wiki/1.-Introduction-and-Background)
- [2. System Design](https://github.com/jgadams15/Worlds-Hardest-Game-Verilog/wiki/2.-System-Design)
- [3. Gameplay & Features](https://github.com/jgadams15/Worlds-Hardest-Game-Verilog/wiki/3.-Gameplay-and-Features)
- [4. Adding New Levels](https://github.com/jgadams15/Worlds-Hardest-Game-Verilog/wiki/4.-Adding-New-Levels)
- [5. Results & Improvements](https://github.com/jgadams15/Worlds-Hardest-Game-Verilog/wiki/5.-Results-and-Improvements)
- [6. Conclusion](https://github.com/jgadams15/Worlds-Hardest-Game-Verilog/wiki/6.-Conclusion)
- [7. References & Acknowledgements](https://github.com/jgadams15/Worlds-Hardest-Game-Verilog/wiki/7.-References-and-Acknowledgements)
