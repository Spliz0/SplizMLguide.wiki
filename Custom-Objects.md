Creating custom objects is probably the easiest part. The hard part is knowing how to use it's potential.

To create a custom object, make a folder inside of your mods' main folder, and inside of that create folders with the name of your objects. **Object names cannot be reused, so create a unique name for each of them.**

Custom objects can be created by your code directly by name, but when in the game all of them will be presented as obj_mod_object. That is the key to knowing what is modded and what is not. 

### Referencing Mod Objects
**This is ESSENTIAL to know. You CANNOT reference your objects directly by name after you create them.**
This means you cannot use something like "if instance_exists()".

Each obj_mod_object holds its crucial information in a struct "__OBJECT".
You can use it to pull that information when using the with() process in your code. The main use is calling for __OBJECT.name so you can check for a string of a name and make your objects interact, such as the player colliding with a modded collectable item.
There is one other way however, and that is by creating a variable that you can assign an object to. 

Example:
    MOD_GLOBAL.Controller = instance_create(1,1,obj_myobject)

You can use this to reference an important object you will call on a lot in your code, but of course this method only works best for controller objects. Controller objects are spawned once and used to run code for the rest of the mod's duration outside of hooks. If you don't have a controller object, your mod can't run it's code outside of hooks.

### Code
Any kind of event code that you can normally add using Gamemaker Live can be added to your custom object in separate .gml files.
Examples are create, cleanup, destroy, alarm0 through 12, and roomstart. 
Look up the actual general GML guide to get into the specifics of all you can add and do.

You can also add a mask for the object using just a "mask" variable instead of mask_index for that object.