**“Fall, Let us Ascend”
Game Design Document**
======================

$$E = mc^2$$

_"Yet again war ravages the land. This era is marked by turmoil but also by opportunities for those brave enough to seize them."_

_Fall, Let Us Ascend Again_ is a turn-based RPG with rich visual novel elements, set in a war-torn country. As a young man living in a border village, you're thrust into the chaos when the conflict reaches your doorstep, forcing you to join the city's militia. Navigate through gripping battles, strategic decisions, and profound narrative moments that will shape your military career and relationships.

In this immersive experience, your choices will determine the protagonist's personality, alliances, and ultimate fate.


## **Overview**

### **Summary**

Turn-Based VR is an Turn-based RPG. You play as a young man advancing in his military career and making life choices. The game has a turn-based combat system and it's played solely on iron man's mode, each death a restart, carrying over points to the next run.


### **Game fact sheet**

- **Genre:** _Turn-based RPG with Visual Novel elements_

- **Game engine:** _Unity (URP Pipeline)_

- **Platforms:** _PC_****


## **Gameplay**

The game is played in three different modes: Map mode, Scene mode, and Combat mode.


#### **Map Mode**

The Map mode enables players to navigate through different zoom levels, selecting regions, places, and specific sites. Left-click selects locations and zooms in on them, while right-click deselects and zooms out. Grayed-out locations indicate no available scenes.


#### **Scene Mode**

Scene mode focuses on the narrative and character interactions, using visual novel elements to provide the storytelling. In this mode, players will experience detailed scenes with narrations and dialogues. The scenes are designed to develop the protagonist personality, with frequent interactive choices that allow players to influence the direction of the story and the protagonist's personality traits.


#### **Combat Mode**

Combat mode engages players in turn-based combat sequences. This mode focuses on strategic gameplay, where players must use tactics to overcome their opponents. The player and npc’s attributes are used in combat to define damage, health, hit chance, crit chance and the battle stamina. Personality traits will also influence some combats, giving players dialogue options to influence its outcome.


#### **Game Flow**

The game begins with a character creation screen. The player receives an amount of points to spend on character development, points can be distributed in character attributes, personality traits, and items. After the character creation, the game moves to an introduction scene, establishing the world setting.

Following the game introduction scene, the player is taken to the map screen. A short tutorial introduces the map system and guides the player to start the next scene.

This scene serves as a tutorial explaining how the scene system works. It presents the player with choices that affect the protagonist's personality traits and relationship status with other characters.

Afterwards the player is taken back to the map, the pointer in the Timeline indicator on the map UI advances and a short explanation on the Chapter Timeline system is presented.

In the following scene, a choice option allows the player to accept or refuse a combat. The combat is designed to be a tutorial for the game combat system.

After this scene the game goes back to map mode, allowing the player to select any available location and play its scenes. Some scenes will unlock new ones after their conclusion, progressing the game.


## **Game Systems**

### **Map System**

The map system in the game is designed to provide players with a detailed and immersive navigation experience through different zoom levels:

1. **Continental View**: Upon entering the map screen, players will see the entire game continent. This satellite-level view displays the vast landscape, including major regions such as kingdoms, nations, and large territories. Players can select a specific region to explore further by left-clicking with the cursor.

2. **Regional View**: Selecting a region in the Continental View zooms the camera closer, revealing a more detailed view of the chosen area. At this level, players can see various places within the region, such as cities, villages, and castles. This view allows players to understand the layout and key locations within each region. Right-clicking anywhere on the map will deselect the current location and move the camera back to the Continental View.

3. **Local View**: By selecting a place in the Regional View, the camera zooms in even further to provide a detailed view of the specific location. This level includes individual sites like houses, markets, castle walls, lord halls, caves, and forests. Right-clicking anywhere on the map will deselect the current location and move the camera back to the Regional View. Locations without available scenes at that moment will be grayed out.

