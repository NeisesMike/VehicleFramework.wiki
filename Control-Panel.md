This is the control panel of your vehicle. 

It has buttons that control various parts of the vehicle.

For example, this is the only way to control flood lights.

Submarine has the field:
```cs
public virtual GameObject ControlPanel => null;
```

Whatever GameObject you supply here must have children named "1" through "9."

To see why, look at this snip from the ControlPanel class:

```cs

            buttonHeadLights = transform.Find("1").gameObject;
            buttonNavLights = transform.Find("2").gameObject;
            buttonAutoPilot = transform.Find("3").gameObject;
            buttonInteriorLights = transform.Find("4").gameObject;
            button5 = transform.Find("5").gameObject;
            buttonDefaultColor = transform.Find("6").gameObject;
            buttonFloodLights = transform.Find("7").gameObject;
            button8 = transform.Find("8").gameObject;
            buttonPower = transform.Find("9").gameObject;
```