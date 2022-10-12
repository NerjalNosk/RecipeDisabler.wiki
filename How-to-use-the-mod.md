## How it works

The main functionality of the mod depends on two specific values: the *disabled IDs*, and the *kepts IDs*.

Upon data loading and recipes registering[[*]](# "only with mods using hardcoded recipes which have implemented compatibility"), the mod will check if any recipe is to be disabled, and then prevent it to be loaded if need be.

Although you may remove all ways for the players to craft an item, this mod **does not** unregister the item! It will still exist and be very well existing in lists for mods such as [REI](https://github.com/shedaniel/RoughlyEnoughItems) or [EMI](https://github.com/emilyploszaj/emi), just as the creative inventory. This mod only allows you to reduce the player's options to craft an item, or to change the way to get further in the game.

This mod's first aim is to  be a tool for modpack developers and server administrators, in order to customize gameplay how they wish. It is, indeed, only needed on the server side, for recipes are handled on the server, rather than the client. Yet, it is still usable for solo playing, for those who wish to spice up their gameplay.

## How to setup the mod

Just add the right file into the mod folder, start the game, and the mod will generate the config file on its own.

You can then either use the config file itself, or the in-game command, to edit the config. Please notice that the command only affects which recipes are to be disabled or not.

## The command

The command is an in-game option to edit the mod config. Although quite limited, it allows an easier and foolproof way of editing the config, without any formatting issue, and with auto-completion suggestions as a reference as of which recipes would be affected.

Of course, the command requires OP privileges.

The command comes with a few arguments: 
 * `disable <target:id>`: adds the `target` ID or regex to the disabled IDs, thus preventing all further load of any matching recipe.
 * `enable <target:id>`: removes the specified `target` ID from the disabled IDs (if present), thus not anymore preventing any further load of matching recipe.
 * `keep <target:id>`: adds the `target` ID or regex to the kept IDs, thus preventing any matching recipe from being disabled.
 * `unkeep <target:id>: removes the specified `target` ID from the kept IDs (if present), this not anymore preventing any further disabling of matching recipe.
 * `save`: Saves the current in-game config to the config file (*config/recipeDisable.json5*).
 * `list <disabled|kept> <page:int>`: shows the corresponding list of registered templates. Splits display into pages of 9 elements, the default page is 1.
 * `list resources <disabled|kept> <page:int>`: shows the recipes and resources that met the requirements to either have been kept loaded, or disabled

## The config file

The config file is registered as `config/recipeDisable.json5`, and is a regular documented JSON5 file.

The default template can be found [here](../tree/master/src/main/resources/recipeDisable.json5 "Default 1.18.2 file. Version differences listed below").

**Differences between versions**
 * N/A