Navigating the map is intuitive, with locations selected by left-clicking with the cursor. Right-clicking anywhere on the map will deselect the current location and move the camera back to the previous zoom level, except in the Continental View, where no further zooming out is possible. Locations that do not have any available scenes at that moment are intractable but will be visually grayed out.

When a location with available scenes is clicked, a list of scenes that will take place at that location will be displayed in the game’s UI. Alongside each scene, the characters involved will also be shown. This system ensures players can easily navigate, select, and engage with the content available in the game world.

The seamless transition between these views ensures that players can easily navigate the game world and find points of interest. The map system enhances the exploration experience, providing a comprehensive understanding of the game's geography and the importance of each location.****


### **Scene System**

The Scene System is designed to deliver an immersive narrative experience through detailed scenes, many interactive choices and character interactions. This system forms the core of the game's storytelling, leveraging visual novel elements.

**Structure**

1. **Narration:** Each scene is narrated in a third person-limited style with sensory descriptions that set the atmosphere and context.

2. **Character Interactions:** Scenes feature substantial dialogue between characters, revealing their personalities, motivations, and emotions. Interactions are designed to be dynamic, often involving multiple characters in conversation.

3. **Choice-Driven Dialogue:** The main character primarily speaks during choice sections, allowing players to project their own personality onto the character.

4. **Interactive Choices:** Players are frequently presented with choices for what the main character will say. Most of the choices have a low impact on how the story unfolds, only changing the direct outcome of the conversation. These choices influence the protagonist's personality traits, which are categorized into Ambitious, Pragmatic, Bold, Altruistic, Diplomatic, and Rebellious, they can also influence the protagonist's relationship stats with npcs.

**Visuals**

Scenes are presented from a side-on perspective, akin to a traditional 2D side-scrolling view. Characters are displayed in full or three-quarter view, standing on a shared ground lane.\
The backgrounds are detailed in layers, using a parallax effect to create depth. Foreground elements, like flowers or fences, move slightly as the scene pans or shifts, enhancing the three-dimensional feel.

The dialogue text is presented in a speech bubble that appears above the speaking character's head. Narration text is displayed in a dialogue box at the bottom of the screen.

**Implementation**

The scene system utilizes the Naninovel extension for Unity, enabling the creation of visual novel elements within the game. This integration allows for complex narrative structures, branching dialogues, and rich visual storytelling.****


### **Combat System**

The combat is played in a standard turn-based system, designed to be deadly for both players and npcs. Players are incentivized to prepare for each combat and save their stamina, some combats will be heavenly disadvantageous for the player motivating them to take different routes and force moral dilemmas. 


#### **Attributes**

In battles each character is defined by a set of core attributes. These attributes play a crucial role in determining the outcome of battles and the effectiveness of its various actions.

1. **Vitality:** Represents the character's overall health and endurance. It determines the maximum health points (HP) a character can have, influencing their ability to withstand damage and survive longer in combat.

2. **Strength:** Strength measures the character's physical power and capacity to deal melee damage. It influences the amount of damage dealt with melee attacks and the weight of equipment the character is able to carry to battle.****

3. **Dexterity:** Reflects the character's agility and accuracy. It impacts the character's ability to successfully hit enemies in combat and improves dodging and evasion capabilities.****

4. **Vigor:** Indicates the character's stamina and energy levels. It determines the maximum stamina points (SP) a character can have, affecting their ability to perform actions without becoming fatigued.****

5. **Finesse:** Encompasses the character's precision and skill in landing critical hits. It increases the likelihood of performing critical strikes and bypasses the opponent's armor.


#### **Actions**

Each participant in the battle has an action bar that fills up over time, once the action bar is filled its character takes the initiative and can realize an action. There are three kinds of actions; Equipment Moves, Battle Skills and Recovery Moves, they can either be of the offensive or defensive kind.

1. **Equipment Moves:** Actions tied to the character gear.\
   _E.g., Short Sword (Straight Slash, Quick cut, Over the head attack)_

