




# Current Status

## 08/24/26  

PCBs were delivered via OSHpark, all SMD is installed and tested. See [Bode Plot](https://github.com/kyuditsky/catpaw/wiki/Home#bode-plot).

RAC15-24SK/480 was delivered but due to an oversight, had a larger footprint than anticipated. RAC10-24SK/277 was ordered in its place, as it matches the onboard footprint.  As of 08/20/26 RECOM requires a business account for ordering of their RAC power supplies.  

## 08/27/26

The M12 is too far back from the end panel.  

Amphenol M12 SF7003:  
- [05PFFR](https://amphenolltw.com/down.php?prod_files=605340)
- [05PMMR](https://www.mouser.com/datasheet/3/59/2/M12A_XXPMMR_SF7003.pdf)  

Rev01 will use **05PMMR**. Referencing the technical drawing, it was overlooked that PCB edge should be 2.0mm from the center of the first mounting hole. Assume this is to provide space for the rear mounting collar and O-ring, behind the panel.  
The PCB will sit flush with the backside of the plastic bezel. The datasheet calls for 5.8mm from first mounting hole to backside of the endcap panel, (pcb mounting hole center to O-ring). Our PCB edge to backside of the endcap panel is 1.5mm (width of plastic bezel).

Rev01 has an incorrect setback of 8.5mm.  

The thickness of the rear mounting collar nut is ~2.0mm.  
Add the O-ring and it becomes ~3.0mm.  
The thickness of the plastic hammond bezel is 1.5mm.  
The thickness of the aluminum hammond endcap is 1.68mm (negligble, captured in the outer m12 threading). 

so backside of panel to pcb edge is 1.5mm, backside of panel to mounting hole is 5.8mm:
> 5.8mm - 1.5mm = 4.3mm


**Rev02 will place the M12 setback at 4.5mm.**   
We'd rather have a bit more space than not enough.  
Installed, it measures as being 4mm too far back. Setback is currently 8.5mm, so the new 4.5mm setback checks out.

In the meantime, an additional panel nut will be placed between on the rear mounting collar and the backside of the panel. This will take up about 2mm. If needed, another panel nut can be added but only 1 extra is on hand.

This [NM-12-BR](https://www.digikey.com/en/products/detail/sealcon/NM-12-BR/15906277) from Hummel AG, should function as a replacement, as needed in the future.
<br>
<br>

### Case Work
The PCB sits in the 2nd slot from the bottom. The space between the inside of the bottom and the bottom of the PCB is 11.8mm.  

PCB thickness: 1.6mm.  
Int of case to top of pcb: 13.2mm  
thickness of case: 1.6mm  

Width of end cap: 78mm  
Height of end cap: 43mm  


bottom of end cap to top of pcb: 14.3mm (actual measured).    

**Layout**  
M8 to bottom: 20.4mm  
M8 to side: 20.5mm  (add 0.5mm = 21mm)  (21.5) (add 1mm)   
Drill M8: 10mm (3/8")

M12 to bottom: 22.5mm  (add 1mm)  
M12 from side: 20.5mm (add 0.5mm = 21mm)  (21.50)  
Drill M12: 12mm (1/2"). 

Banana Jacks to bottom: 21.5mm.  
Red to side = 37.5mm+0.5mm = 38mm (39)  (-0.5mm)  
Blk to side = 20.5mm+0.5mm = 21mm  (22.4)  (+0.5mm)  
Drill: 7/16"

LED to bottom = 21.5mm  
LED to side: 8.8mm
Drill: 1/4"   

Switch to bottom: 19.5mm  
Switch to side: 15.5mm  (16.4) (add 1.5mm) 
Drill: 1/4"

Drill plot was derived from Kicad placements as well as cross checked with the physical device. Marks were made with digital calipers, and double checked against the device, adjusted as necessary.

Center punch marks were made with a scratch awl and small mallet. They will be drilled out with a 1/16" bit, sized up to 3/32", to 1/8", then sized further with a step-bit.

Rev01 Final drill sizes:  
LED....1/4"  
Bananajack....1/2"  
Switch....5/16" (shifting hole might fix)  
M8....7/16"  
M12....17/32"  

## 08/31/26

Powered catpaw via 120vAC  

24vDC measured between m8Up & m8gnd  
Confirmed switch cuts power to M8 connector  

Apparent now that LED will **not** light if catpaw is not powered via M8 or internally bridged with jumpers, regardless of switch position  
While it is not crucial, it is not the best indicator of live voltage in the box.  
Nor was it ever, as it's main use was to provide a visual if the RAC PSU was powered.  
But this is an instance of the PSU being powered, and the LED not being lit.  

While jumping the test points to bypass the M8 connector (and beckhoff), LED will light when switch is in RAC powered position.  
Note the polarity is reversed from expected. -7.8V measured across the LED pads. Assume incorrect calculations.  

> **NOTE:** The LED will always light when the catpaw is receiving power via the M8, regardless if the input voltage is supplying power to the RAC10 PSU.

Consider the alternatives for LED illumination:
- lit only when VAC is present at bananajacks
- lit only when RAC is powered
- lit whenever CATPAW is powered (rev01 configuration)

Rudimentary testing with 120vAC gives 0.8Vac on the m12 output  
with 0Vac throughput when the RAC10 is unpowered.

### Waveforms


![5v_waveform1](https://github.com/kyuditsky/catpaw/blob/master/images/scopetestv01/scope_waveform02.png?raw=true)

<div align="center">

**Digilent Waveform1 - 5v sine**

</div>

![120vAC_10kload](https://github.com/kyuditsky/catpaw/blob/master/images/scopetestv01/catpaw120vac_10kload02.png?raw=true_)

<div align="center">

**120VAC - 10k Load**

</div>

![12vAC_10kload_nopower](https://github.com/kyuditsky/catpaw/blob/master/images/scopetestv01/catpaw120vac_10kload_nopower03.png?raw=true)

<div align="center">

**120VAC - 10k Load, no Catpaw power**

</div>

Waveforms is heavily distorted. I dont have a good way to view the incoming signal.  
Wondering if its got something to do with ground. Thoughts might also point to an overloaded INA826 input.

---

Dug out a dad_bod board to attenuate and view the incoming 120vac. 

![dadbod_120vac](https://github.com/kyuditsky/catpaw/blob/master/images/scopetestv01/dadbod_120vac01.png?raw=true)

<div align="center">

**dad_bod - 120vac**

</div>

---

Plan to measure each point in the divider chain.

---

Experiement: Passing 120vac house power through the dad_bod, out into the catpaw, to see if signal distorts.  
dad_bod out will be ~5V sine wave,  
similar to the output of the digilent waveform1 (which passed just fine)  

![120vac thru dadbod into catpaw](https://github.com/kyuditsky/catpaw/blob/master/images/scopetestv01/dadbod120v_into_catpaw01.png?raw=true)

<div align="center">

**dad_bod into catpaw - 120vac**

</div>

---
Confirmed input resistance: 
- three 1M series resistors
- one 10k resistor
- one 60.4k parallel resistor

Voltage drop across each series resistor (PSU On or Off):  
- 18.7vac  

Voltage drop across each series resistor (Riden Connected via VCC/VEE but unpowered):
- ~38vac Line side
- ~1.2vac Neutral Side

>Note: When riden is connected but unpowered, voltage between R1-R3 (Line side resistors) is 122vac  

Thought i had found an issue there, but riden wasn't meant to be connected for this measurement. Still odd.

Flipped the switch to turn the PSU off, but powered the riden at VCC/VEE  
Voltage Drop:  
- 35vac Line Side
- 3.5vac Neutral Side

## 09/03/26

progress is happening

After re-reading the [INA826 datasheet](https://www.ti.com/lit/ds/symlink/ina826.pdf) (as well as no longer reading the INA821 datasheet) we focused on sections 8.3.4-8.3.7. This led to double checking all of the power rails and reconfirming GND ref and dual supply setup of the amplifiers. 

Section 8.3.6 discusses Input Bias Current Return Paths. A set of 1k THT resisters were patched into either side of R7 and tied to GND. This parallel configuration effectively bypassed the 60.4K R7 resistor and created a divider of 3000:1. A waveform was measured on the output matching our input sine wave with a peak2peak of 115mV. The 1k resisters were then swapped to a pair of ~30k THT resistors and R7 was depopulated. The resulting waveform is follows:

![30k Return Path](https://github.com/kyuditsky/catpaw/blob/master/images/scopetestv01/catpaw_input60kreturnpath01.png?raw=true)

<div align="center">

**Success**

</div>

# Rev01 Build Conclusions:

updated: 09/03/26  

- M12 setback should be 4.5mm
- LED voltage divider needs reexamined
- LED behavior needs reconsidered
- VCC & VEE test points footprints should be 2.54mm header pitched (and/or dip switches installed)
- INA826 gain should be able to be G=1, by omitting Rg
- Input Bias Current Return Path, replace R7 with two 30kOhm from either input leg to gnd
- Input capacitors to smooth HF noise
- Omit Rg for Gain = 1 (confirm in practice)


