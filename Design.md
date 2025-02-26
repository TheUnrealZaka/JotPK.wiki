# Design

## Narrative Structure

**Journey of the Prairie King** transports players to a Wild West, where the Prairie King needs to get to his fiancé.


## Level Analysis

The game is structured around **13 distinct rooms**, each crafted to escalate in difficulty and challenge. Every room is designed with a unique layout and enemy configuration to keep the gameplay fresh and engaging.

**Room Breakdown:**
- **Rooms 1-4:**  

  - *Objective:* Introduce basic controls and enemy types.

  - *Enemies:* Orcs, Ogres and Spikeballs with predictable movement patterns (except Spikeballs).  

  - *Power-Ups:* Basic upgrades such as rapid fire, basic boots and bullets.

- **Room 5 (Boss Room):**  

  - *Objective:* Challenge a cowboy and fight him across a river.

  - *Boss:* A cowboy trying to get away from the Prairie King.

  - *Mechanics:* The cowboy will attack from side to side using a wooden wall to cover himself.

- **Rooms 6-8:**  

  - *Objective:* Increase intensity with more enemies (their speed is also increased).

  - *Enemies:* Introduction of agile foes like Evil Butterfly, Mushroom.

  - *Power-Ups:* Enhanced weaponry, speed boosts and bullets.

- **Room 9 (Boss Room):**  

  - *Objective:* Challenge the earlier cowboy and fight him across a river again but more difficult.

  - *Boss:* A cowboy trying to get away from the Prairie King. 

  - *Mechanics:* The cowboy will attack from side to side using a wooden wall to cover himself as before but he will be faster, running and shooting.

- **Rooms 10-12:**  

  - *Objective:* Prepare players for the climax by using faster enemies alongside slow ones but in more quantity.

  - *Enemies:* Introduction of Mummies and Imps.
  
- **Room 13 (Boss Room):**  

  - *Objective:* Challenge the final boss, Fector, to get a pure heart that keeps him "alive", to gift it to the Prairie King's fiancé.

  - *Boss:* A vampire-like boss that wants to use the Pure Heart to keep living.

  - *Mechanics:* Movement is not restricted in this stage, and it's more difficult than the Cowboy. He can fire directly at the player or fire in eight directions. As his health decreases, he starts summoning extra enemies.

## Gameplay Mechanics

**Core Mechanics:**
- **Twin-Stick Control:**  

  - One stick (or set of keys) handles movement while the other independently aims and fires in any direction.
  
- **Enemy Interactions:**  

  - Enemies spawn in waves, each with distinct behaviors. Standard foes follow simple paths while advanced enemies may exhibit faster attacks.

  - Collision events trigger the death of the player and visual effects (e.g., sparks, explosion animations).

- **Power-Up System:**  

  - **Types:** Speed boost, rapid-fire, bullet damage, different items with their characteristics, and extra lives.

  - **Function:** Collecting power-ups not only enhances the player's offensive and defensive capabilities but also strategically alters gameplay dynamics during critical moments.

- **In-Game Store:**  

  - Allows players to spend collected coins on permanent upgrades or extra lives, adding a strategic resource management layer.

- **Event Handling:**

  - **Spawn Events:** Timed and situational triggers that introduce enemies and power-ups.

  - **Collision Events:** Detect interactions between player projectiles, enemy hits, and environmental obstacles.

## Controls

The game supports both keyboard configurations, ensuring a responsive and intuitive experience:

- **Keyboard Controls:**

  - **Movement:** `W`, `A`, `S`, `D` keys control the player’s directional movement.

  - **Shooting:**  `↑` `←` `↓` `→` keys control the bullets's direction.

  - **Power-Up Activation:** `Space` allow use of collected power-ups (if an item is collected and the player already has an item in their inventory, the former would be consumed).

<br>

---

> **Note:** The design details outlined here aim to create an engaging, balanced experience that challenges players while rewarding skillful play. All gameplay mechanics and level designs are subject to iterative testing and refinement as the project progresses.
