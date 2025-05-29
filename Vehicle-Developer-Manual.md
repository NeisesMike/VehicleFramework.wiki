If you have never written a Subnautica mod, this isn't the best place to start.

The best place to start is [mroshaw's modding tutorial](https://mroshaw.github.io/).

## Video Tutorials

[Video Guide to make a Submersible from scratch](https://www.youtube.com/watch?v=hNy66ixct9c&ab_channel=Mikjaw)

[Video Guide to make a Submarine out of a Submersible](https://www.youtube.com/watch?v=5QOCpUdpT-I&ab_channel=Mikjaw)

## Required Steps for New Vehicles

1. You must already have a 3D model. This guide won't help you with this.
2. You must import the 3D model into Unity and use the model [to create a prefab](https://docs.unity3d.com/Manual/CreatingPrefabs.html).
3. You must add Colliders to your prefab in order to [create the vehicle's collision model](https://github.com/NeisesMike/VehicleFramework/wiki/Collision-Model).
4. You must [export your finished prefab in an AssetBundle](https://github.com/NeisesMike/VehicleFramework/wiki/Export-a-Vehicle-Model-in-an-Asset-Bundle).
5. You must build the [BepInEx plugin that will register your vehicle with Vehicle Framework](https://github.com/NeisesMike/VehicleFramework/wiki/Simple-Submersible).
6. You must put the .dll from your plugin and your AssetBundle in the BepInEx plugins folder.

After that, you should be able to start Subnautica to [test your mod](https://github.com/NeisesMike/VehicleFramework/wiki/Testing-your-Vehicle).

## Optional Features for Vehicles

* [Max Health](https://github.com/NeisesMike/VehicleFramework/wiki/Max-Health)
* [Mass](https://github.com/NeisesMike/VehicleFramework/wiki/Mass)
* [Recipe](https://github.com/NeisesMike/VehicleFramework/wiki/Recipe)
* [Batteries](https://github.com/NeisesMike/VehicleFramework/wiki/Batteries)
* [Upgrades Interfaces](https://github.com/NeisesMike/VehicleFramework/wiki/Upgrades-Interface)
* [Headlights and Floodlights](https://github.com/NeisesMike/VehicleFramework/wiki/Lights)
* [Databank Configuration](https://github.com/NeisesMike/VehicleFramework/wiki/Databank-Configuration)
* [Sprites](https://github.com/NeisesMike/VehicleFramework/wiki/Sprites)
* [Vehicle Names](https://github.com/NeisesMike/VehicleFramework/wiki/Vehicle-Name)
* [Pilot Seats](https://github.com/NeisesMike/VehicleFramework/wiki/Pilot-Seats)
* [Hatches](https://github.com/NeisesMike/VehicleFramework/wiki/Hatches)
* [Storage Spaces](https://github.com/NeisesMike/VehicleFramework/wiki/Storage)
* [Bounding Box](https://github.com/NeisesMike/VehicleFramework/wiki/Bounding-Box)
* [Crush Damage](https://github.com/NeisesMike/VehicleFramework/wiki/Crush-Damage)
* [Cameras](https://github.com/NeisesMike/VehicleFramework/wiki/Cameras)
* [Arms](https://github.com/NeisesMike/VehicleFramework/wiki/Setting-up-a-vehicle-to-accept-Arms)
* [Creating a Ping Sprite](https://github.com/NeisesMike/SubnauticaAtramaVehicle/wiki/Creating-a-Ping-Sprite)
* [Custom Autopilot Voice](https://github.com/NeisesMike/SubnauticaAtramaVehicle/wiki/Adding-a-Vehicle-Voice)
* [Custom Engines](https://github.com/NeisesMike/VehicleFramework/wiki/Engines)
* [Custom Engine Sounds](https://github.com/NeisesMike/SubnauticaAtramaVehicle/wiki/Adding-Engine-Sounds)
* [Water Clip Proxies](https://github.com/NeisesMike/VehicleFramework/wiki/Water-Clip-Proxies)
* [Canopy Windows](https://github.com/NeisesMike/VehicleFramework/wiki/Canopy-Windows)
* [Leviathan Grab Point](https://github.com/NeisesMike/VehicleFramework/wiki/Leviathan-Grab-Point)
* [Lava Larva Attach Points](https://github.com/NeisesMike/VehicleFramework/wiki/Lava-Larva-Attach-Points)
* [Shaders](https://github.com/NeisesMike/VehicleFramework/wiki/Shaders)
* [Name Decals](https://github.com/NeisesMike/VehicleFramework/wiki/Sub-Name-Decals)
* [Recoloring (Moonpool)](https://github.com/NeisesMike/VehicleFramework/wiki/Recoloring-in-the-Moonpool)

### Submarine-Exclusive Optional Features

* [Tether Sources](https://github.com/NeisesMike/VehicleFramework/wiki/Tether-Sources)
* [Fabricator](https://github.com/NeisesMike/VehicleFramework/wiki/Fabricator)
* [Control Panel](https://github.com/NeisesMike/VehicleFramework/wiki/Control-Panel)
* [Interior Lights](https://github.com/NeisesMike/VehicleFramework/wiki/Interior-Lights)
* [Navigation Lights](https://github.com/NeisesMike/VehicleFramework/wiki/Navigation-Lights)
* [Custom Colors](https://github.com/NeisesMike/SubnauticaAtramaVehicle/wiki/Mod-Vehicles-and-Custom-Colors)

### Helpful Signals/Interfaces (from Vehicle Framework)

* IPlayerListener (detail to follow)
* IAutoPilotListener (detail to follow)
* ILightsStatusListener (detail to follow)
* IPowerChanged (detail to follow)
* IPowerListener (detail to follow)
* IScuttleListener (detail to follow)
* IVehicleStatusListener (detail to follow)

### Helpful Signals/Interfaces (from Subnautica itself)

* IHandTarget (detail to follow)
* IOnTakeDamage (detail to follow)
* ICraftTarget (detail to follow)
* IProtoTreeEventListener (detail to follow)
* LiveMixin.onHealDamage (detail to follow)
* ItemsContainer.onAddItem (detail to follow)
* ItemsContainer.onRemoveItem (detail to follow)
* Equipment.onEquip (detail to follow)
* Equipment.onUnequip (detail to follow)


## To Infinity and Beyond
There are dozens of other virtual fields in ModVehicle that you can override, but I'm not going to talk about them here. If you want to override those, you're an advanced user; you can probably figure it out yourself. If you need help, reach out on the [Vehicle Framework Discord Server](https://discord.com/invite/GnzX29KpKQ).

## Old Big Guides
You probably don't want to use these. If you can find the information anywhere above, you should prefer it there. I don't think these guides have anything new to say, and a lot of their information is outdated. But I'm not comfortable killing them yet.

* [Setting up my vehicle in Unity](https://github.com/NeisesMike/SubnauticaAtramaVehicle/wiki/Setting-up-your-vehicle-GameObject-(in-Unity))
* [Writing the C# for my vehicle mod](https://github.com/NeisesMike/SubnauticaAtramaVehicle/wiki/Writing-the-C%23-for-your-Vehicle-Mod)
