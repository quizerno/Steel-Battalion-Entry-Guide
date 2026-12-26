# 7A. Emulation

## Xemu
- **[Xemu Website](https://xemu.app/)**
- **[Xemu Github](https://github.com/xemu-project/xemu)**

Xemu is an open source emulator for the original Xbox. It requires Xbox BIOS files and other system files to run. Development of the main Xemu has been slow, it lacks basic features and cohesion. However since it is open source, people have taken it upon themselves to build it to their needs. Xemu originally used OpenGL for graphics, but now also can be built with Vulkan. 


## PenguinBox Xemu
* [PenguinBox Github Release Page
](https://github.com/PenguinVRLab/PenguinBox/releases)

During the time at which this guide was being written (July 2026), there were some great strides in the emulation department.
For his PenguinVRLab project, Newerest forked a new version of Xemu which has very good performance. **It is currently the best way to emulate the game.** Despite the name, VR is not required for this.


### Set Up
Setting up Xemu is fairly simple. Once started you will be prompted for three required files. 

* MCPX Boot ROM Image
* Flash ROM Image (BIOS)
* Hard Disk Image

The first two files are copyrighted and must be obtained independently. The third file is provided by Xemu [here.](https://github.com/xemu-project/xemu-dashboard/releases/latest/download/xbox_hdd.qcow2).

CERBIOS as a dashboard does NOT work with Xemu (it flashes the title and then stops, but will not stop the Xbox from booting), but other custom dashboards like [UnleashX](https://consolemods.org/wiki/Xbox:UnleashX) do. For an official bios, it is recommended to use one of the Xbox Bios Complex 4627 files.



### Improving Steel Battalion Performance on XEMU

Xemu cannot run XBE files natively.
To run the [altered XBE files described in the Xbox Guide](https://github.com/quizerno/Steel-Battalion-Entry-Guide/blob/main/6-Improving%20Performance%20and%20Graphics%20on%20Xbox.md), Xemu must either

1. Be running a modded dashboard (not Cerbios, but unleashX) (yes you are softmodding an emulator at this point)
2. Rebuild the ISO file.

**Method 1. Softmodding Xemu**



**Method 2. Rebuilding the ISO** https://github.com/xboxdev/extract-xiso https://github.com/KilLo445/extract-xiso-gui Utilize


Method 2. Rebuilding the ISO 
https://github.com/xboxdev/extract-xiso
https://github.com/KilLo445/extract-xiso-gui
Utilize 


### Legacy Steel Battalion Dedicated Forks of Xemu

Here are alternative forks of Xemu, most of them are based on the pre-existing usb_passthrough fork to allow use with the original controller.

|Xemu Description|Fork Name|Compatibility|Notes
|---|---|---|---|
| Xemu with Vulkan Graphics (VK)| [Usb_passthrough_vk](https://github.com/faha223/xemu/tree/usb_passthrough_vk)|Steel Battalion|By SpecialFred: uses SDL3 for controls bindings
| Xemu with OpenGL Graphics|[Usb_passthrough](https://github.com/faha223/xemu/tree/usb_passthrough)|Steel Battalion: Line of Contact|By SpecialFred: uses SDL2 for controls bindings, Input menu will display passthrough controller inputs
| Xemu with Vulkan Graphics (VK) and QOL|[Xemu-SB-VK](https://github.com/quizerno/Xemu-SB-VK)|Steel Battalion|Fork of above build by Quizerno: options to disable hotkeys, rebinding keyboard from within the game (requires restart)
| Xemu with Multiple Joystick Mapping|None, Windows build can be [downloaded here](https://github.com/quizerno/Steel-Battalion-Entry-Guide/blob/main/Archived%20Files/FluffyStuff%20Xemu%20Build.7z) |Steel Battalion(?)|By FluffStuff: uses an older version of Xemu but allows joystick inputs. 



## Cxbx-Reloaded (TBD)
https://www.youtube.com/watch?v=hatA9M7ftlE&t=300s
Cxbx reloaded is a stand alone emulator that does not require a dumped BIOS to run. 
Cxbx has many more options in regards to controls and Steel Battalion is technically playable, but it also has sound and performance issues.
https://cxbx-reloaded.co.uk/
https://www.youtube.com/watch?v=YYqngubf_co
https://www.youtube.com/watch?v=JYqUdGF6bBc
https://www.youtube.com/watch?v=hatA9M7ftlE
http://youtube.com/watch?v=clwK9Pdt7o8




## Other Emulators
These emulators have not been fully tested with Steel Battalion.
* [Xbased](https://github.com/crazyriddler/xbased) - Linux and Windows
* [HakuX](https://github.com/rfandango/hakuX) - for Android
