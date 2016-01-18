### Boss Background and Behaviour
- Boss used to be "Guardian of the Forest"
- Driven mad by unknown evil powers
- Does not eat or drink (or poop)
- Daytime
  - Hides in its lair
  - Does not initiate combat
- Nighttime
  - Destroys surrounding forest areas (broken trees, slash marks, dead animals, footprints)
  - Will initiate combat (X% chance)
- Leaves forest during new moon and ravages nearby villages (lose condition)
- Movement algorithm
  - Leaves lair at nightfall
  - Move through the map randomly, destroying things
  - Head towards lair using shortest path when sun rises
  - Once in lair, hides until nightfall

### Scene Environment and Generation
- Parts of a scene
  - Lair (optional)
  - Available items
  - Permanent environmental features (plants/animals, rivers, mountains, swamps, etc.)
  - Clues (footprints, dead animals, damage to scenery, etc.)

### Gameplay Flow
1. Player arrive at entrance to forest just before sunset (5pm).
2. As night falls on the first night, the boss starts roaming and leaving clues.
3. The player avoids the boss during the time and explores the map, picking up useful equipment and trying to find the lair.
4. After locating the lair, the player can prepare for a daytime strike on the boss.
5. Alternatively, the player can choose to go after the boss directly during the night. The fight is more difficult but the player does not need to locate the lair, which might be difficult.

Notes:
- The game starts with the player being weak but gradually getting stronger, then attempting to defeat the boss. Time limit gives a feeling urgency to the gameplay.
- we want to discourage the player from trying to take on the boss so early (and during the night). The boss should be sufficiently strong at this point that the player is unlikely to win a fight on the first few nights.
  - Boss has a nighttime bonus, player has nighttime penalty to stats
- we want to encourage exploration in this game. Finding the lair offers the player a way to reliably find the boss (boss always hides in lair during daytime) and have the best chance of defeating it (daylight bonus for the player).
  - Boss has daytime penalty to stats, player has daytime bonus
  - Boss cannot escape if cornered in its lair?
- The lair can only be located by searching a scene. There is only one lair in the game and the player only has a 30% chance of revealing the lair with each search action (in the correct scene). The lair's location can be deduced by the frequency of clues and the directions of footprints in the surrounding scenes. No direct in-game hints will be provided.

### Tracking
- Tracking has two purposes
  1. Locate the lair so the player can attack the boss at a later time
  2. Locate the boss for immediate combat
- Tracking depends on clues. The interpretation of clues is entirely up to the player. I.e. you can be totally wrong and never find the boss.
- Two types of clues:
  1. Directional
    - Point in the direction of the boss' movement
    - e.g. footprints
  2. Nondirectional
    - No hints about the movement direction of the boss, only hints at its presence
    - e.g. broken trees, slain animals
- Nondirectional clues indicate the boss' presence, areas closer to the lair would logically contain more clues.
- Directional clues indicate the boss' movement, following a fresh trail will lead the player to the lair eventually.
- The player should use clues and the boss' behaviour pattern to locate the lair or the boss itself.
- Clues are left frequently, but not always.

#### Clues
- Idea: instead of having a separate Clue object when a clue is created by the boss, modify the existing Clue object in the scene if any
  - E.g. The first time the boss leaves footprints will cause a FootprintClue object to be added to the scene's Clue list. Later footprints will modify the first FootprintClue object, maybe incrementing a couple and causing a new descriptive message to be output.
  - Reason: if we have ten sets of footprints in a scene, we want to describe them as "You see footprints in every direction, but the most recent ones seem to be pointing East." instead of ten lines of "You see a set of footprints pointing X."
- List of clues
  - Footprints (directional)
  - Broken Trees
  - Slain animals

### Combat
- The game progression mainly serves to increase the player character's combat effectiveness since the player must defeat the boss in combat to win.
- Currently just a very simple system, we can completely overhaul combat with relatively little effect on other parts of the game

#### Alternative Combat #1: Cards/Rock-Paper-Scissors
- Rips off Guild of Dungeoneering
- Combatants have decks of cards representing combat actions
- Each round, each player picks one card out of their hand and the effects are determined by the interaction of the two cards

#### Alternative Combat #2: Action Points
- Rips off Fallout (VATS)
- The player has a limited number of Action Points.
- Each combat action uses up a number of Action Points.
- Action points will recharge once the enemy has taken its turn.

#### Alternative Combat #3: Timed
- Rips off Tales of Phantasia
- Each combat action takes a certain number of time units to complete
- Once an action is completed, the player can choose to execute another combat action
- Allows different play styles (lots of short actions vs a few long actions)
- Has a more realtime feel than the Action Points system

#### Graphical Combat: Real Time
- Rips off Dragon Ball Z: Goku Gekitōden for the Gameboy
- Square box within which the player and an enemy can fight it out in real time
- Requires switching over to a graphical interface (not ASCII)