2) **Battle Skills:** Combat actions learned through events in the game. \
   _E.g., feint, riposte, deflect, disarm._

3. **Recovery Moves:** Skills to recover the character stamina and remove negative status.\
   _E.g., Rest, Breathe Deep._

**Offensive & Defensive actions**

Offensive actions require the character to select one or more different characters who will be the action target, then succeed on a to-hit test. If the test is successful the action effect is applied either inflicting damage or a debuff. Defensive actions are always successful, immediately applying its effect.


#### **Hit & Evasion System**

The Hit & Evasion system in "Fall, Let Us Ascend Again" is designed to provide a dynamic and strategic layer to combat, ensuring balanced progression and meaningful decision-making. This system calculates the likelihood of an attack successfully hitting its target based on a combination of factors including base weapon accuracy, Dexterity attributes, action-specific modifiers, and various status and equipment effects.

**Base Hit Chance**Each weapon in the game has a predefined base hit chance that reflects its inherent accuracy. This value ranges between 0 and 1, representing a percentage from 0% to 100%. For example, a dagger might have a base hit chance of 0.8 (80%), while a heavy axe might have a base hit chance of 0.6 (60%).

**Dexterity Modifiers**Dexterity is a key attribute influencing both the hit chance of the attacker and the evasion chance of the defender. To create a balanced progression, the system uses square root scaling with diminishing returns.

**Attacker's Dexterity Modifier**Attacker Dexterity Modifier = (Attacker's Dexterity - Base Dexterity ) X Dexterity Increment\
**Defender's Dexterity Modifier**:\
![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfp-QH3ni86qesZKZ8hucRBRDAeIv9QJRkgshhq7MGJwFW8Z2eZrRyZBnxRxqvKgDBlGrHKKWM8DNYuDtBQ5PwmHrL36YwX0nb_xcdAYjXNouBY2bzXuJhpnLQsKcaJez0mMKDeRe6_NONCljs-QOl0Ktzf?key=P2yKwLa3b_wstdM-M00a9A)

Base Dexterity is set to 10, and the Dexterity Increment is 0.01, meaning each point of Dexterity above or below the base value has a marginal impact on hit and evasion chances, ensuring balance at higher attribute levels.

**Action-Specific Modifiers**

Each combat action has an inherent difficulty that affects the hit chance. Simple actions are easier to land, while complex actions are more challenging. These modifiers are expressed as flat percentages added to or subtracted from the hit chance.

**_For example:_**

- **Simple Slash**: +10% hit chance

- **Overhead Slash**: -10% hit chance

**Status and Equipment Effects**

Characters can be affected by various statuses and equipment that modify their hit and evasion chances. These effects are applied as flat percentage modifiers at the end of the hit chance calculation.

\


**_Examples include:_**

- **Focused (attacker)**: +10% hit chance

- **Blinded (attacker)**: -40% hit chance

- **Nimbly (defender)**: +10% evasion

These modifiers are cumulative, and the final impact on the hit chance is calculated by summing the individual effects for the attacker and defender.

**Final Hit Chance Calculation**The final hit chance is calculated by combining the base hit chance, Dexterity modifiers, action-specific modifiers, and status/equipment effects.

**Step-by-Step Calculation:**

1. **Determine Base Hit Chance**:\
   ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeIa5suHC3B3Qm0mI4kTxfL9kn8BqLwD9yZexHEp7vso9OigrZknX7NoJj85IwJKxOrn7vH5TVCqlPnNS0jhp8L0WUcIn2ztGBkvkjw0dXX4mtHLaVNkIzkiBqV_63fpcYUcPsCzDnu10e7niVA5yUX7cUh?key=P2yKwLa3b_wstdM-M00a9A)

