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
This is the seat at which you'll sit down to pilot the vehicle. It will be given a HandTarget, so that you may click on it as normal in-game. Notice we're working with the VehiclePilotSeat type here, which is this:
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
### List<VehicleStorage> InnateStorages
```cs
public struct VehicleStorage
{
	public GameObject Container;
	public int Height;
	public int Width;
}
```
### List<VehicleStorage> ModularStorages
```cs
public struct VehicleStorage
{
	public GameObject Container;
	public int Height;
	public int Width;
}
```
### List<VehicleUpgrades> Upgrades
```cs
public struct VehicleUpgrades
{
	public GameObject Interface;
}
```
### List<VehicleBattery> Batteries
```cs
public struct VehicleBattery
{
	public GameObject BatterySlot;
}
```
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

