# Contracts — EDITORS.Switch

← [Wiki home](../README.md)

Each row names the code that keeps the contract. Line numbers are correct for the commit that wrote this page.

## Block format

`{type: "network_switch", id, name, model, portCount, poeBudgetW, totalPoeDrawW, ports (hardware fields only), systems: [VLAN ids], bench?: {ref}, discovered?, bimId?, bimRef?}` ([`js/switchModel.js:92`](../../js/switchModel.js#L92)). VLAN and profile are not in the block.

## AV profiles

| id | VLAN | DSCP |
|---|---|---|
| dante | 10 | 46 |
| qlan | 20 | 46 |
| video-ip | 30 | 34 |
| control | 40 | 0 |
| uplink | trunk | 0 |
| general | 1 | 0 |
| disabled | no member | 0 |

Kept by [`js/switchModel.js:9`](../../js/switchModel.js#L9).

## HTTP: the BIM bench

| Request | Use | Kept by |
|---|---|---|
| `GET /api/bim/bench` | the bench units | [`js/switchBench.js:149`](../../js/switchBench.js#L149) |
| `GET` / `PUT /api/bim/bench/systems[/<id>]` | VLAN systems and their port members; never deleted here | [`js/switchBench.js:23`](../../js/switchBench.js#L23) |
| `GET /api/bim/site.ifc` | site model | [`js/siteIfc.js:15`](../../js/siteIfc.js#L15) |


## Discovery mapping

`config/discovery.json` gives `kinds`, `fields` and an optional `portRows` fallback. The port count is the leaf `portCount` from the SNMP bridge ([`js/switchDiscovered.js:11`](../../js/switchDiscovered.js#L11), [`js/switchDiscovered.js:47`](../../js/switchDiscovered.js#L47)). The block id is the MAC, else serial.

## BIM library

`/APK%3AOS/system/bim/library/picker.js` gives `APKLibrary.pick({filter, multiple})`, which returns `[{bim, ref}]` ([`js/bimLibrary.js:21`](../../js/bimLibrary.js#L21)). Drag data type `application/x-apk-bim` ([`js/bimLibrary.js:26`](../../js/bimLibrary.js#L26)). Shortcut Ctrl+Shift+L.

## CAD block bridge: `cad.like.audio/host@1`

The app sends and receives window messages with the CAD that frames it. The block type is `network_switch`.

| Direction | `type` | Fields | Kept by |
|---|---|---|---|
| to CAD | `editorReady` | `editor`, `blockType` | [`vendor/apk-softapp/apk-softapp.js:277`](../../vendor/apk-softapp/apk-softapp.js#L277) |
| to CAD | `blockChanged` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:281`](../../vendor/apk-softapp/apk-softapp.js#L281) |
| to CAD | `blockSave` | `editor`, `blockType`, `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:289`](../../vendor/apk-softapp/apk-softapp.js#L289) |
| to CAD | `editorClose` | `editor` | [`vendor/apk-softapp/apk-softapp.js:294`](../../vendor/apk-softapp/apk-softapp.js#L294) |
| from CAD | `load` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:257`](../../vendor/apk-softapp/apk-softapp.js#L257) |
| from CAD | `request` | none | [`vendor/apk-softapp/apk-softapp.js:262`](../../vendor/apk-softapp/apk-softapp.js#L262) |

The app takes a message only from `window.parent` at its own origin, with the same protocol string ([`vendor/apk-softapp/apk-softapp.js:254`](../../vendor/apk-softapp/apk-softapp.js#L254)). It never posts to `*`.

## Message bus (read only unless a section above says otherwise)

| Item | Contract | Kept by |
|---|---|---|
| discovery feed | subscribes `Topics.protocols.wildcard()`, `Topics.bareMetal.wildcard()`, then each protocol's discovery and `/verified` wildcards | [`vendor/apk-softapp/apk-softapp.js:698`](../../vendor/apk-softapp/apk-softapp.js#L698) |
| identity | MAC, else serial, else agent name; never an IP address | [`vendor/apk-softapp/apk-softapp.js:79`](../../vendor/apk-softapp/apk-softapp.js#L79) |
| trust | verified within 5 minutes is `good`, older is `kinda`, lost or offline is `dead` | [`vendor/apk-softapp/apk-softapp.js:178`](../../vendor/apk-softapp/apk-softapp.js#L178) |

## Problem reports on the bus

A problem card also publishes a retained record on `APK.audio/System/Problems/{source}/{key}` and a log line on `APK.audio/System/Log/{source}/{level}` ([`vendor/apk-softapp/apk-softapp.js:1153`](../../vendor/apk-softapp/apk-softapp.js#L1153)). Without a broker the app sends nothing.

## Loaded scripts and shared contracts

| File | Origin |
|---|---|
| `/FrontEnd/shared/apk-bus.js` | the site root; not part of this repository |
| `vendor/apk-contracts/` | generated from the APK.audio `contracts/` tree |
| `vendor/apk-softapp/` | generated from `shared/apk-softapp/` ([`vendor/apk-softapp/apk-softapp.js:3`](../../vendor/apk-softapp/apk-softapp.js#L3)) |

## The app description

`APKSoftapp.describe()` declares the inputs, outputs and controls, and the **?** panel shows them ([`js/switchApp.js:27`](../../js/switchApp.js#L27)). The package script `npm test` runs the node test files.

## OS registration

`display.json` gives the name, icon and menu group to the OS ([`display.json:2`](../../display.json#L2)).

## External standards

| Standard | Use here |
|---|---|
| IEEE 802.1Q | VLAN membership and tagged trunk ports |
| IEEE 802.3af/at | PoE watts and budget |
| DiffServ DSCP | QoS value of each profile |
| ISO 16739-1:2024 (IFC4X3_ADD2) | the `.ifc` twin of the saved model |

## Other contracts

| Item | Contract | Kept by |
|---|---|---|
| `?bim=` or `window.APK_BIM_API` | other BIM base address | [`js/siteIfc.js:7`](../../js/siteIfc.js#L7) |
| VLAN system body | `{kind: "vlan", vlan_id, name, profile, dscp, members: [{ref, pin, tagged?}]}`; VLAN 1-4094 | [`js/switchBench.js:76`](../../js/switchBench.js#L76) |
| bench unit match | by `ref`, else discovered MAC, else the only instance of the part | [`js/switchBench.js:38`](../../js/switchBench.js#L38) |
| files | download `site.ifc`; standalone `switch_<name>.json` and `.ifc`; Open takes `.json` with a `ports` list | [`js/switchApp.js:249`](../../js/switchApp.js#L249) |
| tables | APKTable ids `switch-ports`, `switch-discovered` | [`js/switchApp.js:337`](../../js/switchApp.js#L337) |

## Audit coverage

Line-by-line audit of the source. Files under `vendor/` and `Documentation/` are not included.

Read: display.json, config/discovery.json (long lines cut), js/switchModel.js, js/switchDiscovered.js, js/siteIfc.js, js/switchBench.js, js/switchApp.js (long lines cut).

Not read: js/bimLibrary.js (same code as the PowerChain picker), index.html, css/*, package.json, tests/*, README.md.

Rows above that concern the files that were not read were not re-checked.
