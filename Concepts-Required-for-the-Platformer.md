# Concepts Required for the Platformer 

1. [Pyhsics](#1-physics)
2. [Health](#2-health)
3. [Mobs](#3-mobs)
4. [Powerups](#4-powerups)

    4.1. [Increase Max Health](#4-1-increase-max-health)

    4.2. [Increase Power](#4-2-increase-power)

    4.3. [Regain Health](#4-3-regain-health)

5. [Attacks](#5-attacks)

    5.1. [Ranged Attacks](#5-1-ranged-attacks)
    
    5.2. [Melee Attacks](#5-2-melee-attacks)
    
    5.3. [Charged Attacks](#5-3-charged-attacks)

6. [Bosses](#6-bosses)


## 1. Physics

Gravity.
No Fall Damage.

## 2. Health

Player starts with 3 max health points but can increase the number of max points by collection powerups

## 3. Mobs

Mobs will try to shoot or touch the player to take away one health point.
Different Mobs have different amount of health but shouldn't take more than 3 shoots to kill

Sometimes when killed mobs drop powerups

## 4. Powerups

### 4. 1. Increase max health
Increase the amount of players health by one

### 4. 2. Increase Power
Increase Attack power of the player by one point maximum. Effect is removed if the player is damaged.

### 4. 3. Regain Health
Restore one health point

## 5. Attacks

### 5. 1. Ranged Attacks
A Ranged Attack does one point of damage to enemies and can be upgraded with powerups

### 5. 2. Melee Attacks
A Melee Attack does one point of damage to nearby enemies

### 5. 2. Charged Attacks
An Attack can be charged to do one additional damage point. depending on the attack, the animation charge animation changed. Attacks are charged by holding the attack button for 2 seconds.

## 6. Bosses
Bosses take a long time to make, so it has a low priority.


