# LM2596 power supply

[Proteus project](machnguonxung_final.pdsprj) · [Test plan](../../docs/prototype.md) · [Overview](../../README.md)

![Block diagram from report section 2.2](blocks.png)

The transformer is external. The report shows an isolated 12 VAC secondary at J1. The bridge and reservoir capacitor feed the LM2596 buck stage. J2 provides the shared 12 V DC rail. L1 is 220 µH.

> Never apply mains directly to J1. Verify the transformer secondary and input ratings independently.

The report uses a 330 Ω lower feedback resistor. With a nominal 1.23 V reference, the ideal upper resistance for 12 V is about 2.89 kΩ. Check output voltage at the supply and at each load before interpreting the observed voltage drop.

## PCB reference

![Copper artwork from the team report](pcb.png)

Open the project in Proteus and compare the schematic with the layout. Use the artwork for visual review only. Verify scale, orientation and footprints in the design files.
