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
We built a four-button controller on a breadboard instead of using the switches on the board to move the player. Each push-button has its own active-low input on the DE1-SoC's GPIO header (1 when released, 0 when pressed). The pin assignments in our Quartus .qsf file use 3.3-V LVTTL:

| GPIO input | FPGA pin | Direction |
|---|---|---|
| GPIO_0[0] | AC18 | Right |
| GPIO_0[1] | Y17 | Left |
| GPIO_0[2] | AD17 | Down |
| GPIO_0[3] | Y18 | Up |

In `vga_driver_to_frame_buf.v`, we pass the four GPIO inputs through two registers before using them in the game logic. This synchronizes the external button signals to our 50MHz clock and helps prevent metastability. We invert the synchronized inputs so a pressed button is represented by a 1:

```verilog
button_meta <= GPIO_0;
button_sync <= button_meta;
// game_renderer input: .move(~button_sync)
```

The lower four red LEDs also display the pressed buttons, which made it possible to check the inputs independently of the VGA display. The player reads the signals in WAIT_BLANK on movement ticks, so holding a button continuously moves the player rather than requiring a separate press for each pixel.
<p align="center">
  <img src="https://github.com/user-attachments/assets/213e65e4-3485-431e-a1ba-d6ba95143ec4" alt="Breadboard push-button controls" width="600" />
</p>
<p align="center"><em>Breadboard push-button controls wired to the DE1-SoC GPIO header</em></p>

### VGA and the Frame Buffer
The VGA reads from the Frame Buffer memory, one line at a time. But our system isn't fast enough to compute every pixel to keep up with our monitor, so we extend our "display" to 800 x 525 per frame to give the FPGA time to sync. This is to help prevent screen tearing when updating the display.

### Starting Skeleton
Our project started with a working project by Dr. Peter Jamieson, this includes: `vga_driver_to_frame_buf.v, debounce.v, vga_frame_driver.v, vga_frame.v, vga_driver.v`. This folder set up a display that refreshes a .mif file 60 times a second, and paints it on the screen. All these files still drive our display, but instead of driving a .mif file, it drives what we assigned in our game logic.

## Design

### FSM
Our FSM is located in our `game_renderer.v` file and drives all of our game logic.\

* LOAD_LEVEL grabs all of the level data from `level_settings.v` including enemy locations, movement, enemy speed, amount of coins, coin placements, player start position.
* WAIT_BLANK drives the motion logic of player and enemies, shifting their positions based off inputs from the GPIO controller and the instructions from `level_settings.v`
* DRAW drives the collision detection for walls, enemies, and coins. It then flags these collisions and then handles them back in WAIT_BLANK. This also sets a value to `wr_address` and `wr_data` for a particular pixel, sending a RGB value for a pixel to our `vga_frame.v` and `vga_frame_driver` to handle.
* NEXT_PIXEL increments the pixel location on the y axis
* NEXT_COLUMN resets `vy == 1'b0` and moves to the next column by incrementing `vx`. 
* SETTLE doesn't do anything, it provides an additional clock tick in the cycle as we noticed some screen tearing. This gives the FPGA time to "catch up" before continuing calculations.
* WAIT_VISIBLE holds the current image displayed on the screen until `frame_done == 1'b0` this is so multiple images aren't sent to the VGA in one frame.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a6598516-2947-4ac0-bdd5-15c8bbadedb2" alt="Game FSM diagram" width="600" />
</p>
<p align="center"><em>State diagram of the game FSM</em></p>


### File Hierarchy
The game is run by one main module, game_renderer.v (the FSM and game logic), which uses smaller helper modules for the level setup, tiles and walls, the player, enemies, coins, the death counter, pixel colors and the level skip buttons. All of the Verilog source is in the rtl/ folder, and the generated frame memory (vga_frame.v and image.mif) is in the ip/ folder. The design was built off of a skeleton by Dr. Peter Jamieson, the skeleton set the framework for a working display including the vga_driver_to_frame_buf.v, and a few helper modules to work debounce, a frame buffer, and a 640x480 display.

