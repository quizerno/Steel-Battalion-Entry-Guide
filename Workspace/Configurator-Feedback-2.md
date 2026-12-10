# Configurator-Feedback 12/10/2026

# PenguinBox Xemu Feedback

* **Linux:** Xbox HDD image needs to be put in ~/Xbox-HDD and then told to look there

* **Request:** Option to turn On/Off hotkeys
* **Request:** Option to turn hide cursor
* **ADDED:** Option to turn On/Off click toggling fullscreen (available in kiosk mod)
* **Request:** New Hotkeys for Displaying/Hiding menu and cursor
* **Request:** Option Trap cursor to Xemu

# Sim Configuration Tool Feedback

## 1. Assign Devices
### Technicals

* **Bug:** Not showing all devices under ports, does show in device access, Device Studio Settings profile must be made to have the device show up
* **Bug:** Duplicate devices showing after profile made
* **Bug:** In Device Studio Settings, one of the Gamepad's Z axis is being labeled as a twist axis
* **FIXED:** Actual Steel Battalion Controller doing constant input when connected


## UI
* Decide on how to implement both Isometric and 2D views
* * **Request:** option to clear all button inputs in Device Studio
* * **Request:** if no image selected should prompt for generic one to be used.



## 2. Calibrate
### Technicals
* **Bug:** Some throttles and axis not showing full range of motion


## 3. Bind controls

### Technicals
* **PARTIALLY ADDED:** options for what each  Hatswitch direction does **CHECK**
* **FIXED:** axis calibration not showing up when prompted
* **ADDED:** should be able to access inputs from table
* **FIXED:** bind control prompt window can appear behind configurator window, making the program appear to be frozewn


## UI


* **Request:** If a control has been bound then:

* Show Bound Control
* Option for Clear Binding
* Option for Bind Additional Control

* **Request:** If a control has not been bound then:
* All devices each with their expand arrow and a little button next to each that says "Capture Input"
(click the Capture Input to go to the bind control window where you press the input)
(click the expand arrow to see all the inputs and select individually)


* **ADDED** need clear control option [WILL COME BACK TO THIS)
* **Request:** for keyboard, need prebuilt configurations (I will provide)
* **Request:** need quick button assign option
* **ADDED** lines to inputs should be highlighted
* **ADDED** highlighted inputs appearing upward when cursor is over them
* **PARTIALLY ADDED** images for rig should be moveable, 
* **Bug**  Rotation lever is showing as an X-Y axis, it should just show as an X axis **CHECK**
* **Request:** Input selection should be segmented by Block and Digital/Analogue inputs  **CHECK**
* **ADDED** option to clear a singular assigned input
* **Request:** option to clear all assigned inputs
* **ADDED** Input colors should be in rig display
* **Bug** if you click emulated controller input, select the device and control (Control A) to bind to it, then in the submenu select a different control (Control B).
After Control B is bound, it highlights Control A also as if it has been bound.
This false bound disappears after your next binding (or get replaced with another false bound lol)





* **Request:** selection between digital and analogue versions of some controls
* **Request:** Single toggle for all toggle
* **Request:** Single button for all start-up

* **Request:**  need mouse wheel up and wheel down as bindable inputs
* **Request:** Modifiers as Holds or Toggles
* **Request:** Modifier to switch aiming device to sightchange or rotation
* **Request:** Aim Hold Modifier
* **Request:** "aim at corner of screen to rotate camera ala metroid prime"
* **Request:**-Switch profiles on ports or unload profiles
* **Request:** -Saving device configurations so you can apply them later to other profiles
* **Request:** -Need option to bind Sightchange to Hatswitch directions
* **Request:** -need mouse wheel up and wheel down as bindable inputs, digital and/or axis(?)


* **Request:** Option to hide rig and devices (maybe on regular view and pop-out view) (check box)
* **Request:** Option to hide emulated controller (check box)
* **Request:** Option to hide labels (check box)
* **Request:** Option to reposition emulated controller window or rig (side by side is the current, we could also have top and down)
* **Request:** Option to reposition devices more accurately (in picture cannot put mouse to left side of keyboard)
* **Request:** Possible UI bug: cannot reposition devices in popout mode
* **Request:** Change "put back" to "Regular View

* **Request:** If it is not visible. It should flash the label of the beinding in the corner of the device picture. if multiple inputs not visible, then it appears on a second, third, fourth line

