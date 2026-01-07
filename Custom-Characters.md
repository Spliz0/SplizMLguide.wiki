There is sometimes more to building a custom character than people expect, but it's all manageable if you have good reference.
It is HIGHLY recommended to use another character mod as reference, but here is the basics.

## Character ID
In the folder of your mod, make a "characters" folder, along with a folder inside of that. The folder inside will be the "ID" of your character. This is how it will be referenced by the game's code, and you later on, so make it have something to do with your character's unique name.

**You cannot use preexisting character ID's**, so the ones that you cannot use are the base game characters.
The used ones in CU are : P (Peppino), N (Noise), G (Gustavo), V (Vigilante), D (Doise), M (Pepperman), S(Snick), MS(Mr. Stick), F(fallback).
**Character ID's must be unique, but you can give your character any name you want.**
AND, any modded characters that you don't want to mess with should also be accounted for if you are doing something similar to others. 

Example: I want to make my own vigilante, I should give it a UNIQUE id, if my name is James, I could make the character ID "JV" to make it work with other mods, and unique.

To reference/check for it in code, you can check obj_player1.character

***

## JSON

There are 2 very important files you must have in the folder of each character, **spritedata.json** and **character.json**.

In **character.json** you will fill it with a bunch of smaller information about the character. Mainly the following values:
* "name": The actual name your character will be referenced as by the game.  EXAMPLE: You hurt {name} 10 times! text.
* "default_palette": The default set of colors your character uses, determined by the spr_palette sprite you give your character. Usually 1.
* "color_array": The set of colors that will change from your character for patterns, determined by spr_palette. Can be up to 4 different ones.
* "dresser_color_y": The position of the color on your spr_palette that you want to appear on the rows of little squares in the dresser. Try to pick the one that represents the changing colors of the palettes. EX: shirt colors
* "dresser_mixing_color_y": The position of the color on your spr_palette that will appear on the squares when MIXING palettes (holding shift). Try to pick the one that changes the second color. EX: skin tones, extra clothes like shoes.
* "mixable_palettes": explains itself.
* "excluded_palettes": palettes you don't want to appear in the dresser. Usually if they have something to do with code, like if you want to make them unlockable or if it goes with a pattern sprite.
* "sounds": multiple values inside of it can be set to FMOD sound effect paths, to change the sound effects related to the character.

Example: 

    {
     "taunt": "event:/mything/sfx/tauntthing",
     "supertaunt": "event:/mything/sfx/supertauntidk"
    }

In **spritedata.json**, you must fill it with many values indicating sprite information. 
Most details can be seen by looking at other mods for reference or using the debug console "var" command to look up sprite names. Follow the format other mods use, and your text editor can help catch any mistakes.
Use the variables provided to you:
* "images": self explanatory, the count of images that spritesheet has. Can be a skipped step if you are using a GIF sprite.
* "xorigin": the x-plane offset of the sprite, aka left and right. Generally, more x means the sprite appears more right when the player faces right.
* "yorigin": the y-plane offset of the sprite, aka up and down. Generally, more y means the sprite appears more down.
* "speed": the speed of the sprite as a multiplier compared to the default speed. 

Example:

    "spr_taunt":{"images":10,"xorigin":50,"yorigin":50,"speed":1.2}

There are a LOT of sprites, so it would not be easy to list them all here, but I have a partial solution as a template that contains most of the sprites names formatted. All you have to do is change the variables for the sprites that you add.

[You can get the template here.](https://github.com/user-attachments/files/23659250/spritedata.json)

If you have information in your JSON file, but not the actual spritesheet in the folder, nothing happens! No errors! so don't worry if you forget about a sprite or two.


Notice that where all of your sprites go is not the same place. There are different folders for different types of sprites, use your reference!
The main folders are called player, misc, hud, rank.
All player-related sprites go to player, TV sprites and head sprites(old HUD style) go in the hud folder, ranks go in rank, things like the boombox, pizzatime text, and escape pointers go in misc.

Bonus tip: if you want to know the name of a player sprite most easily in-game, use the "monitorvar" command with the game console.
You can use "monitorvar obj_player1:0 sprite_index" to see the spritenames as they change live.

***

## Dresser
If you add the basics of your character correctly, they should be added to the in-game dresser automatically. But that doesn't mean you are good to go of course. The dresser text for palettes (and patterns) needs to be added using a lang file.

Using your character ID, the game will automatically tell you what key it needs to get the descriptions for your palettes, usually dresser_{characterID}_{number}. Patterns will do the same, though they are more flexible since you do set the name key yourself.

Remember that Palettes 2, 12, 13, and 14 are not meant to be added to the dresser alone, so they don't have descriptions.