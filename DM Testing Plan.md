# ⛏️ Dungeon Miner — Testing Plan
## 1. Overview
This testing plan explains how I will test my game, Dungeon Miner, to make sure everything works correctly. It covers mining blocks, collecting materials, fighting monsters, and unlocking deeper levels. It also includes tests for things that could go wrong, like having a full inventory or running out of health. The goal is to make sure the game works properly and players can enjoy it without running into problems.

---
## 2. User Stories and Acceptance Criteria
### User Story 1
As a new player, I want to mine blocks, so that I can get materials and make better equipment.

**Acceptance Criterion 1**

- **Requirements:** The player must be able to break blocks using a pickaxe.

- **Purpose:** Make sure mining actually works.

- **Test Case:**

  - **a) Feature:** Mining blocks.

  - **b) Test:** Select the pickaxe and mine a block.

  - **c) Expected Result / Behavior:** The block disappears and the player collects the material.

  - **d) Automation Candidate:** Yes. A test could automatically check if the block disappears and the material is collected.

**Acceptance Criterion 2**

- **Requirements:** Materials must be added to the player's inventory.

- **Purpose:** Make sure collected items are saved correctly.

- **Test Case:**

  - **a) Feature:** Inventory.

  - **b) Test:** Mine several blocks and check the inventory.

  - **c) Expected Result / Behavior:** The correct materials appear in the inventory.

  - **d) Automation Candidate:** Yes. A test could check if the inventory count increases correctly.
### User Story 2
As a player, I want to fight monsters, so that I can survive while exploring the dungeon.

**Acceptance Criterion 1**

- **Requirements:** The player must be able to attack monsters with a weapon.

- **Purpose:** Make sure combat works.

- **Test Case:**

  - **a) Feature:** Player attacks.

  - **b) Test:** Walk up to a monster and attack it with a sword.

  - **c) Expected Result / Behavior:** The monster loses health when it gets hit.

  - **d) Automation Candidate:** Yes. A test could check if the monster's health decreases after an attack.

**Acceptance Criterion 2**

- **Requirements:** Monsters must lose health when attacked.

- **Purpose:** Make sure monsters can be defeated.

- **Test Case:**

  - **a) Feature:** Monster health.

  - **b) Test:** Attack a monster until its health reaches zero.

  - **c) Expected Result / Behavior:** The monster disappears or is defeated when its health reaches zero.

  - **d) Automation Candidate:** Yes. A test could check if the monster disappears after losing all its health.
### User Story 3
As an experienced player, I want to explore deeper levels, so that I can find better items and fight stronger enemies.

**Acceptance Criterion 1**

- **Requirements:** The player must complete the requirements before entering a deeper area.

- **Purpose:** Make sure players cannot skip levels.

- **Test Case:**

  - **a) Feature:** Level unlocking.

  - **b) Test:** Try to enter the next area before completing the current level.

  - **c) Expected Result / Behavior:** The next area stays locked until the player completes the requirements.

  - **d) Automation Candidate:** Yes. A test could check if locked areas stay inaccessible.

**Acceptance Criterion 2**

- **Requirements:** Deeper areas must contain stronger enemies and better materials.

- **Purpose:** Make sure the difficulty increases as the player progresses.

- **Test Case:**

  - **a) Feature:** Deeper dungeon levels.

  - **b) Test:** Unlock and enter a deeper area.

  - **c) Expected Result / Behavior:** The player finds stronger enemies and better materials than in earlier areas.

  - **d) Automation Candidate:** Yes. A test could check if the correct enemies and materials appear in each area.

---
## 3. Boundary and Edge Testing
### Boundary / Edge 1: Player Inventory
- **Requirements:** The inventory has a maximum capacity of 20 item slots.

- **Purpose:** Make sure the player cannot collect more items than the inventory allows.

**Test Case 1: Upper Boundary**

- **a) Upper Boundary:** 20 inventory slots.

- **b) Testing data used:** 19, 20, 21 slots.

- **c) Expected Result / Behavior:** The player can collect items up to 20 slots. Any additional item should not be added when the inventory is full.

- **d) Automation Candidate:** Yes. Automatically test inventory capacity.

**Test Case 2: Lower Boundary**

- **a) Lower Boundary:** 0 inventory slots filled.

- **b) Testing data used:** -1, 0, 1 slots.

- **c) Expected Result / Behavior:** The inventory starts empty, and the player can collect their first item. Negative inventory amounts should not be allowed.

- **d) Automation Candidate:** Yes. Automatically check inventory counts.
### Boundary / Edge 2: Player Health
- **Requirements:** The player starts with a maximum of 5 hearts and cannot have negative health.

- **Purpose:** Make sure health works correctly and the player gets a game over when health reaches zero.

**Test Case 1: Upper Boundary**

- **a) Upper Boundary:** 5 hearts.

- **b) Testing data used:** 4, 5, 6 hearts.

- **c) Expected Result / Behavior:** The player cannot have more than 5 hearts, even if they collect extra health.

- **d) Automation Candidate:** Yes. Automatically test the maximum health limit.

**Test Case 2: Lower Boundary**

- **a) Lower Boundary:** 0 hearts.

- **b) Testing data used:** -1, 0, 1 hearts.

- **c) Expected Result / Behavior:** When health reaches zero, the player gets a game over screen. Health cannot go below zero.

- **d) Automation Candidate:** Yes. Automatically test the game over condition.
### Boundary / Edge 3: Level Progression
- **Requirements:** The player must defeat the current area's boss before unlocking the next area.

- **Purpose:** Make sure players complete each area before moving deeper into the dungeon.

**Test Case 1: Upper Boundary**

- **a) Upper Boundary:** Boss defeated and next area unlocked.

- **b) Testing data used:** Boss health at 1, 0, and defeated.

- **c) Expected Result / Behavior:** The next area only unlocks after the boss is defeated. The player should not be able to enter while the boss is still alive.

- **d) Automation Candidate:** Yes. Automatically test the boss defeat and level unlock.

**Test Case 2: Lower Boundary**

- **a) Lower Boundary:** Boss has full health.

- **b) Testing data used:** Boss health at 0, 1, and full health.

- **c) Expected Result / Behavior:** The boss starts with full health and the next area stays locked until the boss is defeated.

- **d) Automation Candidate:** Yes. Automatically check the boss's health and the next area's locked status.

---
## 4. Automated Test List
The following tests would be good candidates for automation because they are repetitive and have clear rules.

| Test | Type of Automation | Why? |
| --- | --- | --- |
| Checking if mined materials enter the inventory | Repetitive | It can be tested every time a block is mined. |
| Checking inventory limits | Rule-based | The inventory should never go over its maximum capacity. |
| Checking monster health after attacks | Repetitive | The same test can be repeated with different attacks. |
| Checking if monsters disappear at zero health | Rule-based | Monsters should always be defeated at zero health. |
| Checking player health and game over | Rule-based | The game should show game over when health reaches zero. |
| Checking if new areas unlock after bosses are defeated | Repetitive | This can be tested for every boss and area. |
| Checking enemies and materials in deeper levels | High-volume | Many different enemies and materials can be checked across multiple levels. |
Automated testing would help find bugs faster and make sure important features keep working after updates. I would still manually test the game to make sure the controls feel good and the game is actually fun to play.
