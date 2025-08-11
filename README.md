# Road Crossing Game

## Overview  
A simple arcade-style game written in Python using the `turtle` graphics library.  
You control a turtle trying to cross a busy road without getting hit by cars.  
The faster you progress, the faster the cars move, increasing the challenge.

---

## How to Play
- **Controls**:  
  Press the **Up Arrow** key to move the turtle forward.  
- **Goal**:  
  Reach the top of the screen without colliding with a car.  
- **Scoring**:  
  Each successful crossing increases your level and the car speed.
- **Game Over**:  
  If a car hits you, the game ends and "GAME OVER" is displayed.

---

## Game Flow

1. **Start**  
   The turtle (`Player`) begins at the bottom center of the screen.

2. **Car Generation**  
   `CarManager` periodically spawns cars at random vertical positions on the right side of the screen, moving left across the road.

3. **Movement & Input**  
   - You can only move upward in increments.  
   - Cars continuously move from right to left, with speed increasing each level.

4. **Collision Detection**  
   If the distance between the player and any car is less than 23 pixels, the game ends.

5. **Level Up**  
   - When you reach the top of the screen (`y > 280`), your level increases, cars get faster, and the turtle is reset to the starting position.

---

## File Structure

### `main.py`  
The entry point:
- Sets up the game screen and title.
- Creates the player, scoreboard, and car manager.
- Contains the main game loop that updates the screen, spawns/moves cars, checks for collisions, and handles level progression.

### `player.py`  
- Defines the **Player** class (inherits from `turtle.Turtle`).
- Handles movement upward and resetting to the start after reaching the goal.

### `car_manager.py`  
- Defines the **CarManager** class.
- Spawns cars at random vertical positions and moves them across the screen.
- Increases car speed each time the player levels up.

### `scoreboard.py`  
- Displays the current level.
- Updates the score when the player levels up.
- Shows a "GAME OVER" message on collision.

---

## How It Works Internally
1. The **main loop** in `main.py` runs continuously with a `time.sleep(0.1)` delay for pacing.
2. Each loop:
   - Updates the screen.
   - Randomly creates a new car (1-in-6 chance per frame).
   - Moves all cars.
   - Checks for player–car collisions.
   - Checks if the player reached the finish line and, if so, increases the score and speed.
3. The **Scoreboard** updates whenever the player completes a crossing.
4. The game stops when a collision is detected.
