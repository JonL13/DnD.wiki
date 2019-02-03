The summonedServant program is a driver for all other projects I've written - it is a tool for Dungeon Masters to quickly take and reference initiative with individual combatant health, armor class, and notes. It can also very quickly look up spells, roll dice, save and load state. It also has the ability to look up generic information, although this feature is not quite as clean.
# Help
When first running summonedServant, use the _**help**_ command to see what it can do:
[[/images/summonedServant/summonedServant-help.png|help]]

# Initiative List
## take: taking initiative
When starting combat, you'll want to take initiative. **_take_** will take a list of combatants and sort them into a printable list. When prompted for what you'd like to do, use **_take_**:

**_take_**  
_**[combatant] [initiative] [armor class (optional)] [HP (optional)]**_  
_**[combatant] [initiative] [armor class (optional)] [HP (optional)]**_  
**_..._**  
**_exit_**  

[[/images/summonedServant/summonedServant-take.png|take]]

Note that only name and initiative are required for this - if you leave out armor class or health, AC will output as NA and HP will default as 0; you can still use this as when damage occurs, HP will go negative so you can still see how much damage a unit has taken.

## list: show the initiative 
After taking initiative, you will want to see initiative. Type the command **_list_**:

[[/images/summonedServant/summonedServant-list.png|list]]

## damage: lower combatants hp
Lets say Amondus casts a fireball and does 36 damage to Soldier1 and Soldier 2.
When one or more combatants take damage, you can use the **_damage_** command to lower their HP. type **_damage [combatant name] [another combatant name if wanted] [damage]_**

[[/images/summonedServant/summonedServant-damage.png|damage]]

## remove: take combatants off the list
After Amondus kills the soldiers, you will want to remove them from the initiative list. To do this, type _**remove [combatant name] [another combatant name]**_

[[/images/summonedServant/summonedServant-remove.png|remove]]

## change: change combatants initiative
After losing his allies, the ArchWizard will probably cast invisibility. Theren will want to wait until after ArchWizard's turn to try and figure out where he is, so he will want to hold his action. To do this, use the **_change_** command.

_**change [combatant name] [new initiative]**_

[[/images/summonedServant/summonedServant-change.png|change]]

## note: give combatant a note
After all this, Amondus hexes the ArchWizard so that he had disadvantage on charisma rolls. You can add a _**note**_ to the ArchWizard to note this:

**_note [combatant name] [text]_**

[[/images/summonedServant/summonedServant-note.png|note]]