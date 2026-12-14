# From etched boards to the assembled prototype

[Project overview](../README.md) · [Video](https://www.youtube.com/watch?v=nQPNTrD4Em0)

| Etched copper | Populated boards |
|:---:|:---:|
| ![Three etched boards](../images/etched.png) | ![Boards and external transformer](../images/boards.png) |

| Front panel | Bench setup | Interior |
|:---:|:---:|:---:|
| ![Fan and display](../images/front.jpg) | ![Enclosure on the bench](../images/bench.jpg) | ![Mounted board and wiring](../images/inside.jpg) |

![Rear view during enclosure assembly](../images/assembly.png)

## Proposed follow-up measurements

| Question | Procedure | Evidence |
|---|---|---|
| How does speed track temperature? | Sweep the NTC from 25 to 45 °C and back at fixed trim. Record pin 5 voltage, pin 3 duty cycle and fan RPM. | RPM and duty cycle versus temperature |
| Is the mist threshold repeatable? | Record relay pickup and release temperatures over three heating and cooling cycles. | Threshold spread and hysteresis |
| Does airflow reduce output or just visibility? | Compare water mass loss over equal intervals at fixed drive with the fan off and on. Include an evaporation baseline. | Net mass loss per minute |
| Where does the supply drop occur? | Compare the supply output and both load terminals with each branch alone and both together. | Branch voltage drops and total current |

## Design files

Only the three final Proteus projects are included. Changes apply to the public copies.

- Mist L1 was synchronized to 220 µH in the schematic, component database and layout. Supply L1 already read 220 µH in the schematic and component database. Its two layout labels now agree.
- The supply J1 value was changed from the conflicting mains label to 12 VAC following report figure 2.2b. Confirm the transformer secondary on the physical unit. The transformer is external to this PCB.
- Customer identifiers were removed from project XML. The supply layout still references external STEP files for the inductor and regulator. Relink these models locally for 3D viewing. Check the actual footprint, current rating and saturation limits before sourcing either inductor.
- The component and label edits were made directly in the project archives. Check schematic-to-PCB consistency and run DRC in Proteus before manufacturing. Images serve as design references only.

## Sources

Team report, figures 2.2a–c, 2.3c and 2.5a–f, sections 2.4 and 3.1. The oscillator and driver details come from the team's mist circuit notes. Full documents and photos showing student identifiers are omitted. Older schematic screenshots with conflicting inductor labels are excluded.
