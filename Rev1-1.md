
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

