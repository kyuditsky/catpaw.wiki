Updated: 08/28/26

# Overview

[View Repository](https://github.com/kyuditsky/catpaw)

The Catpaw is designed to specifically interface with a [Beckhoff EP4374-000](https://www.beckhoff.com/en-us/products/i-o/ethercat-box/epxxxx-industrial-housing/ep3xxx-analog-input/ep4374-0002.html).

It accepts an input range of 110-277VAC and outputs a waveform of no more than 10V peak2peak.

# [Version 1.0](https://github.com/kyuditsky/catpaw/wiki/rev1-0)

Catpaw_rev01 includes an onboard [RAC10-24SK/277](https://g.recomcdn.com/media/Datasheet/pdf/.fNZH1XvY/.t0407127c408a9a98940f/Datasheet-122/RAC10-K_277.pdf) as an integrated power supply. The input voltage supplies the PSU and outputs 24VDC at the female M8 output. This is intended to deliver power to the EP4374 and it's connected peripherials. A toggle switch disconnects the input voltage from the RAC10 if an external power supply is used to power the Beckhoff System. Two 1N5819 diodes are placed at the M8 output (Up & Us) to prevent accidental backpower to the PSU from other modules.

Note that the RAC10 is only capable of delivering 420mA.

[INA826 datasheet](https://www.ti.com/lit/ds/symlink/ina826.pdf)




### Schematic

[![Schematic](https://github.com/kyuditsky/catpaw/blob/master/images/catpaw_scheme_072026.png?raw=true "Catpaw_v01 Schematic")](https://github.com/kyuditsky/catpaw/blob/master/images/catpaw_scheme_072026.png)



### Layout

[![Layout](https://github.com/kyuditsky/catpaw/blob/master/images/catpaw_pcbnew_route03.png?raw=true "catpaw_v01 Layout")](https://github.com/kyuditsky/catpaw/blob/master/images/catpaw_pcbnew_route03.png)


## Specifics

**Input:**  
110-277VAC via Safety Banana Jacks (Pomona 73099 or equivalent)  
A slow type SMD [Fuse](https://www.littelfuse.com/assetdocs/littelfuse_fuse_461_datasheet?assetguid=b42f7cb1-53c8-4ff8-98ad-77c9d7629229) is placed between L1 and Pin 2 (VACinL) after the switch. A panel mount LED indicates if the RAC10 is receiving voltage.  

**Output:**  
24VDC via [M8 Female (A-Coded)](https://www.sameskydevices.com/product/resource/cdm845.pdf), RAC10 outputs to both Us & Up, traces are separated via individual 1n1418 Diodes.   
Signal Out via [M12 Male (A-coded)](https://www.mouser.com/datasheet/3/59/2/M12A_XXPMMR_SF7003.pdf).  

> **Note** the M12 also delivers peripherial power back into the Catpaw via pins 1&3. The 24vdc is denoted on the schematic as VCC+- and supplies powers to the INA826 & LM1458.  



### Case

Due to the physical size of the RAC10, [Hammond 1455K801BK](https://www.hammfg.com/files/parts/pdf/1455K801BK.pdf?v=1761317344) in black anodized aluminum was chosen. Its external dimensions are 80 x 78 x 43mm (L x W x H). It is designed to carry a 75 x 79mm PCB with a thickness of 1.6mm.  

### Bode Plot


![VacInL](https://github.com/kyuditsky/catpaw/blob/master/images/plot_VacinL.png?raw=true)  
<div align="center">

**Vac In+**

</div>
<br>

![VacInN](https://github.com/kyuditsky/catpaw/blob/master/images/plot_VacinN.png?raw=true)  
<div align="center">

**Vac In-**

</div>

### Build-Out

[![catpawrev01_01](https://github.com/kyuditsky/catpaw/blob/master/images/catpawrev01_01.png?raw=true "Catpaw v01")](https://github.com/kyuditsky/catpaw/blob/master/images/catpawrev01_01.png)



[![catpawrev01_02](https://github.com/kyuditsky/catpaw/blob/master/images/catpawrev01_02.png?raw=true "Catpaw v01")](https://github.com/kyuditsky/catpaw/blob/master/images/catpawrev01_02.png)


<div align="center">

**PCB installed in Case**

</div>

# [Version 1.1](https://github.com/kyuditsky/catpaw/wiki/rev1-1)

09/09/26

Take what was learned in building out the initial configuration of catpaw and correct mishaps. Plan to reuse the fitted and drill case from rev1.0. Main fixes include input current return path resistors, m12 setback, input capacitor footprints & output filter.

Once a finished catpaw rev1.1 is delivered, plan to set aside this form factor for now. Focus attention on a smaller case footprint of [Hammond 1455D801BK](https://www.mouser.com/datasheet/3/222/1/1455.pdf) without an onboard PSU as well as a DIN rail PCB mounted in a [Phoenix Contact ME IO-Slim Housing](https://www.phoenixcontact.com/en-sk/products/electronics-housings/din-rail-housings/me-ioslim-multifunctional-housings) with terminal blocks.






