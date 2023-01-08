As of version 8.4.0, VoxelSniper Reimagined offers a WorldGuard integration. This integration allows VoxelSniper actions to be restricted to (a) certain region(s).

## What it does:  
When a player tries to use a brush. The integration will check all the action that the brush performs, and only allow the ones that take place in a region with a Build flag. All other actions will be discarded.  
If a player has the permission `voxelsniper.bypass.worldguard`. Then all actions are automatically allowed

## Enabling the integration.
By default, the integration is **disabled**. If you would like to make use of it, then go to the voxelsniper config.yml and edit/add the following line so it says: `worldguard-integration-enabled: true` 