# Operations represent the changes that a brush will make in an event. An operation is a singular changed block, entity or biome.

Currently the following operations are available:
* [BiomeOperation](#biomeoperation)
* [BlockOperation](#BlockOperation)
* [CustomOperation](#CustomOperation)
* [EntitySpawnOperation](#EntitySpawnOperation)
* [EntityRemoveOperation](#EntityRemoveOperation)

## BiomeOperation  
A BiomeOperation represents the changing of the biome at a specific location. It contains the following values:  
location, oldBiome and newBiome.  
The newBiome is mutable in case a different biome is assigned by an event listener.  

## BlockOperation
A BlockOperation represents the changing of the BlockData at a specific location. It contains the following values:  
location, oldBlockData and newBlockData.  
The newBlockData is mutable.  

## CustomOperation
A custom operation represents an operation that is not supported by other operations. Brushes that use this operation handle their own operate logic.  
This operation contains the following values: location and context.  
context is an enumeration which can have the following values:     PLAYERLOCATION, TARGETLOCATION, OTHER  

## EntitySpawnOperation
An EntitySpawnOperation represents the spawning of an entity at a location. It contains the following values:  
location and entityType. EntityType is mutable

## EntityRemoveOperation
An EntityRemoveOperation represents the removal of an entity in the world. It contains the following values:  
location and entity