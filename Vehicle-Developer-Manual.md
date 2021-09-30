## Introduction
If you are here, then you want to add your own custom vehicle to the game. I will guide you through the process; it's quite easy.

If you'd rather watch a video than read this text: link_to_video


## The Big Idea
At the top level, what we want is to implement the abstract `ModVehicle` class. Then we must create a trivial patch which registers our new vehicle with the VehicleFramework. The VehicleFramework takes care of a great many things for us. In fact, we are not required to write any logic at all for the operation of the vehicle in-game. We must only provide the vehicle model and a list of certain associated GameObjects and configuration values. In other words, if you have a vehicle model, then you're almost completely finished. What follows is a description of the members of the abstract ModVehicle class and a guide for how to associate these members to your model.

## The Abstract ModVehicle class
### string vehicleDefaultName
This is the only member here you are not required to implement, but I'm sure you'll want to give your vehicle a name.
### GameObject VehicleModel
This is the root GameObject of your vehicle. All other GameObjects of your vehicle should be children under this GameObject. In other words, the transform.root of any GameObject in your vehicle should return this VehicleModel object.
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

"Modular" storage containers are those that are added via storage upgrades. These containers are added and removed programmatically as the upgrades are added and removed. Your vehicle should look good with or without these containers being visible.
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
`BatterySlot` is what you will click to initiate a battery reload. That is, you will click BatterySlot when you want to change out a dead power cell.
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
### List<GameObject> CanopyWindows
### List<GameObject> NameDecals
### List<GameObject> TetherSources
### GameObject ControlPanel
### GameObject BoundingBox
### List<VehicleBattery> BackupBatteries
```cs
public struct VehicleBattery
{
	public GameObject BatterySlot;
}
```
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

