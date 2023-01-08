As of version 8.4.0, VoxelSniper Reimagined offers a PlotSquared integration. This integration allows VoxelSniper actions to be restricted to (a) certain region(s).

## What it does:  
When a player tries to use a brush. The integration will check all the action that the brush performs, and only allow the ones that take place in a plot that the player owns or is a member of (trusted).
If a player has the permission `voxelsniper.bypass.plotsquared`. Then all actions are automatically allowed

## Enabling the integration.
By default, the integration is **disabled**. If you would like to make use of it, then go to the voxelsniper config.yml and edit/add the following line so it says: `plotsquared-integration-enabled: true` 