# Quality of Life Features

Listed from other documentation.

### Switch Aim to Sight Change
- This switches the mouse (or whichever device is assigned weapon aim) to sigh change.
- **It does not need to snap back to where it was before when released.** But the weapon aim location needs to be maintained. There can be an option to to have it automatically swing back
- Either the cursor must be moved back to the original position, or something needs to be done to keep the relative center understood
- A suggested configuration might be **hold alt to have the mouse control the camera** while **middle mouse click re-centers the camera**
- **Possible Issues:** Check interactions with lock-on


### Dead Zone Sightchange

- Feature based off Steelbound's implimentation. Aiming at boundaries of the screen directs the sightchange in that direction.
- Removes some of the simulation aspects but helpful for people without a secondary joystick or do not have room for modifiers.

### Aim Hold Modifier

- The hold modifier should keep the position of the aim at the time the modifier was pressed. This allows the player to relax their arm.
Once the modifier is released, the aim will switch back to the current position of the joystick, but this can be configured.

### On the Fly Sensitivity

- Allows player to set digital or analog input to determine sensitivity of aim, camera, or rotation.


### Control Assignment and consolidation
- **List all modifiers or Action-Set Bridges** 
- **One Toggle:** Allows an option to bind the **five toggle switches** to **one toggle**
- **One Start:** Allows an option to bind the **Hatch, Ignition, and Start** to **one button**
- **Eject Consolidation:** Allows an option to bind the **Eject** to the above described button.

- **Digital Gear Shifter:** For players with no Shifter or Throttle. Allows an option to have two buttons GEAR UP and GEAR DOWN to replace the Gear Lever. For players with no Shifter or Throttle.
- **Digital Tuner:** For players with no Throttle, Rotary Encoder, Thumb Roller, etc. Allows an option to have two buttons TUNE UP and TUNE DOWN to replace the Tuner Dials.
- **Throttle As Gear Shifter:** For players with no shifter but have a throttle. Allows Joystick Throttle axis to be mapped for switching between the 7 Gears.
- **Throttle As Tuner Dial:** For players with no dial but have a throttle. Allows Joystick Throttle axis to be mapped for switching between the 16 channels.

- **Keyboard Map:** Provides suggested keyboard layouts for [various keyboard sizes](https://www.keychron.com/blogs/news/keyboard-size-layout-buying-guide) Maybe include options for Dvorak and AZERTY users.
- **No Middle Block:** Suggests positions for middle block controls if the player has no middle block.
- **No Pedals:** Looks for pressure sensitive buttons that the player can use if the player has pedals, this includes the Throttle
- **Throttle As Gear Shifter + Pedal Combo:** For players with no shifter or pedals but have a throttle.
    - **Forward Axis:** Gear 1-7 and full Acceleration Pedal Press
    - **Neutral Axis:** Gear N
    - **Backward Axis:** Gear R and full Acceleration Pedal Press
 

### Port Events and Actions Sets
Profile A has set change input (forward+X) -> Profile B 

Profile B has a set change input (forward+X) -> Profile C



### Older Bugs

```
-UI suggestion: Make identify "Identify and Assign" for clarity so users know how to devices get assigned
-UI suggestion: Option for "no rest" for throttles and certain sticks and clarity
-UI suggestion: if detecting both sticks recenter then suggest a hold for the right stick
-UI suggestion: clear input also for emulated controller
-UI suggestion: Tuner/Gear Lever, add option for even division on  hystersis for the edges, based on live reading of max throttle 
-UI suggestion: For shifts, Drop down still could use bolding or maybe do a drop down to select the device before selecting the input
-UI suggestion: For shifts,need to handle edge case where analogue inputs that are bound to digitals will act as buttons for other inputs
-UI Suggestion: option to organize control table by Input Type, Emulated Block, Bound Device


-UI Bug:  Full Rig not showing all inputs 
-UI Bug: the collapse/expand for the keyboard is working! but not for the other controls
-UI Bug: Tuner Dial binding reads "AXIS -> LEVER" instead of "AXIS -> TUNER"
-UI Bug: clicking the table, the submenu is far right off the window
-UI Possible Bug: Capslock highlighted as if it has been bound
-UI Bug: Pedals labeled as Blue, Some middle buttons labeled as yellow
```