```text
vga_driver_to_frame_buf.v       (top module: clock, buttons, VGA pins)
├── debounce.v                  (class starter)
├── vga_frame_driver.v          (class starter: framebuffer, double buffer)
│   ├── vga_frame        x3     (class starter: frame memories)
│   └── vga_driver.v            (class starter: 640x480 VGA timing)
└── game_renderer.v             (FSM, game logic)
    ├── level_settings.v        (per-level setup: start spot, enemies, coins)
    ├── tile_walls.v            (pixel to tile, and automatic walls)
    │   └── level_rom.v  x5     (tile map lookup: current tile + 4 neighbors)
    ├── player_hitbox.v         (6x6 player square and its 4 wall strips)
    ├── enemy_unit.v     x12    (one enemy: patrol movement and hit box)
    │   ├── square_mover.v      (walks the enemy around a square path)
    │   └── enemy.v             (4x4 enemy hit box)
    ├── coin_layer.v            (the 4 coins of a level)
    │   └── coin.v       x4     (3x3 coin and its outline)
    ├── death_text.v            ("DEATHS: n" in a 3x5 pixel font)
    ├── pixel_color.v           (colors and the death fade)
    └── skip_buttons.v          (next/previous level buttons)
```

### Display
There are two main modules that work the display: vga_driver_to_frame_buf.v (which instantiates some helper modules), and level_rom.v that works layout for each level. First, the vga_driver_to_frame_buf.v file drives a 640x480, 60FPS display. Although, with our FPGA, we do not have enough on-chip memory to drive a 24-bit color on the display. So, it is broken down into a 160x120 picture instead to save memory: `address = (x/4) * 120 + (y/4);`.

Then, our level_rom.v file allows you to build levels with a simple encoder/decoder. The tile_walls.v file breaks the display further into a 20x15 tile map of 8x8 pixel squares, and asks level_rom.v what each tile is. Then, based off of the value of `reg [2:0] level`, a specific levels layout will be assigned to the tiles.

```verilog
case (letter)
    "F": tile = FLOOR;
    "S": tile = START;
    "E": tile = FINISH;
    "C": tile = CHECKPOINT;
    default: tile = BACKGROUND;
endcase
```

And then mapped out onto the 20x15 display with another case statement:

```verilog
else if(level == 3'd3) begin
    case(row)
        4'd0:  line = "....................";
        4'd1:  line = "....................";
        4'd2:  line = "....................";
        4'd3:  line = "....FFFFFFFFFFFF....";
        4'd4:  line = "....FFFFFFFFFFFF....";
        4'd5:  line = "....FFFFFFFFFFFF....";
        4'd6:  line = ".SSSFFFFFFFFFFFFEEE.";
        4'd7:  line = ".SSSFFFFFFFFFFFFEEE.";
        4'd8:  line = "....FFFFFFFFFFFF....";
        4'd9:  line = "....FFFFFFFFFFFF....";
        4'd10: line = "....FFFFFFFFFFFF....";
        4'd11: line = "....................";
        4'd12: line = "....................";
        4'd13: line = "....................";
        4'd14: line = "....................";
        default: line = "....................";
    endcase
end
```

From this, tile_walls.v finds the tile under each pixel (and draws a wall wherever a background tile touches a non-background tile), and pixel_color.v gives each tile type a color that is shown on the display.

### Player Movement & Wall Collision

The player is a 6x6 red square (drawn by player_hitbox.v), where `char_x` and `char_y` marks the top left position of the square. Movement happens in game_renderer.v's WAIT_BLANK state, once per frame, while the screen isn't being drawn. A 1-bit count flips every frame, and the player only moves when count == 1. That works out to 1 pixel every other frame, about 30 pixels per second. move[3:0] comes from the buttons (0 right, 1 left, 2 down, 3 up). Each direction moves 1 pixel if its button is pressed, the opposite button isn't, the player isn't at the screen edge, and that side isn't blocked.

#### Wall Collision
4 Wires come out of player_hitbox.v, `at_left_strip, at_right_strip`, and so on that works as a 1 pixel outline of the player. While DRAW paints the screen, if a pixel is a wall (from tile_walls.v) and inside one of those strips, it sets that side's flag:

```verilog
if (wall) begin
    if (at_left_strip)  block_left  <= 1'b1;
    if (at_right_strip) block_right <= 1'b1;
    ...
end
```

This stops the player movement.

### Enemy Movement and Collision

Each of the 12 enemies is its own enemy_unit.v, which holds its patrol position, its square_mover and its hit box.

#### Movement mode 1: patrol (levels 0, 1 and 3)

All enemies move together on the same every-other-frame beat as the player: WAIT_BLANK sends every enemy_unit a one-clock `e_step` pulse, and each one moves itself. Even enemies move one way and odd enemies (`ODD = 1`) move the opposite way, which gives the zig-zag look.

e_vert picks left/right (it changes x) or up/down (it changes y). e_speed is how many pixels they move per step.

Only enemy 0 is checked for bouncing, back in game_renderer.v. When it reaches e_right, the shared direction bit e_dir flips, and when it gets back to e_left, it flips again. Every other enemy just follows e_dir.

