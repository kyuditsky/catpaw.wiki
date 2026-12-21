
# Rev1.1

## Goal

Take what was learned in building out the initial configuration of catpaw and correct mishaps. Plan to reuse the fitted and drill case from rev1.0. Main fixes include input current return path resistors, m12 setback, input capacitor footprints & output filter.

Once a finished catpaw rev1.1 is delivered, plan to abandon this form factor for now. Focus attention on a smaller case footprint of [Hammond 1455D801BK](https://www.mouser.com/datasheet/3/222/1/1455.pdf) without an onboard PSU as well as a DIN rail PCB mounted in a [Phoenix Contact ME IO-Slim Housing](https://www.phoenixcontact.com/en-sk/products/electronics-housings/din-rail-housings/me-ioslim-multifunctional-housings) with terminal blocks.




### 09/09/26

Previous Conclusions from Rev1.0

- M12 setback should be 4.5mm
- LED voltage divider needs reexamined
- ~~LED behavior needs reconsidered~~
- VCC & VEE test points footprints should be 2.54mm header pitched ~~(and/or dip switches installed)~~
- INA826 gain should be able to be G=1, by omitting Rg
- Input Bias Current Return Path, replace R7 with two 30kOhm from either input leg to gnd
- Input capacitors to smooth HF noise
- Omit Rg for Gain = 1 (confirm in practice)

### 09/14/26

The Voltage at the LED was measured at -7.6V, this made it so the LED had to be installed with reverse polarity. Suspected something was up with the Rakout+- input. Voltage divider was expected to deliver 4.2Vdc to the LED. The main reason for the buffer was the use of the LM1458 for the GND reference, which we have on hand, and is a Dual Op-Amp.

Drew the LED divider section in [CircuitLab](https://www.circuitlab.com/editor/#)

![updated led driver](https://github.com/kyuditsky/catpaw/blob/master/images/led_Divider.png?raw=true)

<div align="center">

**Updated LED Driver schematic**

</div>

Replacing Rakout- with GND provided the expected result. 

After breadboarding, consider adjusting R2 from 1k-4.7k (2.2K nom) as needed.

___

###  09/16/26

Getting together the rev1.1 PCBs for order.


### 12/21/26

Built fatpaw rev1.1

Testing fatpaw rev1.1

LED functions in correct orientation: 3.83v across termials (4.2v expected)
>Future note: LED should indicate 24vdc at the m8

<br>

120VAC input equals 3.44VAC output at the M12. Waveform is good.

11.75VDC from VCC to GND  
-11.83VDC from VEE to GND  
23.57VDC from VCC to VEE     (24V expected)

255mV drop across D2 (Up Peripheral, VCC for active fatpaw load)  
-10.4Vdc drop across D1 (Us Control, open load, should correct when connected)


![fatpaw rev1.1](https://github.com/kyuditsky/catpaw/blob/master/images/fatpaw_rev11_120vacin.png?raw=true)

<div align="center">

**Fatpaw Rev1.1 Output Waveform: 120VAC in**

</div>

