<div align="center">

<img src="docs/banner.png" alt="Wireless Mic Receiver Mixer" width="100%"/>

**Wireless microphone receiver and mixer with channel scan. A 2-layer, 220 × 160 mm PCB layout with 356 parts and 232 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-2-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-356-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-232%2F232-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-1%2C037-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Highlights

- 356 parts routed on just **2 layers**, stitched with 1,037 vias.
- 7.5 m of traces in 3,475 segments, from 3.9 mil at fine-pitch pins up to 50 mil for power.

> **About this repo.** This is a layout portfolio piece, placed and routed by me in PADS Professional. The design belongs to its owner and is shared with their permission: screenshots from PADS, images drawn from the board geometry, the numbers behind them, and the full PADS project under [Design files](#design-files). The other boards are collected in [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts).

## Design files

The full PADS Professional project for this board: **[`wireless-mic-receiver-mixer-pads-project.zip`](design-files/wireless-mic-receiver-mixer-pads-project.zip)** (4.6 MB).

Unzip it and open `PCB/T800_xjMElD.pcb` in PADS Professional Layout (VX.2.12 or newer).

| Folder | What it holds |
|---|---|
| `PCB/Layout/` | Layout database: placement, traces, vias, planes, padstacks, cells |
| `PCB/Logic/` | Netlist and logic database |
| `PCB/Config/` | Design rules, DRC and plane settings |
| `CES/` | Constraint Editor data: net classes and clearances |
| `PCB/Work/` | PADS working copy, needed for the project to open |
| `*.prj` | Project file |

Log files were removed, and machine-specific user and computer names were replaced with neutral ones. The project was test-opened in PADS after cleaning.

Shared with the permission of the design's owner, who keeps all rights to it. You may open and study it, but do not manufacture or sell this board without the owner's permission.

## Screenshots from PADS Professional

These are screenshots of the finished layout, taken in PADS Professional. The image at the top shows all layers together.

<table>
<tr><td align="center" width="50%"><img src="docs/screenshots/L1.png" alt="Top layer"/><br/><sub>Top layer</sub></td><td align="center" width="50%"><img src="docs/screenshots/bottom.png" alt="Bottom layer"/><br/><sub>Bottom layer</sub></td></tr>
</table>

## At a glance

| | |
|---|---|
| Layers | 2 |
| Size | 220 × 160 mm |
| Area | 352 cm² |
| Parts | 356 (356 top, 0 bottom) |
| Pins | 892 SMD, 178 through-hole |
| Nets | 232 (232 fully routed) |
| Trace length | 7.48 m in 3,475 segments |
| Vias | 1,037 |
| Density | 1.01 parts/cm², 3.04 pins/cm², 2.95 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 5.67 m, 2,951 segments | horizontal (42% H / 26% V / 32% 45°) | 3.9–50 mil | 1 ground plane |
| L2 (bottom) | Signal | 1.81 m, 524 segments | 45° (36% H / 21% V / 43% 45°) | 3.9–39.4 mil | 1 ground plane |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 22% |
| Signal (8–20 mil) | 47% |
| Power (20 mil and up) | 31% |

The most-used width is **19.7 mil**. On the outer layers, L1 runs mostly horizontal and L2 mostly 45°. Of the 1,885 trace corners, **88% are 45° bends**, 180 are 90° and 33 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 1,037 |
| Padstacks | `06-03` × 880, `08-05` × 157 |
| Spans | L1–L2 × 1037 |
| Density | 2.95 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 3.9 mil |
| Typical trace width (net class) | 19.7 mil |
| Maximum trace width | 118.1 mil |
| Board keep-outs | 18 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

356 parts on the top side and 0 on the bottom, 1.01 parts per cm².

## Every layer (rendered from exported data)

<table>
<tr>
<td width="50%"><img src="docs/layer_L1.png" alt="Layer L1"/><br/><sub><b>L1</b> (top)</sub></td>
<td width="50%"><img src="docs/layer_L2.png" alt="Layer L2"/><br/><sub><b>L2</b> (bottom)</sub></td>
</tr>
</table>

## How the images were made

The board was opened read-only in PADS Professional through its automation interface. Traces, vias, pads, plane outlines and part outlines were exported, then drawn and measured with Python and matplotlib. Nothing was changed or saved in the board. The screenshots in this README come straight from PADS Professional; any silkscreen text that names the client's product was blacked out.

## Applications

- Wireless microphone receiver and PA mixer products
- Example of dense 2-layer routing with separate analog, digital and RF rails
- Audio grounding reference

## FAQ

<details><summary><b>How do 356 parts fit on 2 layers?</b></summary>

Careful placement, 4 mil traces at fine-pitch pins and over a thousand vias to hop between layers.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **wireless microphone receiver PCB** · **audio mixer PCB layout** · **2 layer dense PCB** · **wireless mic mixer PCB**.


## More layouts

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts"><img src="https://raw.githubusercontent.com/Prateek-elec/pads-professional-pcb-layouts/main/docs/banner.png" alt="All PADS layouts"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts">All 17 PADS layouts</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board"><img src="https://raw.githubusercontent.com/Prateek-elec/fpga-ddr2-sodimm-board/main/docs/banner.png" alt="FPGA + dual DDR2 board"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board">14-layer FPGA + DDR2 board</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pcbly-toolkit"><img src="https://raw.githubusercontent.com/Prateek-elec/pcbly-toolkit/main/docs/banner.png" alt="PCBly PCB calculator"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pcbly-toolkit">PCBly PCB calculator</a></b></sub></td>
</tr>
</table>

---

<div align="center">

**If this layout helped you, drop a ⭐.**

[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>
