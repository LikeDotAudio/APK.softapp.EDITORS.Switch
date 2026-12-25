# Development ideas — EDITORS.Switch

← [Wiki home](../README.md)

Design directions that the code, comments and history show. This page is not a plan. Roadmap items live only in the root `roadmap.htm`.

## One VLAN plan

ROAD-3582 moved VLANs to the bench. The reason: a VLAN spans several switches and several editors.

## MIB-driven ports

The port count already comes from the switch MIB through PLUGIN.SNMP. The direction is to read more port facts the same way.
