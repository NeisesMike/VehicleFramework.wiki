# Setting Up Vehicle GameObject in Unity for Vehicle Framework

## Introduction
This guide will help you take a (visually game-ready) vehicle model that you have in Unity and set it up so that Vehicle Framework is ready to work with it.

## Prerequisites
What I Assume You Already Have:
- Unity installed and basic knowledge of its interface.
- Vehicle Framework mod downloaded.
- Basic understanding of GameObjects in Unity.

## Getting Started
Vehicle Framework requires that certain parts of the vehicle are named in a certain way, and it also requires the presence of a few "administrative" game objects. This guide will help you configure your vehicle game object the right way. We'll start with the quickest parts and end on the most time-consuming part: collision modelling. Unless stated otherwise, every next section will be the exact name of a "top-level" object in your vehicle model's transform hierarchy. It is critical that "lights_parent" be named exactly that, but the other names aren't important. What's critical about all of these objects, however, is that you be able to reference them in your C# later, so make the names something memorable like perhaps these ones.

## ModulesRoot
This is where your installed upgrade modules will live within your vehicle's transform hierarchy. The position and rotation don't matter.

## StorageRoot
This is where your stored good will live within your vehicle's transform hierarchy. The position and rotation don't matter.

## lights_parent
This GameObject must be at the top of the hierarchy and it must be named "lights_parent" for compatibility reasons (Tweaks and Fixes). lights_parent should have two children: "headlights" and "floodlights"
* headlights: these are the lights that will trigger when you right click while piloting. They light up what's visible through your viewport.
* floodlights: these are lights you can toggle on the control panel. They can light any direction.

Within each of those, there are individual lights, so the hierarchy might look like: model>lights_parent>headlights>light1>VolumetricLight

The "VolumetricLight" object is necessary to create the visible light cone that you can see when you're outside the vehicle.

The individual light objects must be positioned and rotated to determine where the beam of light will point. The "VolumetricLight" child of the light is empty.

## Control-Panel-Location
This is the position and rotation of the control panel that VehicleFramework will install into your vehicle model. You can include a control panel in your vehicle assetbundle, but if you don't VehicleFramework will provide you with one.

## Fabricator-Location
This is the position and rotation and localScale of the fabricator that VehicleFramework will install into your vehicle model.

## TetherSources
This is an empty game object whose position and rotation don't matter. However, each of its children is considered to be a tether source, so their positions are important (but their rotations don't matter). You should space these throughout the inside of your ship. If your vehicle is a good scale and is a good scale in-game, then these tether sources should be about 1m apart and cover the whole interior. For example, the Atrama and Odyssey have 2 and 3 each, so not that many are required.

The purpose of the tether sources is to keep the player "in the ship" or "out of the ship" as necessary. These help control the state of the vehicle and let the player teleport into and out of the vehicle without weird gravity issues happening.

## WaterClipProxies
This is an empty game object whose position and rotation don't matter. However, all of its descendants are considered to be a water clip proxy, so their positions, rotations, and scale are important. In this way, we'll cover the vehicle in cubes. The purpose of these cubes is to prevent the Subnautica "ocean surface" from clipping into the vehicle. This is important to maintain the illusion of the vehicle as an immersive experience.

The best way I've found to do this is to create a child within WaterClipProxies and add a Cube 3D object to it. Then transform the scale of the gameobject that owns the cube rather than changing the cube itself. The cube will stretch and shrink and you can use it to paint a box over your whole vehicle.

You should cover at least the whole inside, so that "no water gets in." However, if you draw too big a cube, there will inexplicably be no ocean surface around your vehicle.

## BoundingBox
This is a single box (much like the WaterClipProxies boxes) that encompasses the wholeness of your vehicle. Your vehicle should be contained entirely within this box, and this should be the smallest such box that accomplishes that job. The purpose of this box is to give the little Build Bots a meaningful path to trace while they construct your vehicle.

## PilotSeat
PilotSeat has a Collider and two children. The collider should encompass the chair that you'll use to pilot the ship. This will let you click on the chair and not pass through it. The two children are SitLocation and ExitLocation:
* SitLocation: this is where the player will be teleported to sit at when you begin piloting
* ExitLocation: this is where the player will be teleported to when they stand up from piloting

## Hatches
Hatches has children that are important. Each child corresponds to a hatch going into and out of your vehicle. Each hatch has several descendants, and an example might look like this:

> Hatches
>> TopHatch (position and rotation don't matter)
>>> InsideHatch (has a collider that corresponds to the touch interface of the hatch from the inside of the vehicle. touch to leave)
>>>> Entry ( position and rotation matter )

>>>> Exit ( position and rotation matter )

>>>> SurfaceExit ( position and rotation matter )

>>> OutsideHatch (has a collider that corresponds to the touch interface of the hatch from the inside of the vehicle. touch to enter)

## UpgradesInterface
It has a collider that corresponds to the touch interface of your upgrade slots. When the player clicks on this, they'll be shown the screen where they can insert and remove upgrade modules. Right now, this should be a cover for that part on your vehicle. When clicked, the cover will rotate away and reveal the inside.

## Batteries
The position and rotation of this object don't matter, but those of its children are important. Every child of this object will be considered a battery interface and should thus have a collider. When the player clicks on it, they'll be given the option to insert or remove a battery.

## InnateStorages
This is exactly like the Batteries. However, when the player clicks on it, they'll be given the option to store or retrieve things from storage.

## CollisionModel
This is a collection of colliders. The colliders can exist anywhere within the transform hierarchy of CollisionModel. You must place colliders in a way that keeps the player inside the vehicle without inhibiting their movement, and the seams should be tight such that no fish can wiggle in. In the simplest format, this requires 6 "faces" of a "cube" that represents your vehicle. Each "face" in such an example would be long and tall but thin, because they form the walls, floor, and ceiling of the vehicle.

I try to use cube colliders for everything because they're "fast." Unfortunately you can't just use a mesh collider for your model. Even if it behaves correctly in the game, the log will be spamming about how non-convex mesh colliders can't be kinematic rigidbodies and stuff like that. So you have to painstakingly approximate the colliders of your vehicle with cubes for the best results.




