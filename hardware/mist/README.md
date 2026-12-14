# Ultrasonic mist generator

[Proteus project](phunsuong_final.pdsprj) · [Test plan](../../docs/prototype.md) · [Overview](../../README.md)

![Block diagram from report section 2.2](blocks.png)

The LM358 compares the NTC divider against a reference. The D882 energizes the relay that enables the oscillator. A 1N4007 is fitted across the coil. The threshold circuit and the piezo drive serve separate purposes.

| NE555 output feedback | Piezo drive |
|---|---|
| ![Feedback timing network](oscillator.png) | ![IRFZ44N and 220 µH inductor](piezo.png) |

The 10 nF timing capacitor and 5 kΩ trimmer set the oscillator frequency. The report approximation f ≈ 0.72 / (RC) gives about 637 Ω for **113 kHz**. Verify the actual frequency at pin 3. The IRFZ44N switches L1 (220 µH), and a 0.1 µF capacitor couples the signal to the transducer. The target frequency alone does not establish mist output.

## PCB reference

![Copper artwork from the team report](pcb.png)

Open the project in Proteus and compare the schematic with the layout. Use the artwork for visual review only. Verify scale, orientation and footprints in the design files.
