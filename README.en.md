<a id="readme-top"></a>

<div align="center">

[Español](README.md) · **English**

<img src="images/banner_en.png" alt="Modular 3D printed antenna tower for Meshtastic and MeshCore nodes" width="100%">

### A modular 3D printed antenna tower for Meshtastic and MeshCore nodes

Triangular or square, built from 30 cm rods, M3 screws and cord. It grows bay by bay and comes apart completely.

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey)](LICENSE)
![No supports](https://img.shields.io/badge/print-no%20supports-3a4a2a)
![PLA](https://img.shields.io/badge/material-PLA-3a4a2a)
![Ø10 mm rods](https://img.shields.io/badge/rods-%C3%9810%20mm-3a4a2a)
![For Meshtastic and MeshCore nodes](https://img.shields.io/badge/nodes-Meshtastic%20%C2%B7%20MeshCore-67ea94)

[![Download STL](https://img.shields.io/badge/Download-STL-ff6b1a?style=for-the-badge)](stl/)
[![Assembly guide (PDF)](https://img.shields.io/badge/Guide-PDF-3a4a2a?style=for-the-badge)](docs/assembly-guide_en.pdf)
[![FreeCAD files](https://img.shields.io/badge/FreeCAD-FCStd-1e2618?style=for-the-badge)](cad/)

<a href="#why">Why</a> ·
<a href="#parts">Parts</a> ·
<a href="#hardware">Hardware</a> ·
<a href="#printing">Printing</a> ·
<a href="#assembly">Assembly</a> ·
<a href="#node-inside-the-tower-inner-tray">Inner tray</a>

</div>

<a id="why"></a>
## Why

When a **Meshtastic** or **MeshCore** node is going to stay in one place for a while, a tripod is not enough: you need a
base you can stake to the ground, more stiffness and somewhere to put the node's box. This tower is a light lattice of
rods and cord with a light antenna on top.

<table>
  <tr>
    <td width="40%" align="center"><img src="images/tower_spin.gif" alt="The assembled square tower spinning" width="100%"></td>
    <td>

📡 **Antenna up and vertical:** the top has a socket in the centre for the mast, which is another Ø10 mm rod.

🔺 **Triangular or square:** the triangular one uses fewer rods and less plastic; the square one takes the inner tray.

📏 **Modular height:** 1.21 m with 4 bays, 1.49 m with the mast. Each bay adds 302 mm.

🔋 **Node inside the tower:** the inner tray snaps onto the 4 rods, no screws needed.

🪢 **Stiff thanks to the cord:** an X of cord on every face keeps the tower from twisting.

🔩 **M3 screws only:** they thread straight into the plastic, so no nuts or inserts are needed.

</td>
  </tr>
</table>

It uses the same Ø10 × 300 mm rods as the [`3d-printed-antenna-tripod`](https://github.com/antonigaudi/3d-printed-antenna-tripod), so the tripod's tops and node clamp also fit on
the tower's mast.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="parts"></a>
## Parts

All pictures at the same scale:

![The 8 printed parts at the same scale](images/parts_same_scale.png)

Pick one tower: parts 1 to 3 for the triangular one or 4 to 6 for the square one. Quantities are for 4 bays.

| # | Part | Qty | STL | How to recognise it |
|---|------|-----|-----|---------------------|
| 1 | Triangular base | 1 | [`triangular_base.stl`](stl/triangular_base.stl) | Triangle with 3 lugs and short tubes open at the top |
| 2 | Triangular node | 3 | [`triangular_node.stl`](stl/triangular_node.stl) | Triangle without lugs, with 3 long tubes |
| 3 | Triangular top | 1 | [`triangular_top.stl`](stl/triangular_top.stl) | Triangle with lugs and a tube in the centre for the mast |
| 4 | Square base | 1 | [`square_base.stl`](stl/square_base.stl) | Square with 4 lugs and short tubes open at the top |
| 5 | Square node | 3 | [`square_node.stl`](stl/square_node.stl) | Square without lugs, with 4 long tubes |
| 6 | Square top | 1 | [`square_top.stl`](stl/square_top.stl) | Square with lugs, a cross and a tube in the centre |
| 7 | Inner tray | optional | [`square_inner_tray.stl`](stl/square_inner_tray.stl) | Tray with 4 arms ending in clips. Square tower only |
| 8 | Guy ring | optional | [`guy_ring.stl`](stl/guy_ring.stl) | The smallest: a short tube with 3 lugs |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="hardware"></a>
## Hardware

For a 4-bay tower with its mast:

| | Triangular | Square |
|---|---|---|
| Ø10 × 300 mm rods | 13 (12 + mast) | 17 (16 + mast) |
| M3×8 screws | 25 | 33 |
| Cord for the X bracing | about 10 m | about 13 m |
| PLA | 223 g | 293 g |
| Print time | about 16 h | about 21 h |
| Each extra bay | 1 node, 3 rods and 6 M3 | 1 node, 4 rods and 8 M3 |

- Aluminium, fibreglass, steel or wooden dowel rods.
- Low-stretch cord, 1 to 2 mm thick (thin paracord, Dyneema or wire). The holes are Ø4 mm.
- Stakes or Ø5 mm screws for the base lugs, plus more cord and stakes for the guy lines.

<a id="printing"></a>
## Printing

The STL files are already in the right orientation for printing. Load them as they are.

| Setting | Value |
|---------|-------|
| Material | PLA (PETG also works) |
| Nozzle / layer | 0.4 mm / 0.24 mm (first layer 0.2 mm) |
| Walls | 4 |
| Infill | 15 % gyroid |
| Supports | None |
| Adhesion | Skirt |

> [!TIP]
> Check your bed size before choosing: the triangular base and top measure 201 × 176 mm; the square ones, 174 × 174 mm.

> [!NOTE]
> The rod holes are Ø10.4 mm. If your printer makes small holes tighter than usual, run a drill bit through them.
> The ceiling of each tube is a short bridge and prints fine without supports.

<details>
<summary><b>Print time and PLA per part</b> (estimated by Cura at these settings)</summary>

| Part | Time | PLA |
|------|------|-----|
| Triangular base | 2 h 42 min | 37 g |
| Triangular node | 3 h 11 min | 45 g |
| Triangular top | 3 h 38 min | 51 g |
| Square base | 3 h 31 min | 49 g |
| Square node | 4 h 10 min | 60 g |
| Square top | 4 h 34 min | 64 g |
| Inner tray | 2 h 41 min | 34 g |
| Guy ring | 28 min | 7 g |

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="assembly"></a>
## Assembly

The [illustrated guide](docs/assembly-guide_en.pdf) shows every step. In short:

<table>
  <tr>
    <td align="center" width="25%"><img src="images/assembly_step1.png" alt="Step 1: base and rods" width="200"><br><b>1 · Base</b></td>
    <td align="center" width="25%"><img src="images/assembly_step2.png" alt="Step 2: node and next bay" width="200"><br><b>2 · Bays</b></td>
    <td align="center" width="25%"><img src="images/assembly_step3.png" alt="Step 3: X of cord on every face" width="200"><br><b>3 · Cord</b></td>
    <td align="center" width="25%"><img src="images/assembly_step4.png" alt="Step 4: top and mast" width="200"><br><b>4 · Top and mast</b></td>
  </tr>
</table>

Orange shows what you add in each step. The pictures show the square tower; the triangular one goes together the same way.

1. **Base:** drive a stake through each lug, push a rod all the way into each corner and tighten its M3 screw. Don't overtighten it.
2. **Bays:** push a node onto the rods up to the stop, tighten the M3 screws and insert the rods of the next bay. Repeat.
3. **Cord:** on every face of every bay, run two cords in an X between the corner holes and pull them tight.
4. **Top and mast:** fit the top onto the last rods, insert the mast into the centre tube and tighten the M3 screws. Add the X bracing of the last bay too.

> [!WARNING]
> The cord X bracing is required: without it the tower twists. Above 1 m or in wind, also run guy lines from the lugs of
> the top to 3 or 4 stakes. It is designed for light antennas.

<a id="node-inside-the-tower-inner-tray"></a>
### Node inside the tower: inner tray

<img src="images/inner_tray_mounted.png" alt="Inner tray mounted in the square tower" align="right" width="200">

Square tower only. Before fitting the node above, lower the tray between the 4 rods **turned about 12° clockwise** (seen
from above) until it rests on the tubes of the node. Turn it anticlockwise and the 4 clips snap on at once. To remove it,
turn it the other way.

The tray measures 64 × 64 mm, with 4 M3 holes at 40 × 40 mm to screw the box down and a Ø12 mm cable hole.

<br clear="right">

### Guyed mast

The guy ring holds a single-rod mast, without a tower, made with the rod couplers from the [`3d-printed-antenna-tripod`](https://github.com/antonigaudi/3d-printed-antenna-tripod).
Fit one ring every 60-90 cm, locked with its M3 screw on the rod (not on the coupler), and run 3 cords to stakes 120°
apart.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Files

```
stl/     print-ready STL files (already oriented)
cad/     FreeCAD 1.1 files: antenna_tower_parts.FCStd (all parts) and antenna_tower_assembly.FCStd
docs/    assembly guide (PDF) in Spanish and English
images/  renders
```

## License

> [!IMPORTANT]
> [CC BY-NC-SA 4.0](LICENSE): you can print, remix and share this design as long as you credit the author, don't use it
> commercially and share your remixes under the same license. If you want to sell prints, ask the author first.

<div align="center">

Did it help with your node? Give the repo a ⭐ and share a photo of your setup in *Issues*.

</div>
