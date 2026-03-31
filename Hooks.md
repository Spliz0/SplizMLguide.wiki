Hooks are the main way of "inserting" code into the game. Allowing you to stop, overwrite, and modify how parts of the game work,most easily and efficiently.

In your mods' folder, you will have a folder system for all of your hooks.

Their capabilities are a lot, and I cannot explain it in this wiki without cluttering it all up or having massive pages. I decided to instead make a practical approach of having 
a folder which would serve the purpose of showing you what a hooks folder would look like, and you can explore it to see every hook available to you, with an explanation and example.


[You can get the Reference/Template here.](https://github.com/Spliz0/SplizMLguide/blob/main/assets/templates/hookTemplates.zip)

Apart from that, here are some basics of hooks.
***

### What are hooks exactly?
- Hooks are snippets of code that do not run until called, so it is okay to use variables in them that won't be set up when the game starts.

### How do they work?
- Hooks are loaded by a function run inside of objects, so that means you can check and modify variables inside of that object when your hook is used.
Take player/prestate as an example. The hook runs inside of the player object, so you can reference the "character" variable directly instead of calling for obj_player1.character every time.

### How can I use them best?

- Whenever there is something you want to do, always check if there is a hook for it first that can apply to it. Such as spawning something when pizzaface is dead, you can start it up in the pizzaface/destroy hook.

- Modded Hooks are possible. What that means is you can create your own hooks that affect YOUR mod! It only has extremely nich uses though. Generally, any mods with their own hooks will have documentation about them included.