This Wiki will run you through some of the custom features that exist in BuildCraftia. With each feature, we tell you which servers you can use it.

# Contents
* [Potion Menu & Command](https://github.com/ItsAZZA/BuildCraftia/wiki/Custom-Features/#potion-menu--command)
* [Leather Armor Dyer](https://github.com/ItsAZZA/BuildCraftia/wiki/Custom-Features/#leather-armor-dyer)
* [NoteBlockTuner](https://github.com/ItsAZZA/BuildCraftia/wiki/Custom-Features#noteblocktuner)
* [What To Build](https://github.com/ItsAZZA/BuildCraftia/wiki/Custom-Features#what-to-build)
* [Toggleable Redstone Lamps](https://github.com/ItsAZZA/BuildCraftia/wiki/Custom-Features#redstone-lamps)

***

# Potion Menu & Command
The custom potion menu and commands adds the possiblity for infinite potions. They are re-applied even if the player dies or tries to get rid of the potions otherwise. Effects can be applied with either a handy menu or via a command.

* **Available in**: Creative, Realms
* **Requirements**: Effect commands are only available in Realms for Realm owners

## Commands
Commands that can be used with this feature.

* `/potions` : Opens the potion menu
* `/effect give <player> <effect> [duration = 1] [power = 1]` : Give player a potion effect (with duration and power)
* `/effect remove <player> <effect>` : Remove a potion effect from player
* `/effect clear <player>` : Clears all effects player has
* `/cancel` : Removes all potion effects player has applied themselves

**Possible effects:** absorption, blindness, conduitpower, confusion, damageresistance, dolphinsgrace, haste, fireresistance, glowing, healthboost, hunger, strength, invisibility, jump, levitation, miningfatique, nightvision, poison, regeneration, saturation, slowness, slowfalling, speed, waterbreathing, weakness, wither

Duration takes time in seconds and power can be a value between 1 and 127. If no value is passed, they both default to a value of 1.

## Menu
The first section lets you select the potion effect you want to use by clicking it.

![Potion Menu](https://i.imgur.com/NoaeBEl.png)

Once you have selected the potion, you can set its properties.
* **Beacon**: Change potion power. Some potions have limitations or no power options at all.
* **Clock**: Change the potion duration. There are some set values and the infinite option.
* **Brewing Stand**: Give yourself the effect with the set properties

![Potion Set](https://i.imgur.com/RxlqU5q.png)

***

# Leather Armor Dyer
The leather armor dyer does what it says on title. It lets you easily dye your leather armor with hexadecimal color codes.

* **Available in**: Creative, Survival, Realms
* **Requirements**: Survival: 100 Reputation, no requirements in other servers

## Commands
* `/dye [color]` : Dyes the leather armor with the given color code
* `/dye giveall <color>` : Gives you a full set of dyed leather armor with given color

Possible values for `color` is a six character hexadecimal color code (e.g. 020202). We suggest using something like Adobe Color Wheel for these color codes ([https://color.adobe.com](https://color.adobe.com)). If no value is passed for `color`, the plugin opens a menu with pre-defined colors for armor. When player clicks on a color, they are given a full set of armor.

![Leather Armor Dyer](https://i.imgur.com/3dWRNd9.png)

***

# NoteBlockTuner
NoteBlockTuner lets you easily change the notes on noteblocks. You can access the handy menu with shift+right-click. The menu will show you all possible notes. To select one, you click it once to select and a second time to apply it. The menu also plays the note with the correct sound.

* **Available in**: Creative, Survival, Realms

![NoteBlockTuner](https://i.imgur.com/6SDMdmN.png)

***

# What To Build?
A handy feature when you're scratching your head trying to figure out what to build next.

* **Available in**: Creative, Survival, Realms
* **Requirements**: None

## Commands
* `/whattobuild [category] [easy|medium|hard]` : Gives you a suggestion on what to build (on selected category and difficulty level)

**Possible values for category:** `Desert, Roman, Medieval, Fantasy, Apocalyptic, Steampunk, Modern, Futuristic, Military, Asian, Pop Culture, Terrain, Organics, Redstone, Pixel Art, Random`

![WhatToBuild](https://i.imgur.com/0sKUPc9.png)

***

# Redstone Lamps
You can toggle redstone lamps by shift-right-clicking them with an empty hand. This works on plots you own and the plots you are added to.

## Commands
* `Upcoming feature: Select an area with WorldEdit and toggle all lamps in that area`