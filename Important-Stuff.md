# Mod Structure
For the game to detect and process any mod properly, you need to make a couple of specific files if you are making it.
* **init.gml** : a file for code that will run when the mod is enabled(or when the game starts with the mod pre-enabled). In many versions of Modloader+, the game will fail to load your mod at all if you do not add this file. At least create it, even if you will leave it empty.
* **mod.json** : a file for text that will hold information on your mod for the in-game mod list. The game needs this info to differentiate it from other mods.

It should often look like this:

    {
    "name": "MyMod",
    "blurb": "Here's my mod!",
    "desc": "Adds this music thing and that other cool thing, but mainly my favorite thing!",
    "author": "me, or not",
    "version": "version IDK"
    }
* **saveData.ini** : a save file that will register at minimum if the mod is enabled so that the game can load it on restart. It will also be necessary for storing data when the game stops.


***


# Lang Files
To add text to the game, you will often see the game/mods using the lang system, which allows for translations of everything. The system is simple, make a text file, give it an indicator for the language that file represents, and add some text to it.

To add text to it, you need a "key" and "value" pair.
For the game to register it, in each text file you need to set it's language type so that the game can sort the information.
For English, you would need to add 
`lang = "en"`
and it's the same for other languages, such as CU's built in spanish, you would use
`lang = "spa"`

Example: In a file I can add these values to give Pizzelle a name in the character select menu, and give them a name for their first new palette.
"dresser_PZ1" is a key, and "Pizzelle" would be it's value.

    lang = "en"
    dresser_PZ1 = "Pizzelle"
    dresser_PZ3 = "Painter Delight"

A basic template with some instructions can be found [here](https://github.com/user-attachments/files/23936944/english-template.txt).

To use lang in your code, use the lang_get_value(string) function to use a key to get the string of text you want, which will change based on the user's language.


***


# GIFS
Sprites don't only need to be added with PNG spritesheets, you can use animated GIFs as well. The main benefit of this is not having to make a spritesheet out of it, and you don't have to count the images. It is not recommended if you have a ton of sprites, it can work best if you have only a couple of sprites to add, and they have long animations.

Character sprites added as gifs are handled automatically like the images, and
to add GIFs through code, instead of using sprite_add(), you can use a similar sprite_add_gif() function. 
