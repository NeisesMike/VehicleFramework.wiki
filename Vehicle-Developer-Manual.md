## Introduction
If you are here, then you want to add your own custom vehicle to the game. I will guide you through the process; it's quite easy.

If you'd rather watch a video than read this text: link_to_video


## The Big Idea
At the top level, what we want is to implement the abstract `ModVehicle` class. Then we must create a trivial patch which registers our new vehicle with the VehicleFramework. The VehicleFramework takes care of a great many things for us. In fact, we are not required to write any logic at all for the operation of the vehicle in-game. We must only provide the vehicle model and a list of certain associated GameObjects and configuration values. In other words, if you have a vehicle model, then you're almost completely finished. What follows is a description of the members of the abstract ModVehicle class and a guide for how to associate these members to your model.

## The Abstract ModVehicle class
### GameObject VehicleModel
This is just a test to see what the text will look like on the page. In other words, the quick brown fox jumps over the lazy dog. That's a sentence which is known to press every key on the keyboard. This is useful if you are the type of person who likes to consider that they know a thing or two about keyboards, if you know what I mean. What I'm really trying to say is that 
### GameObject StorageRootObject
### GameObject ModulesRootObject
### List<VehiclePilotSeat> PilotSeats
### List<VehicleHatchStruct> Hatches
### List<VehicleStorage> InnateStorages
### List<VehicleStorage> ModularStorages
### List<VehicleUpgrades> Upgrades
### List<VehicleBattery> Batteries
### List<GameObject> NavigationPortLights
### List<GameObject> NavigationStarboardLights
### List<GameObject> NavigationPositionLights
### List<GameObject> NavigationWhiteStrobeLights
### List<GameObject> NavigationRedStrobeLights
### List<GameObject> WalkableInteriors
### List<GameObject> WaterClipProxies
### List<GameObject> CanopyWindows
### List<GameObject> NameDecals
### List<GameObject> TetherSources
### GameObject ControlPanel
### GameObject BoundingBox
### List<VehicleBattery> BackupBatteries
### List<VehicleFloodLight> HeadLights
### List<VehicleFloodLight> FloodLights

