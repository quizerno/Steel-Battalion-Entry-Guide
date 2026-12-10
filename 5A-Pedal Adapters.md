# 5A. Pedal Adapters



## DIY Hall-Effect Adapters 

<img width="312.5" height="277.5" alt="image" src="https://github.com/user-attachments/assets/5b9c1aab-2553-40f9-9e73-a629fdfe66d1" />

<img width="220" height="204" alt="image" src="https://github.com/user-attachments/assets/67a57e8d-1abc-4eb0-9616-f703e49e3347" />


Harcroft's pedal adapters use a diode voltage reduction and OP-AMP circuit to expand the voltage range of pedals from 0V to 3.3V (or maxixmum supply voltage up to 6V). 
This circuit works with Thrustmaster pedals, hall effect GoKart style pedals (sold on Aliexpress), and any other analog pedals that put out too small of a voltage range for the Steel Battalion Controller.
 
Harcroft sells both versions of this adapter for use with the **original controller**. 
The only significant difference between the two is the input connector on both and the adjustable potentiometers present on the Thrustmaster version.


If you would like to make the circuit and adapter yourself:

Components:
* 1 x MCP6004-I/P-ND OP-AMP
* 6 x 1N4934 Diodes
* 1 x 1uf Capacitor
* 3 x 10K Ω potentiometers
* 3 x 1K Ω Resistors
* Solderable breadboard


Input:
* **If adapting the Thrustmaster pedals:** you will need a female RJ-12 "left latch" cable or cut your original cable, and follow the wiring.

<img width="328" height="294" alt="image" src="https://github.com/user-attachments/assets/3acff55c-bbcd-4924-91f4-a9bd55c9db70" />

* **If adapting the GoKart style pedals:** you can wire directly to the circuit

Output:
* **If being used for the original controller:** you will need the Male Mini 6DIN connector as described in section 5.
* **If being used for PC:** A microcontroller such as an Arduino will be needed to convert the signals to USB. See [this configuration](https://github.com/quizerno/Steel-Battalion-Entry-Guide/blob/main/Adapter%20Configuration%20Files/HID%20Devices/LogitechPedalExample.ino) as an example.




<img width="508" height="667" alt="image" src="https://github.com/user-attachments/assets/8991af89-3c8f-4c01-9d85-3458ef5bea11" />


<img width="817" height="600" alt="image" src="https://github.com/user-attachments/assets/1db602e6-73d5-40c9-9a50-2079d8c5e6b5" />

<img width="820" height="816" alt="image" src="https://github.com/user-attachments/assets/d98a4bc3-74e7-4d9b-a9a3-441520692bb8" />







## DIY Logitech Adapters


The Logitech Adapter designed and sold by Harcroft **For the Original Steel Battalion Controller**</br>
This is a simple direct wiring adapter and only requires two pieces

* Mini-Din 6 male connector
* DE9 female connector

<img width="302.5" height="254.5" alt="image" src="https://github.com/user-attachments/assets/b740d8c6-5328-447d-a2ae-1e075b457dff" />





## USB Adapters

### Multi Adapter:
* Various AliExpress sellers carry an adapter that works with both Thrustmaster and Logitech: [Simracing Game Pedal Gear Shift-er MOD Adapter Converter For Logitech G25/G27/G29 For Thrustmaster T3PA PRO Pedal"](https://www.aliexpress.us/item/3256812791035767.html?spm=a2g0o.productlist.main.1.20b87de1Hi7Gnp&algo_pvid=7b7f645d-d0ea-45f3-bc56-337b29560490&algo_exp_id=7b7f645d-d0ea-45f3-bc56-337b29560490-0&pdp_ext_f=%7B%22order%22%3A%22-1%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%2173.30%2124.19%21%21%21486.07%21160.41%21%402101c68a17950962863083912e0c77%2112000059928068679%21sea%21US%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A65965e63%3Bm03_new_user%3A-29895&curPageLogUid=xsIYzWt58ueH&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005012977350519%7C_p_origin_prod%3A)

### Thrustmaster
**For purchase:** 
* Thrustmaster sells their own USB adapter ([T.RJ12 USB Adapter](https://www.amazon.com/Thrustmaster-J12-Adapter-Pedals-multi-USB-calibration/dp/B01F41W63S/ref=sr_1_5?channelId=500&clpRedir=Y&dib=eyJ2IjoiMSJ9.S_fUwRCGVUzF8QqwS8eacFp_S2x9LX8R18wX-xrnonuObh2QKgxfnj0GbAQEV2QahhkRSVeU6OXqOwT_qinRvRcUBVrPTvsyl0d2wEQd0VQHcZ5s_jgKAnmTFjDJPSNcXBxmYbyVxM0Fg9mKB-dea-Tt3rCOtOkQB3cBl3HccwiOYraauG_dbnRhz6hBIOV7JNfZrfQnFYOkP5_grq7jkb96ub_pIE8n__y0WVy5DvU.oAN50bsBr2S4G3SW5lqsJK3fidM9_hUNc-PLgzzrloc&dib_tag=se&keywords=logitech+pedal+adapter&plpRedirect=mhFallback&qid=1794432656&sr=8-5))

**DIY**
* See Hall Effect Adapter above and connect HID inputs to Arduino

### Logitech

**For purchase:**
* [Leobodnar Adapter](https://www.leobodnar.com/shop/index.php?main_page=product_info&products_id=187)
* [Logitech's own Racing Adapter](https://www.logitechg.com/en-us/shop/p/racing-adapter.943-000435)
* [3DRap Adapter](https://3drap.com/products/usb-pedals-adapter-logitech-pc)

**DIY**:
* [DIY Arduino Leonardo Tutorial by Dave Madison](https://www.partsnotincluded.com/how-to-build-a-diy-logitech-pedals-usb-adapter/), [Video](https://www.youtube.com/watch?v=6Pu1qknGjy4)
  * [Similar Tutorial by amstudio](https://www.youtube.com/watch?v=k5CtXG1rpZg)
  * [Similar Tutorial by GustavoGames](https://www.youtube.com/watch?v=y1NedF7eSfU) (uses AI dubbing)


