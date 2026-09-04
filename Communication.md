
---

# 3. Game Mechanics

```md
# Game Mechanics

## Players

Each connected player receives a unique identity and controls one snake.

Players can see other connected players and their snakes in the same game.

## Movement

Player input is sent from the browser to the server.

The server processes the requested direction and updates the player's snake.

## Collision Detection

Collision detection is performed on the server.

The server checks collisions between:

- A snake and the game boundaries
- A snake and itself
- A snake and other snakes

This ensures that all players receive the same game result.

## Snake State

A snake contains information such as:

- Player identity
- Snake color
- Position
- Direction
- Body segments
- Alive/dead state

## Multiplayer Synchronization

After updating the game state, the server broadcasts the current state to connected clients.

This allows every player to see the same game world.