2. **Calculate Dexterity Modifiers:**\
   ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfFhNbVh-WKuitAQ-pbDhV43rwEYKS0l4vYc5A2Ig8esapaliSzej87yxns5pg9_L8_yv_8WC_3X7gjIamrLyHSwf1na9R9ZVnkonvxlBEK8IVPQl4bOkb3lVp-AEHsDq5KhoVS4DQq6xi8EFkJJZd4JjqI?key=P2yKwLa3b_wstdM-M00a9A)\
   ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdDay5Lx3vjRxsTVk-SaxGAjmaKDzJ59Dw2ljXDYiL_mXopdTwpQ_B5EDl99J4MM7f_oTdFLaT-34z-HRSxihdx-HfQWP_NAP5kDV4avj3p5pizKBFHmOEpm2eyTNmkVUdrE207gloyZixisgZWLt2m4MFr?key=P2yKwLa3b_wstdM-M00a9A)

3. **Apply Action-Specific Modifier:\
   **![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXea6sD39zA-Cr4wgRIXMh6lICHsxrzyY6VybpsIs9O4tOOg-fVk-WjzRGk56oa3NFolQ533euH5DtmZ_StkRkSRRVRjxBlcI8F0TdHgGkBloYbhwx3TKrP7gywQ8kNa6vFgcng0jmn1HjMfGC0a4JWw1uU?key=P2yKwLa3b_wstdM-M00a9A)****

4. **Combine Modifier:\
   **![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcFWiQ73x--1whoxwW-httHX4gS3INmuB8x7Ngie7Al0LyT-PTOTJcuiNE6WoTEdOpg1frExNCHIZW9PrNa0kYyKvPJuq5VKxvTr-Lb68UyDY42GOtKjgpdrZRa6TlUfE5cEgqYtgMJIBHewZIgFbwpa4ne?key=P2yKwLa3b_wstdM-M00a9A)****

5. **Apply Status and Equipment Modifiers:\
   **![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcHZysg4K_2N9I1WDgTww-PxCkXtNvTGn1DxxG-et2UTZCr6W2wKnXTCfzofT92MrKMXBv-NI0sU2ol3HNJQxPwvV0uOptMs-LGGmzQKC2W7_mR6yW3OK6B4sTLRvExHxOZ2tVgaIMPwmKcSiv1CwICXHgZ?key=P2yKwLa3b_wstdM-M00a9A)****![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXc7qGQpq7b1pg0iM0DnaTlNIt4JtkTiMOWthU-bxUyR2M1_4rufJ1qa5M_tdPNi8z38R7OxE_aoau-vzyJIHL2BZ07VaSEOd-ewIdtmO1o8ha1yFu0mbsDSmjtn9ENVpDq9g44Hem3IVCKRMPoz7kQOqVhx?key=P2yKwLa3b_wstdM-M00a9A)

6. **Calculate Final Hit Chance:**\
   ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXch4W021rQjLNDLu6cNKw-iK_nsMEfmP4ZjVa5h9baJR93uQot-l92MlOr4z1nq8RSV-LQfJRUTP_4-gyixQJRRDua9ja3Q-d2od9M8fCZCh47JLT1nqHS0B6q8QPFII0zCC-TtOUcXzyoMpoaI73TmXO0?key=P2yKwLa3b_wstdM-M00a9A)

7. **Clamp Final Hit Chance:**\
   ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfRfU5hCswxsegtgKIr_FAk1byCr2hBOlji6SXs6OPyFCl1XEsbM--fyY3EpNpsQ71vmjuw7PVzvh3v0WcCLqqPq-Kccj6o3egu7buC7dQXbHRDEYTTbJL9uTS0AFdIGVJ4oLJOWL0c3MYr5RiEoEQpHok?key=P2yKwLa3b_wstdM-M00a9A)

**Example:**\
Attacker Dexterity: 15\
Defender Dexterity: 8\
Weapon Base Hit Chance: 0.8 (Dagger)\
Action Hit Modifier: +0.1 (Simple Slash)\
\
Statuses:

- Attacker: Focused (+10% hit chance)

- Defender: Heavy (-20% evasion), Nimbly (+10% evasion)

