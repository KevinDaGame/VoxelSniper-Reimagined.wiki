This page is intended as a quick reference which you can refer to while using the tool. It is not intended as a replacement for the guided tutorials, so if you're feeling a little lost while reading this then head over to the [guided tutorials](Tutorials).

### Table of Contents

1. [Commands](#commands)<br>
&nbsp;1.1 [Alias command](#command-alias)<br>
&nbsp;1.2 [Brush command](#command-brush)<br>
&nbsp;1.11 [VoxelSniper command](#command-vs)<br>
2. [Brushes](#brushes)<br>

***
## <a name="commands"></a>1. Commands

### <a name="command-alias"></a>1.1 Alias command
*Permissions:* `voxelsniper.command.alias`<br>
*Usage:* `/alias [target] <-g> alias=value`<br>

The alias command is used to define aliases which are then used by many of the other commands in order to increase your efficiency and provide quick access to more complicated functions. The `[target]` is one of several alias targets which are detailed below. The optional -g flag specifies whether this alias is global, in other words if this alias should be available to all users. Setting the -g flag requires the extra permission node `voxelsniper.command.alias.global`.

There are two alias targets available by default: brush, and material.

Brush aliases are applied to the brush command and can be used to alias a string to one or more brush parts. This alias target is used extensively to provide backwards comparability to old voxelsniper brush names.

Material aliases are applied to all of the material commands and may be used to provide shorthand or alternate names for materials which, lets be honest, are sometimes horrible named by default.

### <a name="command-brush"></a>1.2 Brush command
*Aliases:* `b`<br>
*Permissions:* `voxelsniper.command.brush`<br>
*Usage:* `/brush [brush <{args}>...]`<br>

The brush command is one of the central and most important commands in VoxelSniper. It allows you to set your currently selected brush. Its syntax is made up of a chain of brush part specifications, where each specification is made up of a brush name and an optional set of arguments. Arguments are applied per-brush part and must be enclosed within curly braces, for example: `{key1=value1 key2=value2}`. 

>To see valid brush parts and their arguments please see the [Brush documentation](#brushes) farther down this page.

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
