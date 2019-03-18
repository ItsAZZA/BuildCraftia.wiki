# Potion Menu & Command
The custom potion menu and commands adds the possiblity for infinite potions. They are re-applied even if the player dies or tries to get rid of the potions otherwise. Effects can be applied with either a handy menu or via a command.

## Commands
Commands that can be used with this feature.

* `/potions` : Opens the potion menu
* `/effect give <player> <effect> [duration = 1] [power = 1]` : Give player a potion effect (with duration and power)
* `/effect remove <player> <effect>` : Remove a potion effect from player
* `/effect clear <player>` : Clears all effects player has
* `/cancel` : Removes all potion effects player has applied themselves

**Possible effects:** absorption, blindness, conduitpower, confusion, damageresistance, dolphinsgrace, haste, fireresistance, glowing, healthboost, hunger, strength, invisibility, jump, levitation, miningfatique, nightvision, poison, regeneration, saturation, slowness, slowfalling, speed, waterbreathing, weakness, wither

Duration takes time in seconds and power can be a value between 1 and 127. If no value is passed, they both default to a value of 1.