**Calculation:**

1. _Dexterity Modifiers:\
   _![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfj-z8eFL6qN7JFGhH3hCophy05vIVQL18eomcRmfvJK_VCK5sbYvlBCwjgj0sKZtvjTZyFuEMPcQPvwAEndLw7ZQLrKlOM6MO5_8c1kw1JF08TXQFPe63ZvvbQOXUs3BjswLdbgrbV3y7Qw8QfF7zdhAvY?key=P2yKwLa3b_wstdM-M00a9A)_\
   _![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdxR1lBWJjUWPWJvnZZFk_qiJUg4Ycl5M5sRqguI7BGDo5C4E-l5Chw5DeB10q2y786mtqW8FoB7CVUJ7FkNsN5_H2aeiB_Js9rHoTmJ_o8lhJOuFuDKuIP8BdInnU5nfu4mXLLR2TiEQfgNGzwkM89YpnO?key=P2yKwLa3b_wstdM-M00a9A)__

2. _Combined Modifiers:\
   _![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd_6OtSs0X7wIYBhpfiXZDXtcxNnE9d-JDT4VcqKLBqgE0D4pylHu3tH77Y_1nGVdFTMrgAU-AyFsN89069LDHtJcpKGsraJDpSz9TFEf8TKZg3X5g5W92Ckcp3yG6BO6D9YY1S1210eNEpgN1G85lt8Tv4?key=P2yKwLa3b_wstdM-M00a9A)__

3. _Status Modifiers:\
   _![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdjJJFC02xHImbFg8ji3jWTqXgUx3_NDcEQePGyGRJWw-znmhM5lsxJW-NJK5ZwowHXDuEpyEEh0iyYNXNa39DfVRIA-voKbPZ8e1p_Uu1jsO6UAsub4nB4RESge2fyfe97rhJmipQDbeuxcDdHha0Qvgg?key=P2yKwLa3b_wstdM-M00a9A)_\
   _![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfd-E3MZPi_eztTF6tZoAZtWPjdKBj2bbQE9rqy6v5aLZEaKiOdYhg9sEEjpOYut6HO46hkYQVN0OYNUHWO-u9EHyui9qX2ibskCgwuhD-YeBMd8hlKfOz6z4DukZjjYtLpQZhr_prG6UrB7f9T-rfqjwuM?key=P2yKwLa3b_wstdM-M00a9A)_\
   _![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfWhgJuPM9v2qXSwkjC1hQkN7LZHuKKAJBGqKCG0O3a5hRSUI81EmyQjjhTpmrmZR-NjB7LhCy64vA9c3Yru9wKQUqZWn1I8JUBk5tfZPUFxi-Ja0A8fUFDddDomBIR-DyDQTUm6axpa3tSXetWzfyJHemN?key=P2yKwLa3b_wstdM-M00a9A)__

4. _Final Hit Chance:\
   _![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcYz_iRttA0sbvWqoqyqw2IC9wTVp2vCAzUIPBXZOzPxWEJkZeQzeQmNpPTsbkJSzOlvHUMUtD9tVo6H1qG8HmlU7RyIFX5EPFF1ATRqGWk0Offv07QP-X8Pa0Ll5UcN-RU-u2IrT8Sfk3m5MEGExh3a-M?key=P2yKwLa3b_wstdM-M00a9A)__

5. _Clamp Final Hit Chance:\
   _![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfQE1YwcOtQjj-V8480dTkuP8Cr8Jxl2yQ2XvIGy7qsf8QxlfZpgE1kjGQHWDZCMJeNdESFu4GX9bMdtru6XxQBHg-LL3XZQm1Rx39xD24lh1NZKcmIc8GHykG81V87MbuP5ZaKQT0v1bMIhZNAQa1ti1s?key=P2yKwLa3b_wstdM-M00a9A)__

 _- Final Hit Chance: 95%_![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeqfrwUD4lBeCLJ8mXxH1XDdq9zx2hX0_a9CkPBj0j0ScP3XoT-bVPSZ89gIh6Kx6b3H543ZutXj8whcY5xJjeyVCNCVFMMKWpjrGfoP82Uc-SimnH47QJsBfQEhJ7GD698IhLiAu7VWGfC-UizEDO2hraw?key=P2yKwLa3b_wstdM-M00a9A)__

