## Introduction
If you are here, then you want to add your own custom vehicle to the game. I will guide you through the process; it's quite easy.

If you'd rather watch a video series than read this text, then [check this out]() (video guide planned).


## The Big Idea
At the top level, what we want is to implement the abstract `ModVehicle` class. After that, we must create a trivial patch which registers our new vehicle with the VehicleFramework. The VehicleFramework takes care of a great many things for us. In fact, we are not required to write any logic at all for the operation of the vehicle in-game. We must only provide the vehicle model and a list of certain associated GameObjects and configuration values. In other words, if you have a vehicle model, then you're almost completely finished. What follows is a description of the members of the abstract `ModVehicle` class and a guide for how to associate these members to your model.

## The High Level Procedure
1. Prepare the vehicle model. You can use a free tool like Blender for this.
2. Prepare other optional visual assets. See [Visual Assets](https://github.com/NeisesMike/SubnauticaAtramaVehicle/wiki/Vehicle-Developer-Manual#visual-assets) for more information.
3. Wrap all these things up in an AssetBundle. See [the guide](https://github.com/NeisesMike/SubnauticaAtramaVehicle/wiki/AssetBundles-and-Subnautica-Mods) to learn how to use AssetBundles in modding.
4. Add VehicleFramework.dll as a reference in your Visual Studio project (or the Rider equivalent if you use that).
5. Implement the abstract `ModVehicle` class. See its own section below. See [the Atrama](https://github.com/NeisesMike/SubnauticaAtramaVehicle/blob/10f4deeb684be10658a5b0621b7272187804cd3e/Atrama/Atrama/Atrama.cs#L16) for an example.
6. Write a patch which registers your vehicle. See [how the Atrama does it](https://github.com/NeisesMike/SubnauticaAtramaVehicle/blob/10f4deeb684be10658a5b0621b7272187804cd3e/Atrama/Atrama/Atrama.cs#L55).

If everything is okay, your vehicle will be added to the game and will become available as soon as you have a Mobile Vehicle Bay.

## Visual Assets
1. The ping sprite is a 128x64 png which will be used as an icon to indicate the vehicle's location on both the Player HUD and the Map mod (if it's being used).
2. The constructor sprite will be used in the vehicle's entry in the Mobile Vehicle Bay.
3. ???

## The Abstract ModVehicle class

### string vehicleDefaultName
This is the only member here you are not required to implement, but I'm sure you'll want to give your vehicle a name.

### GameObject VehicleModel
This is the root GameObject of your vehicle. All other GameObjects of your vehicle should be children under this GameObject. In other words, the transform.root of any GameObject in your vehicle should return this VehicleModel object.

### GameObject CollisionModel
This refers to the collection of every collider that makes up the "exterior shell" of your vehicle. This field is not used at this time.

### GameObject StorageRootObject
This is an empty GameObject under which your items are stored. I think I can factor this out.

### GameObject ModulesRootObject
This is an empty GameObject under which your upgrades are stored. I think I can factor this out.

### List<VehiclePilotSeat> PilotSeats
```cs
public struct VehiclePilotSeat
{
    public GameObject Seat;
    public GameObject SitLocation;
    public Transform LeftHandLocation;
    public Transform RightHandLocation;
    public Transform ExitLocation;
}
```
`Seat` is the actual chair you'll click on to begin piloting. `SitLocation` is where the Player will snap. That is, the player will actually sit here. `LeftHandLocation` refers to the left hand handle of the steering wheel. `ExitLocation` is where the Player will be placed upon exiting pilot-mode.

### List<VehicleHatchStruct> Hatches
```cs
public struct VehicleHatchStruct
{
	public GameObject Hatch;
	public Transform EntryLocation;
	public Transform ExitLocation;
	public Transform SurfaceExitLocation;
}
```
`Hatch` is the actual object you'll click on to enter and exit the vehicle. `EntryLocation` is where the Player will end up upon clicking the Hatch to enter the vehicle. `ExitLocation` is the same, but for exiting the vehicle. `SurfaceExitLocation` is just like ExitLocation, except that it must allow clearance for the Player to exit in a standing position. That is, if the player exits to the top of the vehicle, SurfaceExitLocation must be high enough off the top so that the Player's feet don't clip into the vehicle.

### List<VehicleStorage> InnateStorages
```cs
public struct VehicleStorage
{
	public GameObject Container;
	public int Height;
	public int Width;
}
```
`Container` is the actual object you'll click on to access this container. `Height` and `Width` describe the dimensions of the container. That is, you'll be able to store Height*Width number of items in this container.

"Innate" storage containers are those that are always present on the ship. A newly-built vehicle comes pre-equipped with innate storage containers, which cannot be removed.

### List<VehicleStorage> ModularStorages
```cs
public struct VehicleStorage
{
	public GameObject Container;
	public int Height;
	public int Width;
}
```
`Container` is the actual object you'll click on to access this container. `Height` and `Width` describe the dimensions of the container. That is, you'll be able to store Height*Width number of items in this container.

"Modular" storage containers are those that are added via storage upgrades. These containers are added and removed programmatically as the upgrades are added and removed. Your vehicle should look good with or without these containers being visible. You should add as many containers to the model as you allow upgrade modules to be added. That is, every Storage Upgrade Module added should actually add a storage container.

### List<VehicleUpgrades> Upgrades
```cs
public struct VehicleUpgrades
{
	public GameObject Interface;
}
```
`Interface` is the "Upgrade Console Panel" that you use to add and remove upgrades to your vehicle.

### List<VehicleBattery> Batteries
```cs
public struct VehicleBattery
{
	public GameObject BatterySlot;
}
```
`BatterySlot` is what you will click to initiate a battery reload. That is, you will click BatterySlot when you want to change out a dead power cell. There should be one BatterySlot for each Power Cell you want the vehicle to be able to use at the same time.

### List<VehicleBattery> BackupBatteries
```cs
public struct VehicleBattery
{
	public GameObject BatterySlot;
}
```
`BatterySlot` is what you will click to initiate a battery reload. That is, you will click BatterySlot when you want to change out a dead power cell. 

This backup battery will be reserved for the Auto-Pilot to use at its own discretion. For example, if your vehicle completely dies upside down, the Auto-Pilot will draw on its own power source to level the vehicle back out. Additionally, the Auto-Pilot will remain generally functional after the vehicle "normally dies," and will continue to offer support as long as the backup battery lasts.

### List<GameObject> NavigationPortLights
These GameObjects will be used like LEDs aboard flight craft. Google "Navigation Lights" for more information. Navigation lights are primarily useful for identifying craft in the dark.

These lights should be on the port-side of the vehicle.

### List<GameObject> NavigationStarboardLights
These GameObjects will be used like LEDs aboard flight craft. Google "Navigation Lights" for more information. Navigation lights are primarily useful for identifying craft in the dark.

These lights should be on the starboard-side of the vehicle.

### List<GameObject> NavigationPositionLights
These GameObjects will be used like LEDs aboard flight craft. Google "Navigation Lights" for more information. Navigation lights are primarily useful for identifying craft in the dark.

These lights will indicate the position of the vehicle. The distribution of lights in this list should be such that one can be seen on the vehicle from any direction.

### List<GameObject> NavigationWhiteStrobeLights
These GameObjects will be used like LEDs aboard flight craft. Google "Navigation Lights" for more information. Navigation lights are primarily useful for identifying craft in the dark.

There should be at least one white strobe on each of the port and starboard sides.

### List<GameObject> NavigationRedStrobeLights
These GameObjects will be used like LEDs aboard flight craft. Google "Navigation Lights" for more information. Navigation lights are primarily useful for identifying craft in the dark.

There should be at least one red strobe on each of the bottom side.

### List<GameObject> WaterClipProxies
These are GameObjects which encompass the whole of your vehicle's interior space. They are used to prevent the water from clipping into the vehicle. Without these objects, you will see the water surface come into your ship, much like the big kelp plants do.

### List<GameObject> CanopyWindows
These are your windows, your transparent GameObjects. VehicleFramework will ensure the transparency is handled appropriately.

### List<GameObject> NameDecals
These objects will host the name of the vehicle on the side of the ship. That is, if you've named your ship "Dancing Sally," then that name will appear on this location on the exterior of your vehicle.

### List<GameObject> TetherSources
These objects will ensure the player handles entering and exiting the vehicle in all cases. For example, if there are no tethers, you will not be able to warp out of the vehicle without falling to the ocean floor. These objects will be instantiated as spheres with radius 1.5f. Ideally, you should blanket your interior with empty GameObjects like this.

I believe this to be a cheaper and easier way to implement a system of trigger colliders. This is because spheres are trivial to compute with, and because they will only ever compute against the player.

### GameObject ControlPanel
This is the control panel of your vehicle. It must have nine buttons named "1", "2", "3", and so on. This should be improved on later.

### GameObject BoundingBox
This is a GameObject with a box renderer which totally encompasses your vehicle. It will be used to coordinate the build-bots when you queue this vehicle for construction at the Mobile Vehicle Bay. Without an appropriate BoundingBox, the robots might fly straight through the vehicle.

### List<VehicleFloodLight> HeadLights
```cs
public struct VehicleFloodLight
{
	public GameObject Light;
	public float Intensity;
	public float Range;
	public Color Color;
	public float Angle;
}
```
`Light` is the object which will actually become the lamp. `Intensity` is the "power" of the lamp in terms of its brightness. An intensity in the range `[0,2.5f]` is appropriate. `Range` is the "power" of the lamp in terms of its casting distance. `Color` is as expected. `Angle` is how wide the cone of light being cast is. Here are the configurations for several of the lights in Subnautica:
```cs
seamoth.Intensity = 1.5f;
seamoth.Range = 100;
seamoth.Angle = 50;
seamoth.Color = new Color(0.463f, 0.902f, 0.902f, 1.000f);

prawn.Intensity = 0.75f;
prawn.Range = 40;
prawn.Angle = 99;
prawn.Color = new Color(0.463f, 0.902f, 0.902f, 1.000f);

cyclops.Intensity = 2f;
cyclops.Range = 70;
cyclops.Angle = 65;
cyclops.Color = Color.white;

seaglide.Intensity = 0.9f;
seaglide.Range = 40;
seaglide.Angle = 70;
seaglide.Color = new Color(0.016, 1.000, 1.000, 1.000);

flashlight.Intensity = 1f;
flashlight.Range = 50;
flashlight.Angle = 90;
flashlight.Color = new Color(0.992, 0.992, 0.996, 1.000);

floodlightBuildable.Intensity = 0.7f;
floodlightBuildable.Range = 100;
floodlightBuildable.Angle = 85;
floodlightBuildable.Color = new Color(0.743, 0.925, 1.000, 1.000);
```

These lights will be the ones used for piloting. That is, when you're driving this vehicle and you Right-Click, these lights will be toggled. In addition, Vehicle Framework will automatically connect the headlights to the control panel for you.

### List<VehicleFloodLight> FloodLights
```cs
public struct VehicleFloodLight
{
	public GameObject Light;
	public float Intensity;
	public float Range;
	public Color Color;
	public float Angle;
}
```
As above, but these lights must be toggled via the control panel. Vehicle Framework will connect these lights to the control panel automatically. Their intended use is as lights used to illuminate the environment on a large scale. That is, these lights might not be useful for piloting, but they might be useful for exploration. Because the vehicle will automatically balance itself out when not being driven, these lights should probably point downward.

### GameObject Fabricator
This is an empty transform that contains the position and rotation for the fabricator that will be given to your vehicle. Once you pass your vehicle off to vehicle framework, it will delete this object and replace it with a standard fabricator.

### GameObject ColorPicker
This is an empty transform that contains the position and rotation for the color-picker that will be given to your vehicle. Once you pass your vehicle off to vehicle framework, it will delete this object and replace it with color-picker interface. This subject is worth its [own page.](https://github.com/NeisesMike/SubnauticaAtramaVehicle/wiki/Mod-Vehicles-and-Custom-Colors)