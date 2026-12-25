# DELVE

DELVE is a self-playing, isometric dungeon crawler built with Three.js. Download [Delve.html](Delve.html) and open it in a modern browser with WebGL 2. The game, graphics, and sound are in that one file. No installation, server, or internet connection is needed.

Leave the opening screen alone to watch a random hero descend, or click a portrait to choose one. **Click for sound** enables audio.

## How a run works

The hero explores rooms, fights monsters, and searches chests for the key to the stairs. Traps can hurt both sides. Every third depth, a [boss](#bosses) guards the exit. The dungeon gets colder and more crowded as the hero descends. Each of the twelve dungeon types has five possible names. The game picks one at random and announces it when you arrive.

- Each run starts with **4-6 rooms** plus the optional vault. Floors gain one more regular room at depths **5, 10, 15**, and every five depths after that.
- Enemy HP rises with depth and permanent weapon and light upgrades. Enemy level starts at the current depth, plus one level for every 2 maximum HP gained above the hero's starting health. Every five enemy levels add 1 damage to direct attacks. These bonuses are set when you enter a floor.
- The hero collects gold and carries up to **four healing potions**. Each restores up to 3 HP and cures poison. The hero looks for a chance to drink when poisoned or at 60% health or below. A direct hit can interrupt the drink before it takes effect.
- Near the stairs, the hero may buy an upgrade or save gold. Shop prices, including weapon imbues, rise by **4% of the starting price per depth**, rounded to the nearest gold. A 25-gold potion costs 29 gold at depth 5. Each purchase also grants a shrine bonus: a stronger weapon, a brighter light source, or more maximum health. Upgrades last for the run.
- Necromancers raise fallen skeletons as unarmed skeletons at half health. They now revive them **25% faster**: about 1.18 seconds to cast and 1.24 seconds to recover. Kill the Necromancer to stop the revivals.
- The parchment shows recent combat and loot. Click or tap it to hide it. Use the small scroll button on the left to reopen it. On mobile, the log starts hidden.
- The bottom strip lists purchases, thief rewards, active scrolls, and curses. If it fills up, it cycles through the items.
- Each time you take the stairs, choose one of three [perks](#perks) for your class.
- Some floors hide a [secret room](#secret-rooms), a [cursed altar](#cursed-altars), or a [caged companion](#companions).
- On death, the camera zooms in and replays the last two seconds at quarter speed. The Ferryman then revives you if available. Otherwise the game shows what killed you, the depth reached, monsters slain, and your rank in the [Hall of the Dead](#hall-of-the-dead), then starts a fresh run. Press a key or gamepad button, or tap the tombstone, to return to hero selection sooner.

## Secret rooms

Look for a cracked wall with a powder keg nearby. Walk close to the wall to spot it, or use the Rogue's Detect Traps to see it from anywhere in the room. Any explosion beside the wall opens it.

Hit or shoot the keg to light its fuse, then step back: it explodes after **1.35 seconds** and hurts everyone nearby. The hidden chest holds **16 gold and a potion**.

## Perks

Taking the stairs offers three perks. Each class has six of its own, such as Mirror Shield for the Warrior, which sends blocked shots back at the shooter, or Triple Shot for the Ranger. Perks last for the run. Once you have learned nearly all of them, general perks such as extra health fill the empty places. If you do not choose, the hero picks one.

## Bosses

Bosses guard the exit on every third depth, in this order. The order repeats after depth 12.

| Boss | First depth | How to fight it |
| --- | ---: | --- |
| Warden | 3 | A heavy fighter with skeleton and rat guards. |
| Lich | 6 | Cannot be hurt until you break its three soul jars. Raises skeletons. Turn Undead does not affect it. |
| Broodmother | 9 | Spits webs that slow you and stop you from rolling. Hatches three spiders at half health. |
| Bellkeeper | 12 | Tolls a bell that sends out rings. Roll through them, or block them with the Warrior's shield. |

## Cursed altars

About 40% of floors have an altar. Walk up to it when no enemies are near. It offers two of these four wagers, or you can walk away.

| Wager | You gain | You suffer |
| --- | --- | --- |
| Greed | Gold is doubled | Each hit spills 10% of your gold |
| Frailty | A Sunblade or Ruby Charm | Hits deal 1 more damage |
| Leaden Feet | A perk | Slower steps and dodges |
| Beckoning | A scroll and a potion | Monsters across the floor hunt you for 20 seconds |

The first three last until you leave the floor. **Buying from a shop does not lift them.**

## Companions

If you have no companion, about 40% of floors have a prisoner in a cage. Clear the room and walk up to the cage to free them. You can have one companion at a time. They follow you downstairs and recover 30% of their health on each new floor, but death is permanent.

| Companion | Starting HP | What they do |
| --- | ---: | --- |
| Hound | 13 | Bites quickly and stays close. |
| Squire | 22 | Wears armor and draws attacks away from you. |
| Thief | 12 | Opens nearby chests for you but keeps some of the gold. Drops the stolen gold on death. |

Companions found deeper in the dungeon have more health and hit harder. They do not set off traps or block your path.

## Daily dungeon

Press **T** or tap **Daily Dungeon** on the opening screen. Everyone who plays on the same date gets the same dungeon layout. Fights still play out differently each time.

On the death screen, press **C** or tap **Copy result** to copy a summary to share. If you opened the game from a web address, the summary includes a link to the same dungeon.

## Hall of the Dead

Press **H** or tap **Hall of the Dead** on the opening screen to see your best runs, ranked by depth, then monsters slain, then gold. It keeps your five best runs and the autopilot's five best, which are marked **AUTO**. A run counts as the autopilot's if you controlled the hero for less than a quarter of it.

Your last hero's grave appears on the depth where they died. Visit it to collect half the gold they carried, up to **60**. Each grave pays once. Only your most recent grave remains, and an autopilot death never replaces the grave of a run you played. The autopilot can collect from your grave, though. Daily dungeons have no graves, so that everyone gets the same one.

The records stay in your browser on this device. Clearing the browser's site data erases them.

## Four floors with timed hazards

These four floors rotate through depths **2, 5, 8, and 11**. Which one appears first varies by run, and the pattern repeats every 12 depths. Watch the warning below the depth number. These hazards affect monsters too, so you can lure enemies into their path.

| Floor | What to watch for |
| --- | --- |
| Bellfoundry | Swinging bells send a golden shockwave across rooms and iron catwalks. Roll through the ring to avoid damage and knockback. |
| Spore Gardens | Green clouds poison anyone caught inside. A nearby carried torch, Flame Arrow, Fireball, Fire Sentinel, or exploding barrel can ignite a cloud. Get outside the orange ring before it explodes and sets you on fire. |
| Mirror Archive | A thin violet line previews the beam's path between mirrors. When it brightens, the last reflection sweeps across the room. Dodge across the beam or take cover behind a pillar. |
| Tidal Shrine | A wave sweeps everyone downstream. Roll into it, then use either raised side bridge at high tide. The marked stones in the middle form a shortcut at low tide. |

## Controls

Your first input takes control. For a single action like casting a spell, press the key or tap the card again. After **7 seconds** without input, the hero resumes playing from the same spot.

| Action | Control |
| --- | --- |
| Move | WASD, arrow keys, left stick, D-pad, or drag |
| Attack | Space, gamepad A or X, or tap the dungeon |
| Roll or sidestep | Shift or gamepad B |
| Cast a spell | Press its letter key or tap its spell card |
| Thief duel | During an attack or critical confirmation, Space or gamepad A/X lowers your THAC0 by 2. Shift or gamepad B lowers your AC by 2 when defending. Tap for the applicable bonus. |
| Choose a perk or altar wager | 1, 2, or 3, or tap a card. Arrow keys and Enter also work. On a gamepad, X, Y, or B picks a card. |
| Daily dungeon (opening screen) | T, gamepad Y, or tap the button |
| Hall of the Dead (opening screen) | H, gamepad Back, or tap the button |
| Copy your result (death screen) | C, gamepad Y, or tap the button |
| Choose a weapon imbue at the shop | 1 for poison, 2 for cold, 3 for fire, or tap the option |

## Thief duels

When a thief ambushes you, the camera zooms in and a table appears in a puff of smoke. The hero and thief sit down and play out the duel automatically. The dice bounce across the table, and the face that lands on top determines each roll. Your dice are teal; the thief's are red. Each result stays on screen for at least two seconds.

The thief starts with **the hero's maximum HP**, even if the hero is wounded. The duel panel shows the thief's level. The thief adds the same level bonus as other enemies to the 1d6 damage roll.

Duels use AD&D's descending **Armor Class (AC)**: lower is harder to hit. **THAC0** means the roll needed to hit AC 0. A lower THAC0 makes attacking easier.

1. **Initiative:** Each side rolls a d20 and adds its Dexterity modifier. The higher total goes first each round. The higher modifier breaks a tie; if both match, roll again.
2. **Attack:** Subtract the defender's AC from the attacker's THAC0. Roll that number or higher on a d20 to hit. For example, the Rogue needs **15 - 8 = 7** against the thief's leather armor. A natural 1 always misses. A natural 20 always hits and triggers a second roll using the same rule to confirm a critical hit.
3. **Damage:** Warriors roll 2d6, Rogues and Clerics roll 1d8, and Rangers, Mages and thieves roll 1d6. A confirmed critical doubles the dice and damage bonus. The Warrior's shield automatically blocks a hit, then needs the next round to recover. The display shows the roll and how much HP the target actually lost after defenses.

The first combatant to reach **1 HP** yields. Both stand up: the winner raises their hands in celebration and the loser shakes their fists. Win to claim an item in the bottom strip, or lose 20% of your gold, rounded up. Neither side can die in the duel.

## Classes and starting attributes

HP is health. MP is mana. Dexterity (DEX) helps the hero evade arrows and traps. The dodge column shows the starting chance to evade either automatically, before upgrades and without an active roll or spell.

| Class | HP | MP | MP/sec | DEX | Auto dodge | Armor | Duel AC | Starting attack damage |
| --- | ---: | ---: | ---: | ---: | ---: | --- | ---: | --- |
| Rogue | 10 | 100 | 5 | 14 | 70% | Studded leather | 7 | Sword 2 |
| Warrior | 16 | 0 | 0 | 6 | 20% | Plate mail and shield | 3 | Greatsword 4 |
| Mage | 6 | 150 | 15 | 9 | 45% | None | 10 | Magic Missile 3, dagger 1 |
| Ranger | 10 | 100 | 5 | 12 | 60% | Scale mail | 6 | Bow 3, dagger 1 |
| Cleric | 10 | 100 | 5 | 12 | 60% | Chain mail | 5 | Mace 2 |

The character cards show starting AC, including equipment and Dexterity. The Warrior starts with plate mail (AC 3), a shield (-1) and DEX 6 (+1), for AC 3. Improving DEX to 8 removes that penalty.

All heroes can dodge and chain three melee strikes. The third strike hits harder and breaks through a skeleton's guard. Melee and bow attacks start with a 16% chance to deal double damage.

### Rogue

Fights with a sword and uses defensive magic. **Only the Rogue can detect traps.** The Rogue can imbue the sword with poison, cold, or fire.

**Backstab** is automatic when attacking an unaware monster within dash range. The Rogue gets one hidden d20 roll per monster. On a roll at or below DEX (70% at the start), the Rogue darts behind the target if the path is clear and deals **double sword damage**. Backstab does not stack with a critical hit. Each dash starts a **10-second cooldown**, shown on the Backstab card beside the skills. The parchment records every backstab, including any that miss.

| Key | Skill | MP | Effect |
| --- | --- | ---: | --- |
| R | Detect Traps | 90 | Reveals and automatically avoids traps for 120 seconds or until the next depth. |
| F | Shield | 45 | Halves direct damage and knockback for 15 seconds. Does not protect against traps or damage over time. |

### Warrior

Has the most health and the strongest melee attack. The greatsword's third hit adds 2 damage instead of 1. The Warrior uses no mana and has no spells.

The Warrior carries a softly glowing shield instead of a torch. Face an attacker to automatically block a direct strike, charge, arrow, or bolt. The shield needs **2.5 seconds** to recover after a block. It cannot stop attacks from behind, area effects, traps, or ongoing damage.

Plate blocks 1 damage per hit except poison. Its weight subtracts 2 from DEX for arrow and trap checks and makes rolls and sidesteps take **50% longer to recharge**. Warriors drink healing potions **20% more slowly** than other heroes: 1.35 seconds instead of 1.08. The Enchanter improves the Warrior's dexterity instead of mana.

### Mage

Has the lowest health but the largest mana pool and fastest mana recovery. The Mage's normal ranged attack casts Magic Missile and costs mana. At close range the Mage switches to a dagger.

| Key | Spell | MP | Effect |
| --- | --- | ---: | --- |
| Q | Fireball | 30 | Explodes and burns enemies around the impact. |
| E | Ice Storm | 60 | Hits an area five times and slows enemies inside. |
| F | Shield | 45 | Halves direct damage and knockback for 15 seconds. |
| M | Magic Missile | 5 | Fires a homing shot that starts at 3 damage. |
| Z | Chain Bolt | 45 | Jumps between up to four enemies for 3 damage each. |
| X | Frost Nova | 35 | Deals 2 damage to nearby enemies, pushes them back, and slows them for 2.7 seconds. |
| C | Life Drain | 50 | Deals 4 damage to one enemy and restores up to 2 HP to the Mage. |
| B | Smart Bomb | 140 | Locks onto enemies on screen and deals 12 damage to each. Has a 30-second cooldown. |

### Ranger

Fights from a distance with a bow and draws a dagger when enemies get close. Ordinary arrows cost no mana. Each arrow spell fires one enchanted shot. The Ranger can buy Poison Arrows or choose a poison, cold, or fire weapon imbue. The Ranger has **no trap skills**.

| Key | Spell | MP | Effect |
| --- | --- | ---: | --- |
| Q | Blessed Arrow | 25 | Deals double arrow damage to undead and normal arrow damage to other targets. |
| E | Flame Arrow | 25 | Deals normal arrow damage and burns the target for 4 seconds, dealing 1 extra damage at 2 and 4 seconds. Hounds resist the burn. |
| H | Heal | 45 | Restores up to 4 HP to the Ranger. |

### Cleric

Carries a mace and a glowing orb. **Turn Undead** automatically destroys nearby undead in sight, including skeletons, zombies, ghosts, and necromancers, but not the Lich. It costs no mana. The Cleric's Heal is stronger than the Ranger's.

| Key | Spell | MP | Effect |
| --- | --- | ---: | --- |
| Q | Holy Bolt | 20 | Homes in on a target. Destroys undead outright, except the Lich, or deals 4 starting damage to other enemies. |
| E | Fire Sentinel | 40 | Pursues a target, explodes, and burns enemies in the blast. |
| H | Heal | 75 | Restores up to 6 HP to the Cleric. |

## Magic and loot

Spell cards show the current mana cost, time left on an active effect, or time until a spell is ready again. The tables above show starting costs. For example, **Heal costs 5 less mana per cast** means the Ranger pays 40 instead of 45, or the Cleric pays 70 instead of 75. It does not change how much health Heal restores. The Enchanter can instead increase mana recovery by 2 per second.

Flames around the hero mean burning, ice crystals mean cold, and green bubbles mean poison. Fire burns for 1 damage every 2 seconds. Poison deals 1-2 damage every second for 5-6 seconds at first. Both effects last longer at greater depths, except for Flame Arrow's fixed 4-second burn. Hounds are immune to fire and take double ice damage. Ghosts are immune to cold.

Ordinary chests have a **10% chance** to grant a scroll. Scrolls activate automatically and do not duplicate an effect you already have.

| Scroll | Effect |
| --- | --- |
| Invisibility | Monsters lose sight of you for 20 seconds. |
| Healing | Restores all health once when you reach 1 HP, even if the hit would have killed you. |
| Resilience | Reduces incoming damage by 1 for the rest of the run. |
| Bulwark | Surrounds you with a circle that pushes nearby enemies away for 20 seconds. |

Ordinary chests also have a **6% chance** to hold a curse. Key chests and vault chests are never cursed. A purple aura surrounds a cursed hero, and the bottom strip shows each curse. Taking the stairs or buying anything from a shop lifts all curses, except those from an altar.

| Curse | Effect |
| --- | --- |
| Frailty | Hits deal 1 more damage for the rest of the floor. Damage over time is unaffected. |
| Beckoning | Unlocked doors burst open and monsters across the floor hunt you for 20 seconds. Bosses, vault guards, and monsters behind locked doors do not answer. It cancels Invisibility, and finding Invisibility ends it. |
| Leaden Feet | Move 25% slower, and dodges take twice as long to recharge, for 30 seconds. |
| Greed | Each hit for the rest of the floor spills 10% of your gold, rounded up. You have 6 seconds to pick it up. |
| Doppelganger | A shadow of your hero attacks with your class's weapon and half your maximum HP. Defeat it for a scroll. |

The **Ferryman** revives you once at half health. A **Treasure Vault** pass opens a guarded room on the current floor. Defeat its guardian and open the chest for a **Sunblade** (+2 melee and bow damage) or **Ruby Charm** (+4 maximum HP and 4 HP restored immediately).
