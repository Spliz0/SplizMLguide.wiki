# Lang Files
To add text to the game, you will often see the game/mods using the lang system, which allows for translations of everything. The system is simple, make a text file, give it an indicator for the language that file represents, and add some text to it.

To add text to it, you need a "key" and "value" pair.
For the game to register it, in each text file you need to set it's language type so that the game can sort the information.
For English, you would need to add 
`lang = "en"`
and it's the same for other languages, such as CU's built in spanish, you would use
`lang = "spa"`

Example: In a file I can add these two values to give Pizzelle a name in the character select menu, and give them a name for their first new palette.
"dresser_PZ1" is a key, and "Pizzelle" would be it's value.

`dresser_PZ1 = "Pizzelle"`

`dresser_PZ3 = "Painter Delight"`

A basic template with some instructions can be found [here](https://github.com/Spliz0/SplizMLguide/blob/main/assets/templates/english-template.txt)

To use lang in your code, use the lang_get_value(string) function to use the key to get the string of text you want, which will change based on the user's language.