




# Current Status

08/24/26  

PCBs were delivered via OSHpark, all SMD is installed and tested. See [Bode Plot](https://github.com/kyuditsky/catpaw/wiki/Catpaw#bode-plot).

RAC15-24SK/480 was delivered but due to an oversight, had a larger footprint than anticipated. RAC10-24SK/277 was ordered in its place, as it matches the onboard footprint.  As of 08/20/26 RECOM requires a business account for ordering of their RAC power supplies.  

08/27/26

Due to an oversight, the M12 is too far back from the end panel.  

Amphenol M12 SF7003:  
- [05PFFR](https://amphenolltw.com/down.php?prod_files=605340)
- [05PMMR](https://www.mouser.com/datasheet/3/59/2/M12A_XXPMMR_SF7003.pdf)  

Rev01 will use **05PMMR**. Referencing the technical drawing, it was overlooked that PCB edge should be 2.0mm from the center of the first mounting hole. This is to provide space for the rear mounting collar and O-ring, behind the panel. The PCB will sit flush with the backside of the plastic bezel. The datasheet calls for 5.8mm from first mounting hole to backside of the endcap panel, (mounting hole center to O-ring). Our PCB edge to backside of the endcap panel is 1.5mm (width of plastic bezel).

Rev01 has an incorrect setback of 8.5mm.  

The thickness of the rear mounting collar nut is ~2.0mm.  
Add the O-ring and it becomes ~3.0mm.  
The thickness of the plastic hammond bezel is 1.5mm.  
The thickness of the aluminum hammond endcap is 1.68mm (negligble, captured in the outer m12 threading). 

so backside of panel to pcb edge is 1.5mm, backside of panel to mounting hole is 5.8mm:
> 5.8mm - 1.5mm = 4.3mm


Rev02 will place the M12 setback at 4.0mm.  

In the meantime, an additional panel nut will be placed between the rear mounting collar and the backside of the panel.  

This [NM-12-BR](https://www.digikey.com/en/products/detail/sealcon/NM-12-BR/15906277) from Hummel AG, should function as a replacement, as needed in the future.