**Stamina & Fatigue**\
Each character has two stats that reflect their physical state during combat, Stamina and Fatigue.These stats play a role in determining a character's effectiveness in battle and their ability to perform actions.

**Stamina:**

- **Function:** The Stamina Bar represents a character's immediate energy reserves and is required to perform Equipment and Battle Skills. 

- **Depletion:** Each time a character uses an action, whether it be an attack or skill the Stamina bar is depleted the amount required to execute the action.

- **Recovery:** Stamina is naturally replenished over time, it can also be replenished through specific recovery actions or items, allowing characters to continue performing actions in combat.

**Fatigue:**

- **Function:** This stat tracks the fatigue accumulation as a character performs actions.

- **Increase:** Every time a character uses an action, the Fatigue Bar increases by a set amount.

- **Reset and Fatigue State:** Once the Fatigue Bar is completely filled, it resets to zero, and the character gains a new fatigue state, reflecting their growing tiredness. This process can happen up to a maximum of 5 times.

- **Recovery:** Fatigue can be reduced by certain recovery skills.

**Fatigue States:**As the Fatigue Bar fills and resets, the character's fatigue state progresses through the following levels, each representing a more severe level of exhaustion:

1. **Winded:** The character is slightly tired but can still perform well.\
   _All attributes are reduced by 5%._

2. **Weary:** The character's energy is notably reduced, and their effectiveness begins to wane. \
   _All attributes reduced by 10%_

3. **Drained:** The character feels significant fatigue, impacting their performance and abilities. \
   _All attributes reduced by 10%, action bar replenishment modifier multiplied by .7_

4. **Exhausted:** The character is severely fatigued, drastically reducing their combat efficiency. \
   _All attributes reduced by 18%, action bar is filled at .7 speed, cannot switch weapons._

5. **Depleted:** The character reaches the peak of exhaustion, severely limiting their ability to fight effectively.\
   _All attributes reduced by 25%, action bar replenishment multiplied by .5, cannot switch weapons._


#### **Equipment**

Characters have the ability to carry various equipment into battle, allowing for versatile combat strategies and customization. Each character can equip up to three battle items, categorized as either one-handed or two-handed equipment.

- **One-Handed Equipment:** These items can be combined in various ways, allowing for dual-wielding or pairing with a shield. \
  _Examples include:_

  - Sword + Shield

  - Sword + Battle Axe

  - Dagger + Sword

- **Two-Handed Equipment:** These items require both hands to wield, meaning they must be used alone in combat. \
  _Examples include:_

  - Greatsword

  - Long Axe

  - Spear

Additionally, characters can equip armor gear, providing essential protection and boosting various stats. Armor is divided into four categories:

- **Helmet**

- **Chestplate**

- **Gauntlets**

- **Greaves**

Characters can also equip up to two accessories, which provide various buffs and enhancements, such as increased resistance, improved stamina regeneration, faster action bar replenishment, additional skill effects, among others.![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfqqBzadGSr5EJJxIDlWVb3NRZgSJiODcVp0Dkw6_C3uR6D7i76cd6ZNbq_wr3oGwuREIBa6_M4F3X64TST-HiISIP3altIsUzdzX5qrJ5NCzSY_0NyH5qFKZU7MEztCWHPT3lQ_qokz4nOz1u0VUBXJfKq?key=P2yKwLa3b_wstdM-M00a9A)****


### **Personality System**

The Personality System is designed to provide a dynamic and immersive role-playing experience, allowing players to shape their character’s identity through their decisions. This system categorizes personality choices based on six distinct traits:

