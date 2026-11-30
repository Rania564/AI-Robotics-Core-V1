# AI Robotics Core V1

A custom PCB designed in **KiCad** for an AI-enabled robotics platform.

## Project overview

AI Robotics Core V1 is a custom electronics board built around the **ESP32-S3-WROOM-1** module, with a dedicated interface/footprint for the **Grove Vision AI V2** module. The design brings together the board's power, control, connectivity and peripheral interfaces on a single PCB.

## Main design elements

- ESP32-S3-WROOM-1 module
- Dedicated Grove Vision AI V2 module footprint/interface
- USB-C connector
- Power-management and protection components
- Motor-related power circuitry and connectors
- Status and power indicator LEDs
- Test points for debugging and measurements
- Multiple peripheral connectors

> The list above describes elements visible in the supplied PCB design and bill of materials. Check the schematic and component datasheets before assembly.

## Repository structure

```text
AI-Robotics-Core-V1/
├── Hardware/
│   ├── KiCad/
│   │   ├── AI_Robotics_Core_V1.kicad_pcb
│   │   └── AI_Robotics_Core_V1.kicad_sch
│   └── BOM/
│       └── AI_Robotics_Core_V1_BOM.csv
├── Manufacturing/
│   └── Gerber/
├── Documentation/
│   └── Images/
└── README.md
```

## PCB previews

### 3D view
![PCB 3D view](Documentation/Images/pcb_3d_view.png)

### Top view
![PCB top view](Documentation/Images/pcb_top_view.png)

### Bottom view
![PCB bottom view](Documentation/Images/pcb_bottom_view.png)

## Opening the project

1. Install KiCad.
2. Open `Hardware/KiCad/AI_Robotics_Core_V1.kicad_pcb` to inspect the PCB layout.
3. Open `Hardware/KiCad/AI_Robotics_Core_V1.kicad_sch` to inspect the schematic.
4. Open the CSV file in `Hardware/BOM/` to view the bill of materials.

## Manufacturing files

The `Manufacturing/Gerber/` directory contains the supplied fabrication outputs:

- Four copper layers: `F_Cu`, `In1_Cu`, `In2_Cu`, `B_Cu`
- Front and back solder-mask layers
- Front and back solder-paste layers
- Front and back silkscreen layers
- Board outline (`Edge_Cuts`)
- Plated and non-plated drill files (`PTH-drl`, `NPTH-drl`)
- KiCad Gerber job file (`.gbrjob`)

The archive includes the expected layer outputs for the supplied 4-layer PCB. Before ordering fabrication, review the manufacturer's required file naming, layer stack, drill settings and design rules, and verify the exported files in a Gerber viewer.

## Project status

PCB design files, BOM, selected Gerber outputs and 3D preview images are included. Manufacturing, assembly and hardware validation status should be updated when those steps have been completed.

## Tools

- KiCad — schematic capture and PCB design
