This page is intended as a quick reference which you can refer to while using the tool. It is not intended as a replacement for the guided tutorials, so if you're feeling a little lost while reading this then head over to the [guided tutorials](Tutorials).

### Table of Contents

1. [Commands](#commands)<br>
&nbsp;1.1 [Alias command](#command-alias)<br>
&nbsp;1.2 [Brush command](#command-brush)<br>
&nbsp;1.3 [VoxelHelp command](#command-help)<br>
&nbsp;1.4 [Material command](#command-mat)<br>
&nbsp;1.5 [Material Mask command](#command-mask)<br>
&nbsp;1.6 [Undo command](#command-undo)<br>
&nbsp;1.7 [Undo Other command](#command-undoother)<br>
&nbsp;1.8 [Redo command](#command-redo)<br>
&nbsp;1.9 [Redo Other command](#command-redoother)<br>
&nbsp;1.10 [Reset command](#command-reset)<br>
&nbsp;1.11 [VoxelSniper command](#command-vs)<br>
2. [Brushes](#brushes)<br>

***
## <a name="commands"></a>1. Commands

A note on syntax of the usage strings, angle brackets (eg. `<foo>`) denote required arguments and square brackets (eg. `[bar]`) denote optional arguments. 

### <a name="command-alias"></a>1.1 Alias command
*Permissions:* `voxelsniper.command.alias`<br>
*Usage:* `/alias <target> [-g] <alias>=<value>`<br>

The alias command is used to define aliases which are then used by many of the other commands in order to increase your efficiency and provide quick access to more complicated functions. The `[target]` is one of several alias targets which are detailed below. The optional -g flag specifies whether this alias is global, in other words if this alias should be available to all users. Setting the -g flag requires the extra permission node `voxelsniper.command.alias.global`.

There are two alias targets available by default: brush, and material.

Brush aliases are applied to the brush command and can be used to alias a string to one or more brush parts. This alias target is used extensively to provide backwards comparability to old voxelsniper brush names.

Material aliases are applied to all of the material commands and may be used to provide shorthand or alternate names for materials which, lets be honest, are sometimes horrible named by default.

### <a name="command-brush"></a>1.2 Brush command
*Aliases:* `b`<br>
*Permissions:* `voxelsniper.command.brush`<br>
*Usage:* `/brush <brush [{args}]...>` or `/b #` to set your brush size

The brush command is one of the central and most important commands in VoxelSniper. It allows you to set your currently selected brush. Its syntax is made up of a chain of brush part specifications, where each specification is made up of a brush name and an optional set of arguments. Arguments are applied per-brush part and must be enclosed within curly braces, for example: `{key1=value1 key2=value2}`.

Before we get into a description of how to define a brush we should first mention a secondary function of this command which is the usage pattern of `/b #` which sets your brush size to the specified value.

>A key difference to how this command has worked in the past versions is that this value **may now be a floating point value**, for example you can now set your brush size to `/b 5.5` which would look the same as having a brush size of 5 and the true circle mode set in the old version of VoxelSniper.

Now into how to specify your brush, your selected brush is made up of a series of brush parts. Each part forms a discrete function and are generally divided into four categories. Shapes, masks, effects, and miscellaneous parts. Shapes define a region within the world to be acted on by other parts. Masks modify the region defined by a shape. Effects apply some function to the region. Anything else which performs an extraneous action falls into the miscellaneous category.

The brush parts defined with this command are chained together sequentially and executed in order. Although it should be noted that the output of a brush part is not limited to being the input of next next part but rather exists in a shared space which all subsequent parts have access to.

 Some examples:

`/b ball material`: This brush is made up of two parts, the ball brush part which is a shape and the material brush part which is an effect. Neither of the brush parts has any arguments passed to them. When executed the ball shape will be called first and will define a spherical shape around your targeted point with a radius set by your brush size. Next this region will be taken by the material brush part and acted on which will have the effect of setting every point in the region to your primary material.

`/b ball biome {jungle}`: This brush is similar to the previous example except that here the second brush part is the biome brush part which sets every point in the region to a specified biome. The biome brush part takes an argument which is passed to it by placing it within curly braces immediately after the biome brush part.
>Since the biome brush part only has one argument it can be specified without its key present, if a brush part has more than one argument then they must be specified with their keys in the following format `brushPart {key1=value1 key2=value2}`.

<br>
***To see a complete listing of valid brush parts and their arguments please see the [Brush documentation](#brushes) farther down this page.**

### <a name="command-help"></a>1.3 VoxelHelp command
*Aliases:* vhelp<br>
*Permissions:* `voxelsniper.command.help`<br>
*Usage:* `/voxelhelp <brush part>`

This command provides in-game help information on the various brush parts. To use it simply specify the brush part name that you would like more information on. For example, `/voxelhelp ball` would give more information on the ball brush part.

### <a name="command-mat"></a>1.4 Material command
*Aliases:* v<br>
*Permissions:* `voxelsniper.command.material`<br>
*Usage:* `/material <material>`

This command sets your primary material. Material aliases are applied to the material argument.

### <a name="command-mask"></a>1.5 MaskMaterial command
*Aliases:* vr<br>
*Permissions:* `voxelsniper.command.materialmask`<br>
*Usage:* `/maskmaterial <material>`

This command sets your secondary material (also known as your replace material). Material aliases are applied to the material argument.

### <a name="command-undo"></a>1.6 Undo command
*Aliases:* u<br>
*Permissions:* `voxelsniper.command.undo`<br>
*Usage:* `/undo [n]`

This command will undo one or more of your recent changes. If the *n* argument is specified then n changes are undone, otherwise a single change is undone. By default 30 recent changes are stored per user, although this is modifiable with configuration.

>If the server is restarted then all player undo queues are cleared.

### <a name="command-undoother"></a>1.7 UndoOther command
*Aliases:* uu<br>
*Permissions:* `voxelsniper.command.undoother`<br>
*Usage:* `/undoother <name> [n]`

This command undoes one or more changes from *another player's* undo queue. If the *n* argument is specified then n changes are undone, otherwise a single change is undone. By default 30 recent changes are stored per user, although this is modifiable with configuration.

>This command will still function if the player is offline. However, like the standard undo command all players undo queues are cleared on server restart.

<span>
> At this time this command does not attempt to match partial names. Will change soon.

### <a name="command-redo"></a>1.8 Redo command
*Permissions:* `voxelsniper.command.redo`<br>
*Usage:* `/redo [n]`

This command will redo one or more previously undone changes. The same limitations of the undo command still apply.

### <a name="command-redoother"></a>1.9 RedoOther command
*Permissions:* `voxelsniper.command.vs`<br>
*Usage:* `/redoother <name> [n]`

Similar to the UndoOther command this command will redo the specified player's last n (or 1 if n is not specified) undone changes.

### <a name="command-reset"></a>1.10 VoxelReset command
*Aliases:* d<br>
*Permissions:* `voxelsniper.command.reset`<br>
*Usage:* `/voxelreset`

Resets all of your settings to the default values. Some things modified are your personal brush settings, your current brush, and your material settings. Things such as stored aliases are not reset.

### <a name="command-vs"></a>1.11 VoxelSniper command
*Aliases:* vs<br>
*Permissions:* `voxelsniper.command.vs`

This command is designed for getting and setting runtime information and various debug options. It's functions are split between a number of sub-commands. The subcommands are accessed by `/voxelsniper [subcommand] <args>`.

**version**<br>
*Usage:* `/voxelsniper version`<br>
Displays information on the currently version of voxelsniper which is loaded.

**range**<br>
*Usage:* `/voxelsniper range #`<br>
This subcommand sets the maximum range of a snipe. For example, if your range is set to 5 even if you are aiming at a target 15 blocks away your selected brush will still execute 5 blocks away from you.

**unittest**<br>
*Usage:* `/voxelsniper unittest`<br>
This debug commands executes a variety of tests in-game to test that the system is working correctly. This is very useful when you think you have encountered a bug within VoxelSniper and would like to validate its internal integrity.

>**WARNING: The unit test performed executes small brushes a short distance from your position and may be destructive. Do not execute this command near to anything you care about.**

***
## <a name="brushes"></a>2. Brushes
