This is outdated now since each of these values are scaled differently using player.scale() 



To start finding out what values are best, lets just make most things scale like 10 * 2^level for now.
Ctrl-f '# SCALING' in the code to find these values
level is the level of the player

XP needed to level up - 10 * 2^level 

Player Health: 10 + 2 * level
Player HealthRegen: 2 * level
Player Health gain on level up: max
Player strength (attack bonus): level. right now this just scales linearly so your attack doesnt scale doubly fast (with weapon attack)
Player attack = strength + equipped weapons attack + equipped weapon's prefix mod ~=~ 2* level + (3* 2^level) 

Weapon attack: 3 * 2^level 
Weapon prefix mod attack: level * goodness
Armour block: 3 * 2^level 
Armour prefix mod block: level * goodness
Item Sell Value: level * rarity

Enemy HP: 10 * 2^level 
Enemy Attack: 2 + 2 * level

