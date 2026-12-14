# Temperature-controlled fan

[Proteus project](machquat_final.pdsprj) · [Test plan](../../docs/prototype.md) · [Overview](../../README.md)

![Block diagram from report section 2.2](blocks.png)

An NTC divider and an adjustable reference feed the NE5534. Its output controls NE555 pin 5, changing the duty cycle at pin 3. BD139 switches the fan current and 1N4004 provides a flyback path.

The report models the thermistor as 10 kΩ at 25 °C with β = 3950 K. Compare the temperature sweep against the control voltage and measured RPM. Check startup separately from steady rotation.

![Fan circuit from report figure 2.3c](schematic.png)

## PCB reference

![Copper artwork from the team report](pcb.png)

Open the project in Proteus and compare the schematic with the layout. Use the artwork for visual review only. Verify scale, orientation and footprints in the design files.