```verilog
// game_renderer.v
if (e_dir == 1'b0) begin
    if (e0_pos >= e_right)
        e_dir <= 1'b1;
...
// enemy_unit.v
e_x <= (e_dir ^ ODD) ? e_x - speed : e_x + speed;
```

That's why the distance between the bounds has to be a multiple of the speed. Otherwise enemy 0 skips past the bound.

#### Movement mode 2: square path (level 2)

Each enemy_unit has its own square_mover. It remembers which side of the square the enemy is on (dir: 0 top, 1 right, 2 bottom, 3 left) and how far along that side it is (step).

On each tick it adds speed to step. When it reaches the corner, step goes back to 0 and dir goes up by 1, which is a turn. It then turns that into an x/y position: corner + offset. Counter-clockwise is the same path flipped left to right.

Starting each enemy at a different dir/step spaces them out around the ring. Leaving one spot empty makes the gap. A mux in enemy_unit.v picks which position to draw: `d_x = square ? s_x : e_x`.

## Movement Mode 3 -- Random Movement
For the final level (`level == 3'd6`, displayed as Level 7), we use 21 independent enemies from `random_walk_enemy.v` instead of putting them on predetermined patrol paths. Each one has its own starting x/y coordinates and 16-bit seed, set in `game_renderer.v`.

Each enemy uses a linear feedback shift register (LFSR) to generate pseudo-random numbers without needing any extra hardware or a CPU:

```verilog
wire [15:0] next_rng = (rng >> 1) ^ (rng[0] ? 16'hB400 : 16'h0000);
wire [1:0] move_dir = (remaining == 3'd0) ? next_rng[1:0] : direction;
```

The two lowest bits choose one of four directions (right, left, down, up). The enemy attempts to move one pixel per movement tick and keeps that direction for six ticks before picking another one. Before moving, it checks that its entire 4x4 hit box stays inside the playable rectangle and doesn't overlap the start, checkpoint, or finish zones. If the move isn't legal, it stays in place until it can move again.

Giving the enemies different seeds and starting positions makes their paths look independent. The sequence is pseudo-random, though, so loading the level again restores the same initial positions and seeds. The hit signals from the walkers are combined with the other enemy hit signals, so the same collision logic works for this movement mode.

#### Collision

Collision happens in DRAW, the same "notes while painting" trick as walls. If the pixel being painted is both player and enemy, you got hit:

```verilog
if (character && enemy_body) hit_enemy <= 1'b1;
```

At the end of the frame, WAIT_BLANK sees `hit_enemy` and starts the death.

<p align="center">
  <img src="https://github.com/user-attachments/assets/283401f5-7d23-48b6-9fe2-6b3208a24857" alt="Player colliding with enemy closeup" width="500" />
</p>
<p align="center"><em></em></p>

### Coin Logic
Each level can have up to 4 coins, which are drawn in `coin.v`. `coin_layer.v` holds the locations of all the coins for a level. When the player outline overlaps with a coin, the DRAW state increments `coin_collected` and the coin is removed from the display. In order for a level to be finished, all coins must be collected, if there is any.

<p align="center">
  <img src="https://github.com/user-attachments/assets/575410df-df56-4bc2-b44d-88a7614d8781" alt="Level with coins full view" width="600" />
</p>
<p align="center"><em>A level with coins to collect before the finish</em></p>

