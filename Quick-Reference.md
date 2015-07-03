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

Sets up aliases for use within other commands, available targets are `brush` for aliasing brush names and `material` for aliasing material names.
[Additional information](https://github.com/TVPT/VoxelGunsmith/wiki/Commands#11-alias-command)

### <a name="command-brush"></a>1.2 Brush command
*Aliases:* `b`<br>
*Permissions:* `voxelsniper.command.brush`<br>
*Usage:* `/brush <brush...>` or `/b #` to set your brush size

The brush command is one of the central and most important commands in VoxelSniper. It allows you to set your currently selected brush. Its syntax is made up of a chain of brush part names. The brush parts are generally divided into four categories. Shapes, masks, effects, and miscellaneous parts. Shapes define a region within the world to be acted on by other parts. Masks modify the region defined by a shape. Effects apply some function to the region. Anything else which performs an extraneous action falls into the miscellaneous category.

As a secondary function you can also specify your brush size using `/b #` where # is an integer or floating point number.
[Additional information](https://github.com/TVPT/VoxelGunsmith/wiki/Commands#12-brush-command)

### <a name="command-help"></a>1.3 VoxelHelp command
*Aliases:* vhelp<br>
*Permissions:* `voxelsniper.command.help`<br>
*Usage:* `/voxelhelp <brush part>`

This command provides in-game help information on the various brush parts.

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
This is a quick overview of available brushes, and their parameters. Unless specified all actions listed are triggered with your primary tool (right click with an arrow by default), a secondary action is sometimes mentioned which is triggered with your secondary tool (right click with gunpowder by default). If no secondary action is specified then the action of using your secondary tool will cause the target block to be changed to one block before your usual target block.

Planned but not yet implemented brushes are marked with *(Not-Yet-Implemented)* and will have no information on parameters.

### <a name="brushes-shape"></a>2.1 Shape Brushes

This category of brushes includes brushes which defile a region of the world to be acted on by subsequent brushes.

Available shape brushes are:
- `ball` - A sphere with a radius defined by your brush size.
- `voxel` - A cube with a side length of twice your brush size plus one.
- `disc` - A cylinder with a radius defined by your brush size and a height of one.
<br>&emsp;&emsp;Parameters: `face` (boolean) - if the disc should align it self to your targeted face.
- `snipe` - A single block selection
- `cylinder` - A cylinder with a radius defined by your brush size and a height defined by a parameter.
<br>&emsp;&emsp;Parameters: `face`(boolean) - If the cylinder should align itself to your targeted face.
<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; `height` (number) - The height of the cylinder.
- `ellipse` - An elliptical cylinder with radius and height defined by parameters.
<br>&emsp;&emsp;Parameters: `face`(boolean) - If the ellipse should align itself to your targeted face.
<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; `height` (number) - The height of the cylinder.
<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; `rx` (number) - The radius of the x axis.
<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; `ry` (number) - The radius of the y axis.
- `ellipsoid` - A three-dimensional ellipsoid with radii definde by parameters.
<br>&emsp;&emsp;Parameters:&emsp; `rx` (number) - The radius of the x axis.
<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; `ry` (number) - The radius of the y axis.
<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; `rz` (number) - The radius of the z axis.
- `voxeldisc` - Similar to the disc but defined by a square with a side length of `2*size+1`.
<br>&emsp;&emsp;Parameters: `face`(boolean) - If the voxeldisc should align itself to your targeted face.
- `dome` - A hollow half sphere. *(Not-Yet-Implemented)*
- `line` - The secondary action selects the first point, each primary action after defines a line between the first point and the target of your primary action. *(Not-Yet-Implemented)*
- `spline` - Defines a curved line through your selected points with a variety of options. *(Not-Yet-Implemented)*
- `ring` - Defines a flat ring shape with a radius defined by your brush size and an inner radius from a parameter. *(Not-Yet-Implemented)*
- `torus` - A doughnut shape. *(Not-Yet-Implemented)*
- `three-point circle` - Allows defining a 2-d area by selecting three points, the circles edge will pass through each of these points. *(Not-Yet-Implemented)*
- `triangle` - Allows selecting three points which define the corners of a triangle. *(Not-Yet-Implemented)*
- `custom` - Allows creating fully custom shapes by selecting a region, all blocks of your selected material within this region will define your custom brush shape. *(Not-Yet-Implemented)*