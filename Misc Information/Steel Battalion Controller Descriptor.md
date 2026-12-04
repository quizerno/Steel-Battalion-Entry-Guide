Archived from [XboxDevWiki](https://xboxdevwiki.net/Xbox_Input_Devices#bType_.3D_128:_Steel_Battalion.)
Tables converted to MD [with this website.](https://tableconvert.com/mediawiki-to-markdown)


**Protocol**


**bType = 128: Steel Battalion**
```
bSubType:
0x01
```

**This is an example XID descriptor taken from a Steel Battalion controller.**

```
bLength              0x10 (16 bytes)
bDescriptorType      0x42
bcdXid               0x0100 (USB 1.0)
bType                0x80
bSubType             0x01
bMaxInputReportSize  0x1A (26 bytes)
bMaxOutputReportSize 0x16 (22 bytes)
wAlternateProductIds 4 x 0xFFFF
```


**USB Descriptors**
```
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               1.10
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0
  bDeviceProtocol         0
  bMaxPacketSize0         8
  idVendor           0x0a7b
  idProduct          0xd000
  bcdDevice            1.00
  iManufacturer           0
  iProduct                0
  iSerial                 0
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           32
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0
    bmAttributes         0x80
      (Bus Powered)
    MaxPower              500mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass        88 Xbox
      bInterfaceSubClass     66 Controller
      bInterfaceProtocol      0
      iInterface              0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x82  EP 2 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0020  1x 32 bytes
        bInterval               4
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x01  EP 1 OUT
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0020  1x 32 bytes
        bInterval               4
```


**Controller to Xbox**

26 bytes
| Field                   | Offset (Bytes) | Mask   | Notes                                                                                                                                                    |
|-------------------------|----------------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| RightJoyMainWeapon      | 2              | 0x01   |                                                                                                                                                          |
| RightJoyFire            | 2              | 0x02   |                                                                                                                                                          |
| RightJoyLockOn          | 2              | 0x04   |                                                                                                                                                          |
| Eject                   | 2              | 0x08   |                                                                                                                                                          |
| CockpitHatch            | 2              | 0x10   |                                                                                                                                                          |
| Ignition                | 2              | 0x20   |                                                                                                                                                          |
| Start                   | 2              | 0x40   |                                                                                                                                                          |
| MultiMonOpenClose       | 2              | 0x80   |                                                                                                                                                          |
| MultiMonMapZoomInOut    | 3              | 0x01   |                                                                                                                                                          |
| MultiMonModeSelect      | 3              | 0x02   |                                                                                                                                                          |
| MultiMonSubMonitor      | 3              | 0x04   |                                                                                                                                                          |
| MainMonZoomIn           | 3              | 0x08   |                                                                                                                                                          |
| MainMonZoomOut          | 3              | 0x10   |                                                                                                                                                          |
| FunctionFSS             | 3              | 0x20   |                                                                                                                                                          |
| FunctionManipulator     | 3              | 0x40   |                                                                                                                                                          |
| FunctionLineColorChange | 3              | 0x80   |                                                                                                                                                          |
| Washing                 | 4              | 0x01   |                                                                                                                                                          |
| Extinguisher            | 4              | 0x02   |                                                                                                                                                          |
| Chaff                   | 4              | 0x04   |                                                                                                                                                          |
| FunctionTankDetach      | 4              | 0x08   |                                                                                                                                                          |
| FunctionOverride        | 4              | 0x10   |                                                                                                                                                          |
| FunctionNightScope      | 4              | 0x20   |                                                                                                                                                          |
| FunctionF1              | 4              | 0x40   |                                                                                                                                                          |
| FunctionF2              | 4              | 0x80   |                                                                                                                                                          |
| FunctionF3              | 5              | 0x01   |                                                                                                                                                          |
| WeaponConMain           | 5              | 0x02   |                                                                                                                                                          |
| WeaponConSub            | 5              | 0x04   |                                                                                                                                                          |
| WeaponConMagazine       | 5              | 0x08   |                                                                                                                                                          |
| Comm1                   | 5              | 0x10   |                                                                                                                                                          |
| Comm2                   | 5              | 0x20   |                                                                                                                                                          |
| Comm3                   | 5              | 0x40   |                                                                                                                                                          |
| Comm4                   | 5              | 0x80   |                                                                                                                                                          |
| Comm5                   | 6              | 0x01   |                                                                                                                                                          |
| LeftJoySightChange      | 6              | 0x02   |                                                                                                                                                          |
| ToggleFilterControl     | 6              | 0x04   |                                                                                                                                                          |
| ToggleOxygenSupply      | 6              | 0x08   |                                                                                                                                                          |
| ToggleFuelFlowRate      | 6              | 0x10   |                                                                                                                                                          |
| ToggleBuffreMaterial    | 6              | 0x20   |                                                                                                                                                          |
| ToggleVTLocation        | 6              | 0x40   |                                                                                                                                                          |
|                         | 6              | 0x80   |                                                                                                                                                          |
|                         | 7              | 0xFF   |                                                                                                                                                          |
|                         | 8              | 0xFF   |                                                                                                                                                          |
| AimingX                 | 9              | 0xFFFF | "Aiming Lever" joystick on the right. Unsigned X Axis value: 0 (Left) to 0xFFFF (Right).                                                                 |
| AimingY                 | 11             | 0xFFFF | "Aiming Lever" joystick on the right. Unsigned Y Axis value: 0 (Top) to 0xFFFF (Bottom).                                                                 |
| RotationLever           | 13             | 0xFFFF | "Rotation Lever" joystick on the left. Signed X Axis value: -0x7FFF (Left) to 0x7FFF (Right)                                                             |
| SightChangeX            | 15             | 0xFFFF | "Sight Change" analog stick on the "Rotation Lever" joystick. Signed X Axis value: -0x7FFF (Left) to 0x7FFF (Right)                                      |
| SightChangeY            | 17             | 0xFFFF | "Sight Change" analog stick on the "Rotation Lever" joystick. Signed Y Axis value: -0x7FFF (Top) to 0x7FFF (Bottom)                                      |
| LeftPedal               | 19             | 0xFFFF |                                                                                                                                                          |
| MiddlePedal             | 21             | 0xFFFF |                                                                                                                                                          |
| RightPedal              | 23             | 0xFFFF |                                                                                                                                                          |
| TunerDial               | 24             | 0x0F   | The 9 o'clock postion is 0, and the 6 o'clock position is 12. The blank area between the 6 and 9 o'clock positions is 13, 14, and 15 clockwise.          |
|                         | 24             | 0xF0   |                                                                                                                                                          |
| GearLever               | 25             | 0xFF   | The gear lever on the left block. R = -2, N = -1, 1st = 1, 2nd = 2, 3rd = 3, 4th = 4, 5th = 5. If the shifter is between two gears this value will be 0. |


**Xbox to Controller**

22 bytes

| Field                  | Offset (Bytes) | Mask | Notes                               |
|------------------------|----------------|------|-------------------------------------|
| Start                  | 0              | 0x00 | This will always be 0x00            |
| bLen                   | 1              | 0x16 | This will always be 0x16 (22 bytes) |
| EmergencyEject         | 2              | 0x0F |                                     |
| CockpitHatch           | 2              | 0xF0 |                                     |
| Ignition               | 3              | 0x0F |                                     |
| Start                  | 3              | 0xF0 |                                     |
| OpenClose              | 4              | 0x0F |                                     |
| MapZoomInOut           | 4              | 0xF0 |                                     |
| ModeSelect             | 5              | 0x0F |                                     |
| SubMonitorModeSelect   | 5              | 0xF0 |                                     |
| MainMonitorZoomIn      | 6              | 0x0F |                                     |
| MainMonitorZoomOut     | 6              | 0xF0 |                                     |
| ForecastShootingSystem | 7              | 0x0F |                                     |
| Manipulator            | 7              | 0xF0 |                                     |
| LineColorChange        | 8              | 0x0F |                                     |
| Washing                | 8              | 0xF0 |                                     |
| Extinguisher           | 9              | 0x0F |                                     |
| Chaff                  | 9              | 0xF0 |                                     |
| TankDetach             | 10             | 0x0F |                                     |
| Override               | 10             | 0xF0 |                                     |
| NightScope             | 11             | 0x0F |                                     |
| F1                     | 11             | 0xF0 |                                     |
| F2                     | 12             | 0x0F |                                     |
| F3                     | 12             | 0xF0 |                                     |
| MainWeaponControl      | 13             | 0x0F |                                     |
| SubWeaponControl       | 13             | 0xF0 |                                     |
| MagazineChange         | 14             | 0x0F |                                     |
| Comm1                  | 14             | 0xF0 |                                     |
| Comm2                  | 15             | 0x0F |                                     |
| Comm3                  | 15             | 0xF0 |                                     |
| Comm4                  | 16             | 0x0F |                                     |
| Comm5                  | 16             | 0xF0 |                                     |
|                        | 17             | 0x0F |                                     |
| GearR                  | 17             | 0xF0 |                                     |
| GearN                  | 18             | 0x0F |                                     |
| Gear1                  | 18             | 0xF0 |                                     |
| Gear2                  | 19             | 0x0F |                                     |
| Gear3                  | 19             | 0xF0 |                                     |
| Gear4                  | 20             | 0x0F |                                     |
| Gear5                  | 20             | 0xF0 |                                     |
| Unused?                | 21             |      |                                     |


