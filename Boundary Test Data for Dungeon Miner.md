# **Keion Banks**

12/4/2026

# **Boundary Test Data**

## **Logic Point A: Player Health**

The game needs to make sure the player's health stays within the correct limits.

| Boundary Input | Test Data | Expected Outcome |
| ----- | ----- | ----- |
| Health below 0 | HP \= \-10 | Health should stop at 0 and trigger Game Over. |
| Health exactly 0 | HP \= 0 | Player should trigger Game Over. |
| Health above maximum | HP \= 110 (max 100\) | Health should not exceed 100\. |

## **Logic Point B: Mining and Inventory**

The game needs to make sure players can only mine valid blocks and collect materials correctly.

| Boundary Input | Test Data | Expected Outcome |
| ----- | ----- | ----- |
| Unmineable block | Player tries to mine bedrock | Display "Block is not mineable." |
| Full inventory | Inventory \= 20/20 slots | Player cannot collect additional items until space is available. |
| Empty inventory | Inventory \= 0 items | Player should be able to collect materials normally. |

## **Logic Point C: Dungeon Progression**

The game needs to make sure players unlock areas correctly and cannot progress without defeating bosses.

| Boundary Input | Test Data | Expected Outcome |
| ----- | ----- | ----- |
| Boss not defeated | Boss HP \= 50 | The next area should remain locked. |
| Boss defeated | Boss HP \= 0 | The next area should unlock. |
| Maximum dungeon depth | Depth \= 10 (max 10\) | Trigger the final Dungeon King encounter instead of unlocking another regular area. |

## **Quick Reflection**

**1\. Which logic point feels most fragile?**

Dungeon progression because the game needs to make sure players defeat bosses before unlocking new areas.

**2\. What will I need to watch out for when coding this?**

I need to make sure health never goes below zero, inventory doesn't exceed its limit, and players cannot skip bosses.

**3\. Which boundary case surprised me?**

When a player's inventory is full and they try to collect more materials.

