# Network Switch Configurator — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to plan a network switch port by port: label, AV profile, VLAN, speed, PoE and connected device. It compares the PoE draw with the budget.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.
- The VLAN plan is on the BIM bench at `/api/bim`.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **Network Switch Configurator**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

Inside the CAD, **Save** puts the block in the drawing. Standalone, **Save** writes files to your computer.

## The screen

![Network Switch Configurator](../%F0%9F%93%B8Shots/switch.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. The 24 ports are the sample plan.*

| Area | Contents |
|---|---|
| Top bar | Discovered, Open, From bench, To bench, Export IFC, Save & Return, close |
| Settings row | Hostname, Library, bench unit, port density and PoE budget |
| Network table | Switches that the bus shows now |
| Faceplate | One tile for each port |
| Port table | Editable settings of each port, and Print Config |

## Operate the app

### Choose the switch

1. Type the hostname.
2. Select **Library** and pick the switch model.
3. As an alternative, select **Load** on a row of the network table.
4. Select the bench unit.

### Plan the ports

1. Select a port.
2. Set the label, AV profile, speed and PoE.
3. Check the PoE draw against the budget.
4. Type the connected device.

### Write the plan

1. Select **To bench** to write the VLAN membership.
2. Select **Save & Return**.
3. Select **Export IFC** to download `site.ifc`.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The bus line says "not connected" | No broker | Open the app through the portal. |
| **To bench** does nothing for the ports | No bench unit is selected | Select the bench unit first. |
| The PoE bar passes the budget | The sum of the port watts is too high | Disable PoE on a port or raise the budget to the real value of the switch. |
| A card says the file cannot be read | The file is not JSON, or is not a model of this app | Select a file that this app saved. |

## Limits

- **This app does not configure the switch.** It plans only. It sends nothing to the hardware.
- The PoE watts per port are planned values.
- A discovered switch gets plain ports. The app does not invent profiles or neighbors.
