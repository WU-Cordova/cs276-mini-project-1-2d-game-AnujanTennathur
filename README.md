# [Sprite Flight]

## Play the Game
**Unity Play Link**: [https://play.unity.com/en/games/8758332f-1cb0-4647-b3e8-675eff111ec4/sprite-flight]

## Game Overview
[Sprite Flight is a game in which objects are floating and ricocheting off the four-sides surfaces at different/increasing speeds, and you are guiding a small spacecraft that is trying to avoid these flying objects. The goal of the game is to avoid the hex-shaped flying objects for as long as possible. The “score” is displayed at the top of the screen. The score increases the longer the player “survives,” or avoids the flying objects. Importantly, the player must stay within the bounds of the game, and hitting one of the four edges also results in the termination of the game. ]
### Controls
- [Mouse → Click and drag to move around, directionally point mouse and emphasize speed and momentum by dragging the mouse]

### How to Play
[The game is immediately triggered by opening the link and clicking play. The game starts and you must try to avoid the incoming flying objects as you control the aircraft. Do not get hit, and do not hit one of the corners. Survive for as long as possible. Once you get out, meaning you hit a corner or you get hit by an object, then the game is over, and you are prompted to restart.]

## Base Game Implementation

### Completion Status
- [x] Player movement and controls
- [x] Obstacle spawning system
- [x] Collision detection
- [x] Score system
- [x] Game over state

All tutorials complete

### Known Bugs
- No Known Bugs

### Limitations
- I purposefully made this game more challenging. It is harder to move the aircraft, the aircraft is bigger, and the objects are moving way faster. 
- The challenge makes the player more inclined to keep trying.
- Realistically, in my version of the game, any score over 100 is a great score.

## Extensions Implemented

### 1. [Create a Cohesive Color Scheme] (2 points)
**Implementation**: [Used a color palette generator to match colors based on overall feel and scheme.]
**Game Impact**: [Clearly marks boundaries, objects, and other features so that the player is not confused and the game is also more visually appealing.]
**Technical Details**: [Changes to color of different game objects depending on scheme and relation of game object to color scheme.]
**Known Issues**: [None]

### 2. [Increase Difficulty Over Time] (5 points)
**Implementation**: [Made changes within Unity project in order to make the game more challenging.]
**Game Impact**: [Increases the speed of flying objects to be avoided, making the player have to be more and more skillful as the game progresses.]
**Technical Details**: [Changes to bounciness level of flying objects.]
**Known Issues**: [None]

### 3. [Destroy the Borders on Game Over] (4 points)
**Implementation**: [Made changes within Unity project & code in order to make the borders “destroyed” when the game ends.]
**Game Impact**: [Makes the end of the game more clear and dramatic, as the borders are gone and the sprite is also destroyed.]
**Technical Details**: [Borders disappear when the game is “over” either by hitting an object or a border.]
**Known Issues**: [None]

### 4. [Animate the Booster Graphic with Audio] (6 points)
**Implementation**: [Added a booster flame to the player controlled aircraft that shows up whenever the player is actively clicking/dragging, and also added audio to it.]
**Game Impact**: [Creates a more immersive feel with a booster flame to mark acceleration, and also gives audio.]
**Technical Details**: [Audio and booster flame added.]

### 5. [Add Ambient Background Particles] (4 points)
**Implementation**: [Created a particle game object that emits particles during gameplay.]
**Game Impact**: [Creates an immersive feel where the particles make the game more realistic and aesthetically pleasing.]
**Technical Details**: [Particle game object emits particles on the screen during gameplay.]
**Known Issues**: [None]

**Known Issues**: [None]

Total Extensions Points: 21 Points

## Credits
- [Credit sources for Sounds: Unity provided Audio used for gameplay]

## Reflection
**Total Points Claimed**: [Base: 80% + Extensions: 21% = 101%]
**Challenges**: [The most challenging aspect of making this game was navigating around Unity, especially when I tried doing things without constantly looking at the guide. Also, another challenge was trying to balance challenge and playability. I personally like games that are extremely difficult, but not all players will like that, so I had to account for this.]
**Learning Outcomes**: [I learned how to create basic interactions between game objects in Unity, learned how to effectively navigate around Unity, how to utilize Prefabs, different ways to control physics, and basic C# coding that allows for these interactions and for the game to effectively run]

## Development Notes
[As mentioned earlier, I made my version of this game more challenging than other versions due to personal preference. Any score over 100 is a great score.]

