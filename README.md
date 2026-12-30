# Altium Scholarship Projects

My work for the Altium Global Scholarship program, which supports aspiring electronics designers. I am using it to practise PCB design in Altium Designer, from component libraries through schematics to board layout.

## Current project: Motion Detector Light

A 5 V circuit that switches a lamp using infrared motion sensing:

1. An IR LED and a phototransistor sense movement.
2. An op-amp, used as a comparator, turns the sensor signal into a trigger. A trimpot sets the sensitivity.
3. A CD4017 decade counter changes state on each trigger, so one trigger turns the lamp on and the next turns it off.
4. A MOSFET drives the relay that switches the lamp.

The schematics are based on this sketch (not mine, provided by course material):

![Hand-drawn schematic of the motion detector light](Drawing.PNG)

## Status

- [x] Schematic symbols and footprints
- [x] Schematic capture
- [ ] PCB layout

## Repository contents

| Path | Contents |
| --- | --- |
| [Motion Detector Light](Motion%20Detector%20Light/) | Altium project and its two schematic sheets |
| [MDL.SchLib](MDL.SchLib) | Schematic symbol library |
| [PCB_Footprints.PcbLib](PCB_Footprints.PcbLib) | PCB footprint library |
| [BOM.xlsx](BOM.xlsx) | Bill of materials |
| Component folders (`Cap …`, `IC …`, `Res …`, etc.) | Source libraries for each part |

To view the design, open `Motion Detector Light/Motion Detector Light.PrjPcb` in Altium Designer.