### Death Counter
The death counter works essentially as a big text box, mapped into the top right corner of the screen (44x5 pixels, starting at x = 115, y = 2):
```verilog
wire in_box = (vx >= X0) && (vx < X0 + 8'd44) && (vy >= Y0) && (vy < Y0 + 8'd5);
```
This text box is then broken down into 11 slots, each a 4x5 pixel rectangle holding one character (a 3x5 letter plus a 1 pixel gap):
```verilog
wire [3:0] slot = dx[5:2];       // which letter (dx / 4)
wire [1:0] px = dx[1:0];         // column inside the letter, 3 = the gap
```
The first 7 characters hold "DEATHS:", the 8th is a space, and then based on the count of deaths, `deaths_h`, `deaths_t`, and `deaths_o` (hundreds, tens, and ones) will display a certain value, corresponding to the number of deaths the player has.
```verilog
4'd8: code = (hundreds != 0) ? hundreds : (tens != 0) ? tens : ones;
4'd9: code = (hundreds != 0) ? tens     : (tens != 0) ? ones : BLANK;
4'd10: code = (hundreds != 0) ? ones    : BLANK;
```
Each character is stored as a 15-bit picture (5 rows of 3 bits), and a pixel is turned on if its bit is 1:
```verilog
5'd2: glyph = 15'b111_001_111_100_111;   // the number 2
assign on = in_box && (px != 2'd3) && glyph[5'd14 - (py * 3 + px)];
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/431307c3-4d1f-4986-b408-bb43e02c24a4" alt="Death counter and goal zone" width="500" />
</p>
<p align="center"><em></em></p>

### Intermission Screen
When the player reaches the finish with all required coins and without hitting an enemy, `game_renderer.v` sets `show_intermission`. Instead of immediately loading the next level, the FSM keeps drawing frames but replaces the normal game pixels with pixels from `intermission_text.v`:

```verilog
wr_data <= show_intermission ? card_color : color;
```

The text module takes the upcoming level number and the x/y coordinates of the pixel being drawn. It selects three lines of text (the level title and two lines underneath it), centers each line based on its length, and draws each character using a 5x7 pixel font with a one-pixel gap. Each glyph is stored as 35 bits, similar to the smaller font used for the death counter.

While the card is on screen, player and enemy movement and collision checks are paused. `intermission_frames` increments in WAIT_BLANK once per frame, and after 90 frames (about 1.5 seconds at 60 FPS), the game loads the next level. The final level shows an ALL LEVELS CLEARED card before wrapping back to the first level. The debug level skip buttons bypass the card.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5fbc7d76-c716-4e62-9e0c-1c378ceefc50" alt="Intermission screen" width="45%" />
  <img src="https://github.com/user-attachments/assets/beb7fe60-b6e6-477b-971b-7956fda8cb4c" alt="Intermission screen" width="45%" />
</p>
<p align="center"><em>The intermission screen between levels</em></p>

### Checkpoints
Some levels contain green checkpoint tiles, represented by `C` in `level_rom.v` (tile value 3'd4). When the player reaches a checkpoint, we save a new respawn position so the player doesn't have to go all the way back to the start after dying.

During DRAW, we check whether the pixel at the center of the player is on a checkpoint tile:

```verilog
if (tile == 3'd4 && vx == player_center_x && vy == player_center_y)
    checkpoint_seen <= 1'b1;
```

In WAIT_BLANK, we only save the checkpoint if the completed frame had no enemy collision and the player isn't already dying. This way, touching a checkpoint and an enemy in the same frame won't save that checkpoint. The saved position is snapped to one pixel inside the 8x8 tile, centering the 6x6 player within it, and `checkpoint_active` is set.

Once the player's death fade finishes, the respawn position is selected using a mux:

```verilog
char_x <= checkpoint_active ? respawn_x : char_start_x;
char_y <= checkpoint_active ? respawn_y : char_start_y;
```

The checkpoint stays active for the rest of the level (or until another checkpoint is saved), but coins reset after each death, so they still have to be collected again. LOAD_LEVEL clears the checkpoint and restores the new level's normal starting position.

<p align="center">
  <img src="https://github.com/user-attachments/assets/27fec76a-8dd6-410e-9545-5a9b9460a8aa" alt="Level with middle checkpoint full view" width="600" />
</p>
<p align="center"><em>A level with a checkpoint in the middle</em></p>

### Adding New Levels
Levels are built from two pieces of data: a **map** (what the tiles look like) and **settings** (where the player, enemies and coins go). The map lives in `level_rom.v` and the settings live in `level_settings.v`, so in most cases you never have to touch the game logic in `game_renderer.v`. Everything uses the game's 160x120 pixel grid, and one tile is 8x8 pixels, so tile column `c` starts at `x = 8*c` and tile row `r` starts at `y = 8*r`.


**Step 1: Draw the map in level_rom.v**\
Add a new block before the final `else`. Each level is 15 rows of exactly 20 characters, one character per tile:

| Letter | Tile | Color |
|---|---|---|
| `.` | background (walls are drawn automatically around it) | lavender |
| `F` | floor | checkerboard |
| `S` | start zone | green |
| `E` | finish zone | green |
| `C` | checkpoint | green |

```verilog
// LEVEL 7 ====================================================
else if (level == 3'd7) begin
case (row)
    4'd0:  line = "....................";
    4'd1:  line = "....................";
    4'd2:  line = "....................";
    4'd3:  line = "....................";
    4'd4:  line = ".SSS.FFFFFFFFFF.EEE.";
    4'd5:  line = ".SSSFFFFFFFFFFFFEEE.";
    4'd6:  line = ".SSSFFFFCCFFFFFFEEE.";
    4'd7:  line = ".SSSFFFFCCFFFFFFEEE.";
    4'd8:  line = ".SSSFFFFFFFFFFFFEEE.";
    4'd9:  line = ".SSS.FFFFFFFFFF.EEE.";
    4'd10: line = "....................";
    4'd11: line = "....................";
    4'd12: line = "....................";
    4'd13: line = "....................";
    4'd14: line = "....................";
    default: line = "....................";
endcase
end
```
Walls between background and game tiles are handled by `tile_walls.v`, so you don't have to worry about this.


#### Step 2: Fill in the settings in level_settings.v
Add an additional case statement in level_settings.v, simply copy the format of the previous case statements, the description of what variables do what is listed below:

**Player start:** the top left corner of the 6x6 player. Put it inside an `S` tile.
```verilog
char_start_x = 8'd14; char_start_y = 8'd52;
```

**Coins (up to 4):** `L_C_ON` turns each coin on (bit 0 = coin 0). Each coin's x/y is the top left of its 3x3 square. Coins that are off still need a value (use 0).
```verilog
L_C_ON = 4'b0011;                         // coins 0 and 1 are used
L_C0_X = 8'd98;  L_C0_Y = 8'd42;
L_C1_X = 8'd114; L_C1_Y = 8'd66;
L_C2_X = 8'd0;   L_C2_Y = 8'd0;  L_C3_X = 8'd0; L_C3_Y = 8'd0;
```

**Enemies (up to 12):** `L_ON` turns each enemy on (bit 0 = enemy 0). Then pick one of the two movement modes.

*Mode 1, patrol (like levels 1, 3 and 4).* Every enemy moves back and forth between the same two bounds. Each enemy only gets its own **lane**.
```verilog
L_SQUARE = 1'b0;
L_VERT   = 1'b1;                   // 1 = up/down, 0 = left/right
L_SPEED  = 8'd2;                   // pixels per step
L_LEFT   = 8'd26; L_RIGHT = 8'd82; // the two bounds (y bounds when L_VERT = 1)
L_ON     = 12'b111111111111;
L_E0_LANE = 8'd34; L_E1_LANE = 8'd42; ...   // each enemy's x (or y when L_VERT = 0)
```
Even enemies start at `L_LEFT` and odd enemies start at `L_RIGHT`, which gives the zig-zag look. **`L_RIGHT - L_LEFT` must be a multiple of `L_SPEED`**, or the enemies step past their bound.

*Mode 2, square path (like level 2).* Enemies walk around a square. `L_SQ_X/Y` is the square's top left corner and `L_SIDE` is its side length. Each enemy gets a starting side (`DIR`: 0 top, 1 right, 2 bottom, 3 left) and how far along that side it starts (`STEP`). Spreading them out evenly and leaving one off makes the gap.
```verilog
L_SQUARE = 1'b1;
L_SQ_X = 8'd66; L_SQ_Y = 8'd42; L_SIDE = 8'd24;
L_CCW  = 12'b000000000000;           // 1 = that enemy goes counter-clockwise
L_E0_DIR = 2'd0; L_E0_STEP = 8'd0;
L_E1_DIR = 2'd0; L_E1_STEP = 8'd8;
...
```


#### Step 3: Let the game reach the new level
In `game_renderer.v`, raise the last level:
```verilog
parameter [2:0] LAST_LEVEL = 3'd7;
```
After the last level, `next_level` goes back to `3'd0`, and the skip buttons wrap around the same way.

#### Step 4: Add the intermission card (optional)
`intermission_text.v` shows a card before each level. It picks the text using `{upcoming_level, row}`, so level 7's three lines are `5'd28`, `5'd29` and `5'd30`:
```verilog
5'd28: begin line = "LEVEL 8                 "; length = 5'd7; end
5'd29: begin line = "YOUR FIRST LINE         "; length = 5'd15; end
5'd30: begin line = "YOUR SECOND LINE.       "; length = 5'd17; end
```
Each line is at most 24 characters, padded with spaces, and `length` is the number of real characters (used to center the text). The card's font has A to Z, 1 to 7, and `. , ' /`, but **no 8**, so "LEVEL 8" needs an `"8"` glyph added to the font first. Without a card entry, the card is just blank for 90 frames.

#### Step 5: Test it
Compile, then use the level skip buttons (KEY[1] next, KEY[2] previous) to jump straight to the new level. Check that the walls close the level in, the player starts inside the start zone, the enemies turn at the right spots, and that grabbing every coin and reaching the finish moves you on.

## Results
### What Works
### Resource Usage
### Improvements Along the Way

## Conclusion

## Citations
