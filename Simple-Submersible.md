### Overview
A Vehicle Framework vehicle mod typically has at least two files: the main patcher and the vehicle class. Here I'll call those MainPatcher.cs and GupB.cs for clarity. The GupB is a part of a new collection of vehicles I'm working on now.

### MainPatcher.cs
```cs
using BepInEx;
using VehicleFramework;
using VehicleFramework.VehicleTypes;
using VehicleFramework.Assets;

namespace Guppies
{
    [BepInPlugin(MainPatcher.PLUGIN_GUID, MainPatcher.PLUGIN_NAME, MainPatcher.PLUGIN_VERSION)]
    [BepInDependency(VehicleFramework.PluginInfo.PLUGIN_GUID)]
    public class MainPatcher : BaseUnityPlugin
    {
        const string PLUGIN_GUID = "uniquestringthatnooneelsewouldwrite";
        const string PLUGIN_NAME = "MyCoolSubmersible";
        const string PLUGIN_VERSION = "1.0.0";
        public static VehicleAssets MyVehicleAssets;
        public void Start()
        {
            MyVehicleAssets = AssetBundleInterface.GetVehicleAssetsFromBundle("assets/gupb", "GupB");
            Submersible gupB = MyVehicleAssets.model.AddComponent<GupB>() as Submersible;
            VehicleRegistrar.RegisterVehicleLater(gupB);
        }
    }
}

```

### GupB.cs
```cs
using System.Collections.Generic;
using UnityEngine;
using VehicleFramework.VehicleParts;
using VehicleFramework.VehicleTypes;

namespace Guppies
{
    public class GupB : Submersible
    {
        public override GameObject VehicleModel => MainPatcher.MyVehicleAssets.model;
        public override GameObject CollisionModel => transform.Find("Hatch").gameObject; // The GupB's hatch covers the whole vehicle.
        public override VehiclePilotSeat PilotSeat => new VehiclePilotSeat { 
            Seat = transform.Find("Seat").gameObject, 
            ExitLocation = transform, 
            LeftHandLocation = null, 
            RightHandLocation = null, 
            SitLocation = transform.Find("Seat").gameObject
        };
        public override List<VehicleHatchStruct> Hatches => new List<VehicleHatchStruct> { 
            new VehicleHatchStruct { 
                Hatch = transform.Find("Hatch").gameObject, 
                ExitLocation = transform, 
                EntryLocation = transform, 
                SurfaceExitLocation = transform 
            } 
        };
        public override List<GameObject> CanopyWindows => new List<GameObject> { 
            transform.Find("model/Bone/Windshield").gameObject 
        };
        public override BoxCollider BoundingBoxCollider => transform.Find("BoundingBox").gameObject.GetComponent<BoxCollider>();
        public override List<GameObject> WaterClipProxies => new List<GameObject> { 
            transform.Find("WaterclipProxies").gameObject
        };
    }
}

```
