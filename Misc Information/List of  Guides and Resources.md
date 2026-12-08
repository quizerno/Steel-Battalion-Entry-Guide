# List of Guides and Resources

Entries marked in bold are referenced by the guide.

## Controller Firmware and Emulation
1. (Github) **[BSBB-USB](https://github.com/Quantx/bsbb-usb/tree/master) by QuantX**
2. (Github) **[ogx360](https://github.com/Ryzee119/ogx360), [ogx360_t4](https://github.com/Ryzee119/ogx360_t4/) by Ryzee119**
3. (Github) **[OGXBOX-PAD](https://github.com/eolvera85/OGXBOX-PAD) by eolvera**
4. (Github) **[SteelBattalionControllerFirmware_RP2040](https://github.com/faha223/SteelBattalionControllerFirmware_RP2040) by faha332**
5. (Github) **[SBCFirm2040-lite](https://github.com/quizerno/SBCFirm2040-lite) by Quizerno**
6. (Github) **[OGX-Mini](https://github.com/wiredopposite/OGX-Mini) by wiredopposite, [OGX-Mini-2026](https://github.com/MegaCadeDev/OGX-Mini-2026) by MegaCadeDev**

## Original Controller Mods and Maintenance

 1. (Video) [N68DodgeBoy's Guide on Spring Replacement for BLUE PEDALS](https://www.youtube.com/watch?v=6TYqZhD9kCM)
 2. (Video) [N68DodgeBoy's Guide on Spring Replacement for GREEN PEDALS](https://www.youtube.com/watch?v=Zjc7WY2_tNw)
 3. (Video)[N68DodgeBoy's Guide on Installing Harcroft's Gear Lever Mod](https://www.youtube.com/watch?v=OAIkCWEfvhA)
 4. (Archived Website) [AlphA's Guide on Adjusting the Gear Lever Resistance](https://web.archive.org/web/20170409101223/http://www.bigmech.com/sb/sb_controller_mod/gearleaver.htm)
 5. (Archived Website) [AlphA's Guide on Button Cosmetics](http://www.bigmech.com/sb/sb_controller_mod/buttons.html)
 6. (Archived Website) [Alpha's Guide for Mega Mods Including Adding Rumble](https://web.archive.org/web/20170409123727/http://www.bigmech.com/sb/sb_controller_mod/disclaimer.html)
 7. (Github) [faha332's ControllerTester_CLI](https://github.com/faha223/SteelBattalionControllerTester_CLI)
    
## Xbox Emulation
1. See [Emulation Section](https://github.com/quizerno/Steel-Battalion-Entry-Guide/blob/main/7A-Emulation.md)

## Xbox Modding
* Softmodding: [Coulter Peterson's Tutorial](https://www.youtube.com/watch?v=NchZ-mHqTb0) or [MrMario's Tutorial](https://www.youtube.com/watch?v=FqgQWe_r5I4) utilizing [Rocky5's Softmodding Tool](https://github.com/Rocky5/Xbox-Softmodding-Tool)
   * Easiest Option: Only requires a USB-to-Xbox Controller Adapter and compatible flash drive
   * Works on all Xbox revisions
* Hardmodding: [Modzcville USA's ModXO tutorial](https://www.youtube.com/watch?v=uUsov3i6jL0) using [ModXO](https://github.com/Team-Resurgent/Modxo)
   * Requires some more in-depth soldering, and a RP2040 board, with some additional parts
   * For Xbox (any revision) with a working LPC Port. But 1.6 Xboxes will need an LPC rebuild.
* TSOP Flash Modding: [MrMario's TSOP Flash Tutorial](https://www.youtube.com/watch?v=YLcEAbb2iP0), see also [the console mods wiki](https://consolemods.org/wiki/Xbox:TSOP_Flashing)
  * Requires some more in-depth soldering and necessary wires
  * For Xbox revisions up to 1.4
* Non-TSOP Flash Modding:[ MrMario's Xyclo Mod tutorial](https://www.youtube.com/watch?v=6lVsoFpWr7w) using Xyclo Scripts
   * Only requires a bit of soldering and a UART USB Adapter
   * Works on Xbox revision 1.6

## Using the Controller on PC and Other Games
 1. (Github) **[Shopcreeper's SteelBattalionMapper](https://github.com/Shopcreeper/SteelBattalionMapper)**
 2. (Google Doc, and also archived in [this repository](https://github.com/quizerno/Steel-Battalion-Entry-Guide/tree/main/Archived%20Files)) [[Rhobius’ Guide To The STEEK!]](https://docs.google.com/document/d/1TNEt_g_YkVw31bMz7lscZEsul9aSit-pv2i_M_ne2cQ/edit?tab=t.0) 
 3. (Website Guide) [SantiagoSaldana's Hackaday Guide for a Teensy Adapter](https://hackaday.io/project/182810/instructions)
 4. (Github) The corresponding [Github Arduino Library](https://github.com/SantiagoSaldana/SBC) for SantiagoSaldana's above Guide
 5. (Github) [DMadison's Arduino Teensy Packages](https://github.com/dmadison/ArduinoXInput_Teensy) also used in the above guide
 6. (Github) **[Faha223's XboxPeripheralUSBTools](https://github.com/faha223/XboxPeripheralLibusbTools/)**
 7. (Frontier Forums) [Dildaria's Elite Dangerous Controller Configuration](https://forums.frontier.co.uk/threads/working-steel-battalion-controller.405175/)
 8. (Website Guide, uses Windows  Test Mode) [Oscar Sebio Cajaraville's Guide](https://medium.com/@oscarsc/how-to-use-the-steel-battalion-controller-on-windows-10-2e21aa8ccd28)
 9. (Github) [kgmonteith's Script for Playing Into the Breach with the Steel Battalion Controller](https://github.com/kgmonteith/ITBSBC)
 10. (Steam Guide) [Tylander the Traveler: Warthunder and Steel Battalion for Dummies](https://steamcommunity.com/sharedfiles/filedetails/?id=903794114)
 11. (Steam Guide) [Flame Soulis: Using a Steel Battalion Controller with HAWKEN](https://steamcommunity.com/sharedfiles/filedetails/?id=240489890)
 12. (SourceForge) [Hacknfly's Steel Battalion GUI for 64bit Windows](https://sourceforge.net/projects/steel-batallion-64/)
 13. (Video) [Blank Trigger Gamer's Guide on using the Steel Battalion Controller with Armored Core ](https://www.youtube.com/watch?v=rMlKRhGS01o)6
 14. (Github) **[Sonik-br's pico-battalion USB adapter](https://github.com/sonik-br/pico_battalion)**
 15. (Github) [Darksturm's pySBC project](https://github.com/Darkstrumn/pySBC) and [pySBC2](https://github.com/Darkstrumn/pySBC2)
 16. (Github) Archives of vtchid drivers [1](https://github.com/StingerAJ/vtchid-profiles), [2](https://github.com/HadetTheUndying/vtchid-backup)
 17. (Github) [Count Bronislaw's arduino SBC Pedal adapter](https://github.com/CountBronislaw/SBPedals)
 18. (Github) [darkfall's plug-in to use Steel Battalion Controller in Unity3D](https://github.com/darkfall/SteelBattalionUnity)
 19. (Github) [SteelBattalion.NET
 dmanning's .NET Library for using the Steel Battalion Controller with Ustream and communication apps](https://github.com/dmanning23/SteelBattalion.NET)
 20. (Github) **[faha332's repurposing of some of the above projects](https://github.com/faha223/SteelBattalionController)**




## Other Tools

* [USB Descriptor Dumper](https://www.thesycon.de/eng/usb_descriptordumper.shtml)
* [Zadig](https://zadig.akeo.ie/)
* 
