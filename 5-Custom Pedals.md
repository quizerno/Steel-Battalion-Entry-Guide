# 5. Custom Pedals
**(Adapted or DIY Pedals)**

Creating or adapting pedals for:
* The original controller
* Custom controller or for PC


## Understanding the Original Controller Pedals

<img width="975" height="592" alt="image" src="https://github.com/user-attachments/assets/61031888-86cc-48f7-a8e4-929d80e0cd4c" />

**Wiring**

The original pedals use three **10K Type B Linear potentiometers** with **45 degrees of rotation.** Connected with a Mini-Din6 Cable
 
 They are wired as such: 
 * Input lines connected to the same 3.3 volt wire.
 * Ground lined connected to the same ground wire.
 * Output line connected to different return wires.
 
 The voltage is then passed into the middle controller block and read as an unsigned 16 bit integer (uint16_t) from 0 (0x0000) to 65,535 (0xFFFF). 

**In-Game Function**
|Left Pedal|Middle Pedal|Right Pedal|
|---|---|---|
| **Slide Step:** Despite using the potentiometer, only reads the signal digitally. The pressure does not matter. But it does read the length of time you hold down the pedal, longer press means longer slide.|**Break:** has several positions, but a full stop requires a full press.|**Accelerator:** has several positions. A half-press will not reach max speed. A full press will reach max speed. A full press of this pedal is necessary after becoming unbalanced.|

**Repairing the Original Pedals**<br/>
Both the Green and Blue pedals are unfortunately prone to physical failure.
Should any of the potentiometers fail, exact replacement ones (specifically the potentiometers with 45 degrees of rotation) are extremely rare but do exist (TOCOS RVQ28YSH 25F).



## Custom Pedal Requirements

### Linear vs Logarithmic Potentiometers
Gaming or Electric Pedals will generally use one of two types of potentiometers

* **Linear:** Angular/Rotary potentiometers, or more expensive Load Cells
* **Logarithmic:** Hall-Effect sensors, or AMR sensors.

The difference in the output is shown below.

<img width="300" height="192" alt="image" src="https://github.com/user-attachments/assets/637909cc-485b-4b3e-9048-809a26f0ef72" />

