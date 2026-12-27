# Hello LED

A "Hello, World!" project for open-source electronics.

A simple beginner-friendly circuit designed to explore the fundamentals of electronic design, PCB layout, and hardware manufacturing using KiCad.


## Components

| Reference | Component | Value / Specification | Quantity |
|---|---|---|---|
| J1 | Pin Header | 1x02, 2.54 mm | 1 |
| R1 | Resistor | 330 Ω, ¼ W | 1 |
| D1 | LED | Red, 5 mm | 1 |

## Power Supply

- Input voltage: 5V DC
- LED current: approximately 9 mA

## Tools

- [KiCad](https://www.kicad.org/) — Electronic schematic and PCB design.
- [Git](https://git-scm.com/) — Version control.

## Manufacturing Outputs

The `Gerber/` directory contains the manufacturing files:

- Gerber files (`.gbr`) — PCB layers and board outline.
- Drill files (`.drl`) — Hole locations and sizes.
- Gerber job file (`.gbrjob`) — Manufacturing metadata.
- BOM (`.csv`) — Bill of Materials.

## License

The hardware design files in this project are licensed under the
[CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).

See [LICENSE-HARDWARE](LICENSE-HARDWARE) for the full licence text.
