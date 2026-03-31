Creating level Modifiers can be very interesting and requires good setup, but it's the least documented type of mod. Here's what you need.

For the examples here I will be pretending to create a modifier called "BoomMode".

# Init
When decided on your modifier name, just add it to the MODIFIERS struct by using your init.gml file, predisabled.
Also add any sprites if you want for the modifier Icons that you will be using. You can add them all into one sprite if you want, if you have multiple.

EX:

     MODIFIERS.BoomMode = 0;
     MOD_GLOBAL.spr_BoomModeIcon = sprite_add(MOD_PATH + "/sprites/modifiericon.png",1,0,0,0,0)
     global.spr_BoomExplosion = sprite_add(MOD_PATH + "/sprites/explosion.png",3,0,0,0,0)



# Hooks
Plenty of hooks will be able to help your modifier work and look best.

## modifier/geticon
Check for the name of the modifier, and return a sprite and the image from it you want to be the icon for that modifier. (Remember to start from 0) This returned image will be what shows on the modifier select, titlecard, and pause menu.

EX:

    if argument0 == "BoomMode"
    {
     return
     {
     sprite: MOD_GLOBAL.spr_BoomModeIcon,
     image: 0
     }
    }

## modifier/reset
When all of the modifiers are reset to 0, you will need to foolproof and set yours as well. Disable your modifier when exiting a level and you can do any setup you need to do to for the modifier being disabled like destroying/disabling objects or changing sprites. You can also do anything that happens when actually restarting the level as well of course.

EX:

    (if global.leveltosave == -4)
    {
    MODIFIERS.BoomMode = 0;
     with (obj_mod_object)
     { 
     if __OBJECT.name == "obj_BoomModeController"
     {instance_destroy();}
     }
    }


## modifier/menu
Finally, adding it to the actual modifiers menu so you can use it.
When adding it, you can run checks in the hook.

For example: If you don't want the modifier to appear in the tutorial, tricky treat, or another weird level it might not work in. 

But to actually add it in, you can use the add_modifier() function with the following parameters:
* "Name": the name, should be the same as the variable you set in the init file.
* "Colour": a 6 digit/character HEX color code, the color associated with your modifier, and the modifier menu background will shift to this color when previewing it.
* "Draw Function": an actual code method that allows you to set the code that will run when previewing your modifier, so that you can show the player something about how your modifier works. 

You can use the premade variable "val" to check if your modifier is selected to show something different when it's toggled. You can also use "width" and "height" to draw sprites and text relative to the preview box.

EX:

    if level == "tutorial" exit;
    add_modifier("BoomMode",#ff00ff,function (val)
    {
    static elapsed = 0;
    elapsed += 0.35;
    
    draw_sprite(global.spr_BoomExplosion, elapsed, width/2, height/2) 
    // This places it in the center of the preview frame and animated based on the "elapsed" variable, modifier will not show for the tutorial

    });