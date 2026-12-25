# Architecture — EDITORS.Switch

← [Wiki home](../README.md)

Plain web files with no build step. `index.html` loads the shared classic scripts, then one ES module.

## Modules

| Module | Role |
|---|---|
| `js/switchApp.js` | screen, tables, save |
| `js/switchModel.js` | ports, profiles, PoE, block |
| `js/switchBench.js` | ports to bench VLAN systems |
| `js/switchDiscovered.js` | a discovered thing to a block |
| `js/siteIfc.js` | site.ifc download and Save Model |
| `js/bimLibrary.js` | library picker client |

## Flow

The bus shows switches. The library gives the model. Ports are planned here, VLAN membership is written to the bench, and the block keeps the ids.

## Tests

`npm test` runs node's test runner. 25 tests in `tests/`: model, bench, discovery, library, CAD block and IFC.
