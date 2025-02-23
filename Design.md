# Design

## Narrative Structure

**Journey of the Prairie King** transports players to a mythic Wild West where honor, destiny, and a forgotten crown collide. Once a revered ruler, the Prairie King was overthrown by a band of ruthless outlaws and supernatural foes. Now, he embarks on an epic quest to reclaim his kingdom, restore justice, and uncover ancient secrets hidden deep within the untamed frontier.  
Key narrative elements include:
- **A Fallen Monarch:** The protagonist’s journey from disgrace to redemption.
- **Mystical Western Legend:** Incorporation of folklore and myth, with supernatural enemies and enchanted power-ups.
- **Conflict and Rivalry:** A battle against various foes, from quick-draw bandits to a formidable final boss, each symbolizing the corruption of the old order.

## Level Analysis

The game is structured around **10 distinct rooms**, each crafted to escalate in difficulty and challenge. Every room is designed with a unique layout and enemy configuration to keep the gameplay fresh and engaging.

**Room Breakdown:**
- **Rooms 1-3:**  
  - *Objective:* Introduce basic controls and enemy types.  
  - *Enemies:* Standard bandits with predictable movement patterns.  
  - *Power-Ups:* Basic upgrades such as rapid fire and temporary shields.
  
- **Rooms 4-7:**  
  - *Objective:* Increase intensity with environmental hazards (e.g., saloon doors, cacti, broken wagon parts) that double as collision obstacles.  
  - *Enemies:* Introduction of agile foes and long-range attackers.  
  - *Power-Ups:* Enhanced weaponry and speed boosts.
  
- **Rooms 8-9:**  
  - *Objective:* Prepare players for the climax by mixing varied enemy types in tight, maze-like settings.  
  - *Enemies:* Combination of earlier foes with erratic movement patterns and increased aggression.
  
- **Room 10 (Boss Room):**  
  - *Objective:* Culminate the challenge with a dramatic boss fight.  
  - *Boss:* A towering, heavily armed outlaw leader whose attacks require pattern recognition and precise dodging.  
  - *Mechanics:* Multiple phases with evolving attack patterns, demanding mastery of the game’s controls and power-up management.

## Gameplay Mechanics

**Core Mechanics:**
- **Twin-Stick Control:**  
  - One stick (or set of keys) handles movement while the other independently aims and fires in any direction, promoting fluid, simultaneous navigation and shooting.
  
- **Enemy Interactions:**  
  - Enemies spawn in waves, each with distinct behaviors. Standard foes follow simple paths while advanced enemies may exhibit evasive maneuvers or coordinated attacks.
  - Collision events trigger health deductions and visual effects (e.g., sparks, explosion animations).

- **Power-Up System:**  
  - **Types:** Speed boost, rapid-fire, temporary shield, and extra lives.
  - **Function:** Collecting power-ups not only enhances the player's offensive and defensive capabilities but also strategically alters gameplay dynamics during critical moments.

- **In-Game Store:**  
  - Allows players to spend collected coins on permanent upgrades or temporary boosts, adding a strategic resource management layer.

- **Event Handling:**  
  - **Spawn Events:** Timed and situational triggers that introduce enemies and power-ups.
  - **Collision Events:** Detect interactions between player projectiles, enemy hits, and environmental obstacles.
  - **State Changes:** Transitions between level phases (e.g., mini-boss activation, environmental hazards triggering) are managed via in-game events that adjust difficulty dynamically.

## Controls

The game supports both keyboard and gamepad configurations, ensuring a responsive and intuitive experience:

- **Keyboard Controls:**
  - **Movement:** `W`, `A`, `S`, `D` keys control the player’s directional movement.
  - **Aiming & Shooting:**  
    - Mouse controls the aiming direction.
    - Left mouse button fires projectiles.
  - **Power-Up Activation:** Specific keys (e.g., `Space` for shield activation) allow immediate use of collected power-ups.
  
- **Gamepad Controls:**
  - **Left Analog Stick:** Moves the player across the room.
  - **Right Analog Stick:** Aims independently of movement.
  - **Triggers/Buttons:**  
    - Right trigger fires the primary weapon.
    - Left trigger activates special abilities or power-ups.
  
- **Customizability:**  
  - Control mapping is configurable to accommodate personal preferences, ensuring accessibility and comfort for all players.

---

> **Note:** The design details outlined here aim to create an engaging, balanced experience that challenges players while rewarding skillful play. All gameplay mechanics and level designs are subject to iterative testing and refinement as the project progresses.
