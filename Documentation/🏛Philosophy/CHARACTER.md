# Character — EDITORS.Switch

← [Wiki home](../README.md)

A network planner that keeps the site plan in one place and refuses to make up ports.

## What it cares about

- A port's VLAN belongs to the site, not to one block.
- No invented data from discovery.
- Ports of other editors are not touched.

## Its voice

- "AV PROFILES ARE PRESETS, NOT THE PLAN (ROAD-3582). Each names a VLAN and its QoS; a port that" ([`js/switchModel.js:4`](../../js/switchModel.js#L4))
- "never a per-port VLAN copy. Never deleted here: a VLAN the switch no longer" ([`js/switchBench.js:23`](../../js/switchBench.js#L23))
- "made up: the ports are plain (no profile, PoE or neighbour), and with no" ([`js/switchDiscovered.js:8`](../../js/switchDiscovered.js#L8))
- "MIB-II ifNumber is not used: it counts VLAN and CPU interfaces too, and" ([`js/switchDiscovered.js:15`](../../js/switchDiscovered.js#L15))

## Odd choices and scars

- `ifNumber` also counts VLAN and CPU interfaces, so the app uses the port table count (ROAD-3518) ([`js/switchDiscovered.js:15`](../../js/switchDiscovered.js#L15)).
- Old blocks carried VLAN per port; `legacy` marks them ([`js/switchModel.js:28`](../../js/switchModel.js#L28)).
- A VLAN that the switch no longer uses keeps its name and subnets ([`js/switchBench.js:23`](../../js/switchBench.js#L23)).
