
# Hammond Case Version - Catpaw

## 1455D801BK

Handheld Catpaw, no onboard PSU  

Same form factor as the Plucker V04

PCB size: 79mmx39mm

Input: Banana Jack pair S_RA_73099 or similar  
Output: A-coded M12 (beckhoff convention)

## Catpaw Rev2.0

PCB is built out, waiting on R7,R8 (30k1) from mouser. INA826 in SOIC-8 is backordered, expect more at end of October26 from digikey.

Once R7R8 are in hand, testing can take place. 

Hammond Case endwalls will need drilled out in the meanwhile.


Banana Jacks: 
* 11.4mm from bottom
* 13mm from sides

M12: 
* 14mm from bottom
* 21.25mm from sides (centered)

Banana jacks signal pin is longer than it needs to be, in fact, it is too close to the case when installed. Pins are trimmed after soldering in place.

Electrical tape is lined on the bottom interior of the case to further insulate the VAC signal pins from the enclosure.

[388-RTV Silicone](https://products.meridianadhesives.com/storage/downloads/mmtty11zpzkujwpozdhjkipbb9zgurb2/asi-388-tds.pdf)  will be applied over the bottom of the pcb at the exposed VAC signal traces as further precaution.

LED voltage matches the schematic: 3.8V. Sockets for LED interfered with the case machine screw holes. Omitted sockets and had to move the panel hole for the LED. Also went with a smaller diameter diode (3mm)

120VAC input displays consistent Sine Waveform with a Peak to Peak of 3.43V.  

Omitted Rg (R11) for a gain of 1, as per datasheet.

___

## Build Photos


![120VIN](https://github.com/kyuditsky/catpaw/blob/master/images/scopetestv20/catpaw_rev20_120vin.png?raw=true)

<div align="center">

**120VACin**

</div>

___

![Lineside BODE](https://github.com/kyuditsky/catpaw/blob/master/images/scopetestv20/catpawbode_rev20L.png?raw=true)

<div align="center">

**Line Side**

</div>

___

![Lineside BODE](https://github.com/kyuditsky/catpaw/blob/master/images/scopetestv20/catpawbode_rev20N.png?raw=true)

<div align="center">

**Neutral Side**

</div>

___

![Input Side](https://github.com/kyuditsky/catpaw/blob/master/images/catpaw_rev2_prod1.png?raw=true)

<div align="center">

**Banana Jack Input Side**

</div>

___

![Output Side](https://github.com/kyuditsky/catpaw/blob/master/images/catpaw_rev2_prod2.png?raw=true)

<div align="center">

**M12 Output Side**

</div>