[Source](https://learnabout-electronics.org/Resistors/resistors_09a.php)

* As stated before if you need replacement pedals for the original controller (or using GPIO), you will need linear potentiometers or you will need to convert the logarithmic signal to linear with an adapter.
* If playing on PC and/or the pedals connect via USB, you do not need to worry about this distinction because the software and drivers will handle the values.

Adapters are discussed later on this page.


### For the Original Controller 
You will need:
* Three Pedals that use linear potentiometers or have had their signals converted to do be linear. They must transmit 3.3 volts.
  * On the off-chance you only have 2 pedals, if you have a momentary 2 ways switch, you could in theory use that to switching input between the pedals. However 
* A **Male Mini 6DIN connector with all 6 lines**, only 5 lines are used but a regular PS/2 Cable might not work if it omits two of the lines. This connects to the middle control block.
* A circuit board or a way to splice cables together.
See the wiring at the beginning of this page


### For Custom Controller or PC
You will need:
* Three Pedals, however you can use two and use a modifier key or switch to third input.
* While this should be obvious. If the pedals are not already USB devices, you will need microcontroller or adapter to convert them



## Options for Pedals 

### No Pedals / Rebinding Joystick Axes on a Custom Controller
If you do not wish to use foot pedals or cannnot use foot pedals. 
With a custom controller you have the option of rebinding leftover analog controls, with options such as:

* **Left or Right Joystick:** Rebind the Left Z Axis Twist, Right Z Axis Twist, and/or Secondary Analog Triggers.
* **Left Joystick:** Since the Y axis on the left joystick is unused, Forward and Backward can be bound as separate axis.
* **Throttle:** Throttle Axis' Forward and Backward can be bound as separate axis.


### Pedal Sets

Pre-existing pedal sets typically are not sold as stand alone USB devices, they are sold as modules that connect to an existing USB device but some will come with an adapter.
Here is a list of brands that sell pedal units, with known information on the specific sets.

|Brand|Potentiometer|Connector Type|Steel Battalion Controller Adapter|USB Adapter|Notes|
|---|---|---|---|---|---|
|**Logitech**<br/>G27, G29, G920, G923, PRO|Linear (Rotary)|DE-9|Harcroft Custom Adapter|Multiple Options|See [Adapter Page](https://github.com/quizerno/Steel-Battalion-Entry-Guide/blob/main/5A-Pedal%20Adapters.md)
|**Thrustmaster**<br/> T3PA, T3PA-GT, T3PM, T-LCM|Log (Hall Effect)|RJ-12|Harcroft Custom Adapter (Schematic)|[T.RJ12 USB Adapter](https://www.amazon.com/Thrustmaster-J12-Adapter-Pedals-multi-USB-calibration/dp/B01F41W63S/ref=sr_1_5?channelId=500&clpRedir=Y&dib=eyJ2IjoiMSJ9.S_fUwRCGVUzF8QqwS8eacFp_S2x9LX8R18wX-xrnonuObh2QKgxfnj0GbAQEV2QahhkRSVeU6OXqOwT_qinRvRcUBVrPTvsyl0d2wEQd0VQHcZ5s_jgKAnmTFjDJPSNcXBxmYbyVxM0Fg9mKB-dea-Tt3rCOtOkQB3cBl3HccwiOYraauG_dbnRhz6hBIOV7JNfZrfQnFYOkP5_grq7jkb96ub_pIE8n__y0WVy5DvU.oAN50bsBr2S4G3SW5lqsJK3fidM9_hUNc-PLgzzrloc&dib_tag=se&keywords=logitech+pedal+adapter&plpRedirect=mhFallback&qid=1794432656&sr=8-5), T-LCM version has direct USB option|See [Adapter Page](https://github.com/quizerno/Steel-Battalion-Entry-Guide/blob/main/5A-Pedal%20Adapters.md)
|**HORI**|Linear (Rotary)|RJ-9, Other(?)|None|None|Most Hori sets come with 2 pedals, but there are some with 3
|**VKB**|MaRS sensor<br/> (Likely Hall Effect)|RJ-45|None|VKB sets come with USB adapter|2 pedals
|**Turtle Beach**<br/> VelocityOne Racing, VelocityOne Rudder|Log (Hall Effect)|USB-C to USB- A|None|N/A|2 Pedals
|**CH**<br/> Pro Pedals|Linear (Rotary)|USB-A|None|N/A|2 Pedals, Older Gameport Version exists, but [can be converted to USB](http://giovannimedici.wordpress.com/2020/10/11/ch-pro-pedals-gameport-to-usb-adapter/)
|**Mad Catz**<br/> M.2.X. PRO|Log (Hall Effect)|6P6C (RJ12) / 6P4C (RJ11) |None|N/A|3 Pedals
|**Fanatec**<br/> Podium, CSL, ClubSport|Log (Hall Effect)|RJ-12|None|[ClubSport USB Adapter](https://www.fanatec.com/us/en/p/sim-racing-accessories/cs_usb/clubsport-usb-adapter)|2 or 3 Pedals
|**MOZA Racing**<br/> |Hybrid (Load Cell-Hall Effect)|USB, RJ-12|None|Universal HUB Kit if not using direct connection|2 or 3 Pedals
|**APEX Sim Racing**<br/> |Linear (Load Cell)|RJ-12|None|Comes with USB Control Box|2 or 3 Pedals
|**Virpil**<br/> |Log (Hall Effect)|USB-A|None|N/A|2 Pedals
|**WingWing**<br/> |Log (Hall Effect)|USB-A|None|N/A|2 Pedals


### DIY Pedal Units
Go-kart and Industrial Pedals
Online, there are a couple of cheap options for pedals that are normally intended for non-gaming.<br/>
These pedals, however, sometimes use Hall Effect sensors which are not linear. Again, Harcroft sells an adapter for this particular model, and has provided schematics if you wish to build it yourself.


<img width="3280" height="3364" alt="image" src="https://github.com/user-attachments/assets/d98a4bc3-74e7-4d9b-a9a3-441520692bb8" />


<img width="1146" height="489" alt="image" src="https://github.com/user-attachments/assets/41432c9e-959a-4608-a047-b896b9fe84c8" />

<img width="441.5" height="408" alt="image" src="https://github.com/user-attachments/assets/67a57e8d-1abc-4eb0-9616-f703e49e3347" />

<img width="1121" height="404" alt="image" src="https://github.com/user-attachments/assets/23dd0a4c-8518-4844-96a4-aa73d9e6ab53" />


### 3D Printed Pedals
There are a multitude of 3D printable options available. These are perfectly fine options as long as you use the Linear potentiometers, these do not need to have the 45 degrees of rotation.

* https://makerworld.com/en/models/1578870-sim-pedals#profileId-2657983
* https://www.printables.com/model/770673-sim-racing-pedals-with-load-cell
* https://www.thingiverse.com/thing:4812405
* https://www.youtube.com/watch?v=I4P86DJPXAc

### The digital option
If you do not care about the analog precision. You have option of using digital pedal switches or remapping buttons on a joystick, the wiring is the same as the regular pedals.
This is a quick and cheap method for play, but it gives you far less control over the speed of the VT.





**Logitech Pedals**<br/>
**Steel Battalion Adapter**<br/>
Logitech pedals use linear potentiometers and therefore do not requires any active conversion. <br/>
[Harcroft](https://x.com/OGX_Harcroft) sells an adaptor which converts the the DE9 connector to the Original Controller's Mini-Din6 by linking the lines.  <br/>

If you would like to create your own, follow the schematic below.  <br/>
* Mini-Din 6 male connector
* DE9 female connector
<img width="302.5" height="254.5" alt="image" src="https://github.com/user-attachments/assets/b740d8c6-5328-447d-a2ae-1e075b457dff" />

**USB Adapter**<br/>

Leobodnar sells an adapter 
There are a multitude of tutorials 

[USB Adapter](https://www.leobodnar.com/shop/index.php?main_page=product_info&products_id=187), [DIY Arduino Leonardo Tutorial](https://www.youtube.com/watch?v=6Pu1qknGjy4)












### Thrustmaster (Adapted)
**Adapter Type:** Input<br/>

Thrustmaster Pedals require an electronics adapter that is also sold by Harcroft.<br/>
This adapter has worked with the following models: T3PA, T3PA-GT, T3PM, T-LCM<br/>
<img width="312.5" height="277.5" alt="image" src="https://github.com/user-attachments/assets/5b9c1aab-2553-40f9-9e73-a629fdfe66d1" />

<img width="1312" height="1176" alt="image" src="https://github.com/user-attachments/assets/3acff55c-bbcd-4924-91f4-a9bd55c9db70" />






**Replacement Pedals for the Original Controller**

* Three Pedals that use linear potentiometers or have had their signals converted to do such (listed below)
* A Male Mini 6DIN connector **with all 6 lines**, only 5 lines are used but a regular PS/2 Cable might not work if it omits two of the lines. This connects to the middle control block.
* A circuit board or a way to splice cables together.


## Adapted Pedals<br/>


## DIY HID Pedals<br/>


## DIY GPIO Pedals<br/>

Consult the analog input sections of the these sections depending on your firmware

* [ogx360_t4 GPIO
](https://github.com/quizerno/Steel-Battalion-Entry-Guide/blob/main/4A-I-ogx360_t4.md#gpio-input-configuring)
* [SBCFirm2040-lite GPIO](https://github.com/quizerno/Steel-Battalion-Entry-Guide/blob/main/4A-I-ogx360_t4.md#gpio-input-configuring
)
* [OGXBOX-PAD GPIO
](https://github.com/quizerno/Steel-Battalion-Entry-Guide/blob/main/4A-III-OGXBOX-PAD.md#defining-your-inputs)







### 3D Printing

There are a multitude of 3D printable options available. These are perfectly fine options as long as you use the 10K Type B Linear potentiometers, these do not need to have the 45 degrees of rotation.

* https://makerworld.com/en/models/1578870-sim-pedals#profileId-2657983
* https://www.printables.com/model/770673-sim-racing-pedals-with-load-cell
* https://www.thingiverse.com/thing:4812405
* https://www.youtube.com/watch?v=I4P86DJPXAc









**Adapting Pedals for use with the original controller**




**Pedals for a Custom Controller**<br/>
Custom Controllers have two options. Using the GPIO pins on the adapter (see DIY Pedals) or using the USB host to plug-in a USB Pedal controller:

## Emulator Play
If you are looking for a simple plug-in and play option, any USB Pedal Controller will work. <br/>
If you are looking for a DIY option, you will need:
* Three DIY Pedals (see below)
* HID Microcontroller, either an arduino or something similar.


## Options for Pedals

As long as you 
### Adapted Pedals
In the case of adapting pedals, 


### DIY Pedals
<br/>


1. Buying set of pre-made simulation pedals, making adjustments 
2. DIY: Using a 3D printer and making them yourself with necessary electronics and springs
3. DIY: Buying go-kart and/or industrial pedals, making adjustments
4. DIY: Using microswitch pedals




Existing Potentiometer Pedals
Car Simulation Racing Pedals will work if they use the same potentiometers or might require some adjustments. However you must be sure to get a set that contains three, or add an additional pedal to a set of two
Popular options include Logitech or Thrustmaster
 
The Logitech G29 requires building an adapter. The pinout below shows the connections you need
 

Pedals from scratch
Online you will find a few different 3D Printer projects that create a mechanism like this the original torsion spring system. If you have a 3D printer and can buy the parts, then you have many options.

(list options here)


Hall Effect Pedals
A cheap alternative for those without 3D printers, is the use of Pedals that use Hall-Effect sensors. Unlike the Potentiometer pedals, these ARE sold online and for decent prices. However, the Hall Effect sensors require creation of a separate circuit to properly stabilize the voltage for Steel Battalion
 
 

Harcroft has created a circuit to convert the voltages properly, specifically for the GoKart pedals above. If you have knowledge of electronics you can follow diagram. Or buy a board from him.




Microswitch Pedals
If you want to use cheap microswitch pedals, this is not out of the question. But there will be no pressure detection. The difference is that you will, not be able to control the accelerator as well, you will need to release the pedal more frequently.
The wiring is exactly the same as the potentiometer pedals

<img width="628" height="344" alt="image" src="https://github.com/user-attachments/assets/2fe090e2-6051-40e2-8e81-118e54797482" />




 
 <img width="975" height="404" alt="image" src="https://github.com/user-attachments/assets/903dc332-d521-40c4-b7f0-2974480a3a9a" />


<img width="816" height="404" alt="image" src="https://github.com/user-attachments/assets/fc4a5eea-265b-486e-aa33-03c6e15ccb6e" />










If already using a microcontroller as an adapter, you can hook the pedal outputs to the analogue lines and use GPIO to read the inputs.