1. Ambitious

2. Pragmatic

3. Bold

4. Altruistic

5. Diplomatic

6. Rebellious

**Hexagon Personality Graph**

The personality traits are represented on a hexagon graph, with each corner corresponding to one of the six traits. As players make choices throughout the game, the character's position on the hexagon will shift towards the associated traits. This visual representation helps players understand how their decisions impact the protagonist's personality and relationships within the game world.

**Trait Descriptions**

- **Ambitious**: Choices that reflect a desire for power, success, and recognition. Ambitious characters are driven, goal-oriented, and often seek to rise above others.

- **Pragmatic**: Choices that prioritize practicality and efficiency. Pragmatic characters are realistic, resourceful, and often focused on what works best in a given situation.

- **Bold**: Choices that showcase bravery, risk-taking, and assertiveness. Bold characters are unafraid to take chances and often confront challenges head-on.

- **Altruistic**: Choices that emphasize selflessness, compassion, and a desire to help others. Altruistic characters are kind-hearted, empathetic, and often put the needs of others before their own.

- **Diplomatic**: Choices that highlight tact, negotiation, and a focus on maintaining harmony. Diplomatic characters are skilled in managing relationships and often seek peaceful solutions to conflicts.

- **Rebellious**: Choices that reflect a desire to challenge authority and break conventions. Rebellious characters are independent, unconventional, and often resist societal norms and expectations.

**Developing Personality Traits**

The personality trait evolves with a point system ranging from 0 to 100.\
During gameplay, players will encounter various decision points where they must choose between different actions or dialogue choices. These will mostly happen on scenes, but they will also be present in some instances of the game combat mode.\
Each of those actions will correspond to one or more personality traits, influencing the protagonist's development.

**Impact on Gameplay**

The Personality System affects the main character’s interactions with other characters and the game world. Some dialogue choices are categorized as personality choices, requiring the player to have a specific number of points in the relevant personality trait. This mainly influences the development of the protagonist’s relationship with other characters.![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd4GMiabpHsQ3XH91620qmTItLmKN88UjP8-qiISAMp5G3cAkIProknwbwdRwxUDTlvgxYWsqlarNRGW7B0qtVq4DpBYZSAUZ7-WZ4dkf6dfTQBDlduRu9dO8W8gA-W4ptibY5Eg18Q3CKAjsh4t8feD8M?key=P2yKwLa3b_wstdM-M00a9A)


### **Relationship System**

The relationship system in "Fall, Let Us Ascend Again" significantly influences character interactions with the protagonist, affecting dialogue, scene variations, and accessibility to certain items, abilities, and game routes. There are two types of relationships: standard characters and romanceable characters.

**Types of Relationships**

1. **Standard Characters**:

   - These NPCs develop relationships with the player that can impact dialogue lines, interactions, and specific scene unlocks.

   - Their relationship levels range from 0 to 10.

2. **Romanceable Characters**:

   - These NPCs follow the same relationship development process as standard characters but with the addition of unique scenes and the potential for marriage.

   - Their relationship levels range from 0 to 10, with levels 7 to 10 specific to romantic development.

**Relationship Levels**

Relationships are measured from 0 to 100 points but are presented to the player as levels in the relationship section of the character screen. These levels are categorized as follows:

**Levels 1-6 (Both Standard and Romanceable NPCs)**:

1. **Stranger**: 0 to 10 points.

2. **Acquaintance**: 10 to 20 points.

3. **Colleague**: 20 to 30 points.

4. **Friendly**: 30 to 40 points.

5. **Friend**: 40 to 50 points.

6. **Close Friend**: 50 to 60 points.

**Levels 7-10 (Standard NPCs)**:

1. **Trusted Ally**: 60 to 70 points.

2. **Confidant**: 70 to 80 points. 

3. **Comrade**: 80 to 99 points. 

4. **Kindred Spirit**: 100 points.

**Levels 7-10 (Romanceable NPCs)**: 

