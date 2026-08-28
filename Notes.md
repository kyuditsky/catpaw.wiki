




# Current Status

### 08/24/26  

PCBs were delivered via OSHpark, all SMD is installed and tested. See [Bode Plot](https://github.com/kyuditsky/catpaw/wiki/Home#bode-plot).

RAC15-24SK/480 was delivered but due to an oversight, had a larger footprint than anticipated. RAC10-24SK/277 was ordered in its place, as it matches the onboard footprint.  As of 08/20/26 RECOM requires a business account for ordering of their RAC power supplies.  

### 08/27/26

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
**Case Work**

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



