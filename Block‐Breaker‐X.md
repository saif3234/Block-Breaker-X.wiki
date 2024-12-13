Welcome to the Block-Breaker-X wiki!
# Storytime
In the distant future, an enigmatic cosmic entity known as The Architect has stolen the Star Crystals, ancient treasures that maintain the galaxy's equilibrium. The Architect has hidden these crystals between layers of reinforced block grids in intergalactic space.

You, pilot of the Photon Paddle, are humanity's only hope. Your objective is to breach the Architect's defences, recover the Star Crystals, and restore peace to the cosmos using strong energy, an indestructible ball, and power-ups you will discover as you smash the blocks.


## Block creations
The blocks in the game are created using the create_blocks function.

### Function:  create_blocks 

![Screenshot 2024-12-13 184020](https://github.com/user-attachments/assets/be2d2fb4-1ea7-42c8-b690-8225a0697d4a)

1. Input Parameters:
* rows: Number of rows of blocks.
* cols: Number of columns of blocks.

2. Block Dimensions:

* block_width: Calculated by dividing the screen width (WIDTH) by the number of columns (cols).
* block_height: Fixed height of 30 pixels.

3. Block Spacing:

* A margin of 5 pixels is added between blocks for better visual separation. This is achieved by reducing both the width and height of each block (block_width - 5 and block_height - 5).

4. Placement:

Each block's position is determined by its row (row) and column (col) indices:
* X-coordinate: col * block_width (positions blocks horizontally in a row).
* Y-coordinate: row * block_height (positions blocks vertically across rows).

5. Block Initialization:

* For every combination of row and col, a Block object is created using its calculated x and y positions, along with its dimensions (block_width - 5 and block_height - 5).

6. Appending to List:

* Each block is appended to a list named blocks, which is returned by the function.

### Class: Ball

The ball in the game is created and controlled through the Ball class.

![Screenshot 2024-12-13 184146](https://github.com/user-attachments/assets/3ff5e9ee-a32c-4b6b-ab23-85cc3057b573)


1. Attributes:
* self.radius: The ball's size, set to 10 pixels.
* self.x and self.y: The initial position of the ball, set to the center of the screen (WIDTH // 2, HEIGHT // 2).
* self.dx and self.dy: The ball's velocity in the X and Y directions:
* dx: Randomly chosen as either -4 or 4 (ensures the ball starts moving left or right).
* dy: Set to -4, so the ball initially moves upward.
* self.color: The ball's color, set to red (RED).

### Movement (move Method):
This move method handles the ball's movement and its bouncing behavior:

![Screenshot 2024-12-13 184346](https://github.com/user-attachments/assets/8d6f05f6-3b4e-48ac-9809-1ff00131f9ff)


1. Updating Position:

* The ball's position (x, y) is updated on each frame by adding the velocity (dx, dy) to its current position.

### Collision with Walls:

* Left/Right Wall: If the ball's x coordinate goes beyond the screen's bounds (x <= 0 or x >= WIDTH), its horizontal velocity (dx) is reversed.
* Top Wall: If the ball's y coordinate goes beyond the top boundary (y <= 0), its vertical velocity (dy) is reversed.
* Bottom of the Screen: There is no logic here to handle the bottom boundary, as that is managed in the main game loop (ball resets if it falls off).


## Drawing the Ball (draw Method) and Rendering the Ball:

![Screenshot 2024-12-13 184634](https://github.com/user-attachments/assets/ce3cf048-7aad-48f2-bc04-b73b36b7ff37)

* It uses pygame.draw.circle to draw the ball on the screen.
* The ball's position (self.x, self.y), color (self.color), and radius (self.radius) are used to define its appearance.

# Interactions in the Game

### Collision with Paddle:

* Detected in the main game loop. If the ball hits the paddle, its vertical direction (dy) is reversed.

### Collision with Blocks:


* Detected in the main game loop. If the ball hits a block, the block is marked as destroyed, and the ball's vertical direction (dy) is reversed.

### Ball Reset:

* If the ball falls below the screen (i.e., ball.y > HEIGHT), it is reset to the center of the screen (x = WIDTH // 2, y = HEIGHT // 2), and the player loses a life.


# Initial state, final result and what we were hoping for

This is the initial state of the game
![Screenshot 2024-12-11 141201](https://github.com/user-attachments/assets/0ec14864-734f-4131-a98a-919b4436c9e7)

This is the final result

![Screenshot 2024-12-13 134835](https://github.com/user-attachments/assets/1d2903be-3883-4bdc-9742-c601d396526a)


What we were hoping that our game would look like this game

![Breakout Recharged](https://github.com/user-attachments/assets/4fabac04-b5f1-4c9d-bb16-bf6c62881e1e)

# Black Box Testing Grids
![Screenshot 2024-12-13 134740](https://github.com/user-attachments/assets/f271b195-fe73-4236-ae90-59b31a394e67)