1. **Romantic Interest**: 60 to 70 points.

2. **Romantic Partner**: 70 to 80 points.

3. **Lover**: 80 to 99 points.

4. **Life Partner**: 100 points.

**Developing Relationships**

Relationships develop through player’s decisions on dialogue choices and certain behaviors in specific battles. The amount of relationship points acquired or lost with each action is not directly presented to the player. Instead a popup UI is shown saying if a character likes or dislikes that interaction.

**Interaction and Influence**

- **Dialogue and Scenes**: Higher relationship levels unlock unique dialogue lines and scenes.

- **Items and Abilities**: Some items and abilities are only accessible through specific relationship levels.

- **Game Routes**: Certain routes and endings are influenced by the player's relationships with other characters.


### ********

### **Inventory, Money & Equipment**

The game features a streamlined inventory system that enables players to manage their items and equipment.

**Inventory Capacity**

- **Item Slots**: Players can carry up to 15 items at a time. This limitation encourages strategic item management, ensuring players consider their choices carefully.

- **Gold**: There is no limit to the amount of gold a player can carry. Gold can be acquired through various means, such as looting defeated enemies, purchasing and selling at stores, and events within the game.

**Acquiring Items and Gold**Items and gold can be acquired through:

- **Looting**: Defeating enemies and collecting their drops.

- **Purchasing and Selling**: Trading with merchants at various in-game stores.

- **Event Rewards**: Receiving items and gold as rewards for completing specific events and quests.

**Equipped Gear**The gear that the main character (MC) is currently equipped with does not count towards the total number of items in the inventory. This distinction allows players to optimize their inventory slots for other critical items.


#### **Inventory Impact on Gameplay**Carrying specific items or amounts of gold can unlock unique options in various game scenes. Examples:

- A scene where the MC and allied soldiers are attacking a castle wall, having a shield equipped can allow the MC to protect themselves from rocks thrown by enemies.

- A scene where the MC encounters a guard, having sufficient gold can enable the option to bribe the guard to gain passage.


#### **User Interface (UI)**The Inventory, Character, and Stats screens are integrated into a cohesive UI that allows players to manage their resources and character attributes efficiently.

- **Inventory Screen**:
  
  - **Grid Layout**: The inventory is presented in a 5x3 grid of slots, providing space for up to 15 items. Each slot is square-shaped, allowing players to visually organize their items.

  - **Item Management**: Items can be dragged between different inventory slots. Players can also drag items to the equipped gear slots to arm their character with specific gear.

- **Character Screen**:

  - **Equipment Slots**: The character screen displays slots for equipping gear on different parts of the character's body. These slots are designated for:

    - **Weapons**: Two slots on either side of the character for Weapon 1 and Weapon 2.

    - **Armor**: Five slots for Helmet, Chest, Right Arm, Left Arm, and Legs.

  - **Visual Representation**: The character screen visually represents where each piece of equipment is placed on the character's body, making it easy to understand which slot corresponds to which part of the character.

- **Stats Screen**:

  - **Attributes**: The stats screen displays the character's core attributes, which include:

    - Vitality

    - Strength

    - Dexterity

    - Vigor

    - Finesse

  - **Values**: Each attribute has a corresponding numerical value, providing players with a clear understanding of their character's strengths and weaknesses.


#### **Detailed UI Flow**

1. **Accessing the Inventory**:

   - Players can access the inventory through the character screen by navigating to the inventory tab. This tab is easily identifiable and allows seamless switching between the character and inventory screens.

2. **Dragging and Equipping Items**:

   - Items within the inventory can be dragged and dropped into different slots. To equip an item, players drag it from the inventory grid to the appropriate equipment slot on the character screen.

3. **Viewing and Managing Stats**:

   - Players can view their character's stats in the stats screen, which is accessible from the main character screen. The stats screen provides a comprehensive overview of the character's attributes, helping players make informed decisions about equipment and item usage.
