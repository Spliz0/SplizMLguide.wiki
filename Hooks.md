Hooks are the main way of "inserting" code into the game. Allowing you to stop, overwrite, and modify how parts of the game work very easily and efficiently.

In your mods' folder, you will have a folder system for all of your hooks.

They have a lot of power and potential, and I cannot explain all of them individually without cluttering this guide up or having massive pages. So, I decided to make a practical approach,
an example folder which shows what a full hooks folder would look like, and you can explore it to see every hook available to you, with an explanation and example.


[You can get the Reference/Template here.](https://github.com/Spliz0/SplizMLguide/blob/main/assets/templates/hookTemplates.zip)

Apart from that, here are some basics of hooks!
***

### What are hooks exactly?
- Hooks are snippets of code that do not run until called, so it is okay to use variables in them that won't be set up when the game starts.

### How do they work?
- Hooks are loaded and run inside of objects, so that means when your hook code runs, you can check and modify variables inside of the object it is happening in.
Take player/prestate as an example. The hook runs inside of the player object, so you can reference the "character" variable directly instead of specifying for obj_player1.character every time.

### How can I use them best?

- Whenever there is something you want to do, always check if there is a hook for it first that can apply to it. Such as spawning something when pizzaface is dead, you can start it up in the pizzaface/destroy hook.

- Modded Hooks are possible. What that means is you can create your own hooks that affect YOUR mod! It only has fairly niche uses though. Generally, any mods with their own hooks will have documentation about them included.