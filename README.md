<a id="readme-top"></a>

<div align="center">

**Español** · [English](README.en.md)

<img src="images/banner_es.png" alt="Torre de antena modular impresa en 3D para nodos Meshtastic y MeshCore" width="100%">

### Torre de antena modular impresa en 3D para nodos Meshtastic y MeshCore

Triangular o cuadrada, con varillas de 30 cm, tornillos M3 y cuerda. Crece por tramos y se desmonta entera.

[![Licencia: CC BY-NC-SA 4.0](https://img.shields.io/badge/licencia-CC%20BY--NC--SA%204.0-lightgrey)](LICENSE)
![Sin soportes](https://img.shields.io/badge/impresi%C3%B3n-sin%20soportes-3a4a2a)
![PLA](https://img.shields.io/badge/material-PLA-3a4a2a)
![Varillas Ø10 mm](https://img.shields.io/badge/varillas-%C3%9810%20mm-3a4a2a)
![Para nodos Meshtastic y MeshCore](https://img.shields.io/badge/nodos-Meshtastic%20%C2%B7%20MeshCore-67ea94)

[![Descargar STL](https://img.shields.io/badge/Descargar-STL-ff6b1a?style=for-the-badge)](stl/)
[![Manual de montaje (PDF)](https://img.shields.io/badge/Manual-PDF-3a4a2a?style=for-the-badge)](docs/assembly-guide_es.pdf)
[![Archivos FreeCAD](https://img.shields.io/badge/FreeCAD-FCStd-1e2618?style=for-the-badge)](cad/)

<a href="#para-qué-sirve">Para qué sirve</a> ·
<a href="#piezas">Piezas</a> ·
<a href="#material">Material</a> ·
<a href="#impresión">Impresión</a> ·
<a href="#montaje">Montaje</a> ·
<a href="#nodo-dentro-de-la-torre-soporte-interior">Soporte interior</a>

</div>

<a id="para-qué-sirve"></a>
## Para qué sirve

Cuando un nodo **Meshtastic** o **MeshCore** se va a quedar un tiempo en el mismo sitio, un trípode se queda corto: hace
falta una base que se pueda clavar al suelo, más rigidez y un lugar para la caja del nodo. Esta torre es una celosía
ligera de varillas y cuerda, con una antena ligera arriba.

<table>
  <tr>
    <td width="40%" align="center"><img src="images/tower_spin.gif" alt="La torre cuadrada montada girando" width="100%"></td>
    <td>

📡 **Antena arriba y vertical:** la cabeza lleva en el centro un alojamiento para el mástil, otra varilla de Ø10 mm.

🔺 **Triangular o cuadrada:** la triangular gasta menos varillas y plástico; la cuadrada admite el soporte interior.

📏 **Altura modular:** 1,21 m con 4 tramos y 1,49 m con el mástil. Cada tramo sube 302 mm.

🔋 **Nodo dentro de la torre:** el soporte interior encaja a presión en las 4 varillas, sin tornillos.

🪢 **Rígida gracias a la cuerda:** una X de cuerda en cada cara evita que la torre se tuerza.

🔩 **Solo tornillos M3:** roscan directamente en el plástico, sin tuercas ni insertos.

</td>
  </tr>
</table>

Usa las mismas varillas de Ø10 × 300 mm que el trípode [`3d-printed-antenna-tripod`](https://github.com/antonigaudi/3d-printed-antenna-tripod), así que sus cabezales y su pinza
para el nodo también valen en el mástil de la torre.

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

<a id="piezas"></a>
## Piezas

Todas las imágenes a la misma escala:

![Las 8 piezas impresas a la misma escala](images/parts_same_scale.png)

Elige una torre: piezas 1 a 3 para la triangular o 4 a 6 para la cuadrada. Cantidades para 4 tramos.

| # | Pieza | Cant. | STL | Cómo reconocerla |
|---|-------|-------|-----|------------------|
| 1 | Base triangular | 1 | [`triangular_base.stl`](stl/triangular_base.stl) | Triángulo con 3 orejas y tubos cortos abiertos por arriba |
| 2 | Nodo triangular | 3 | [`triangular_node.stl`](stl/triangular_node.stl) | Triángulo sin orejas, con 3 tubos largos |
| 3 | Cabeza triangular | 1 | [`triangular_top.stl`](stl/triangular_top.stl) | Triángulo con orejas y un tubo en el centro para el mástil |
| 4 | Base cuadrada | 1 | [`square_base.stl`](stl/square_base.stl) | Cuadrado con 4 orejas y tubos cortos abiertos por arriba |
| 5 | Nodo cuadrado | 3 | [`square_node.stl`](stl/square_node.stl) | Cuadrado sin orejas, con 4 tubos largos |
| 6 | Cabeza cuadrada | 1 | [`square_top.stl`](stl/square_top.stl) | Cuadrado con orejas, una cruz y un tubo en el centro |
| 7 | Soporte interior | opcional | [`square_inner_tray.stl`](stl/square_inner_tray.stl) | Bandeja con 4 brazos acabados en pinza. Solo para la cuadrada |
| 8 | Anillo de vientos | opcional | [`guy_ring.stl`](stl/guy_ring.stl) | La más pequeña: un tubo corto con 3 orejas |

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

<a id="material"></a>
## Material

Para una torre de 4 tramos con mástil:

| | Triangular | Cuadrada |
|---|---|---|
| Varillas de Ø10 × 300 mm | 13 (12 + mástil) | 17 (16 + mástil) |
| Tornillos M3×8 | 25 | 33 |
| Cuerda para las X | unos 10 m | unos 13 m |
| PLA | 223 g | 293 g |
| Tiempo de impresión | unas 16 h | unas 21 h |
| Cada tramo más | 1 nodo, 3 varillas y 6 M3 | 1 nodo, 4 varillas y 8 M3 |

- Varillas de aluminio, fibra de vidrio, acero o espiga de madera.
- Cuerda de 1 a 2 mm que no estire (paracord fino, Dyneema o cable). Los agujeros son de Ø4 mm.
- Piquetas o tornillos de Ø5 mm para las orejas de la base, y más cuerda y piquetas para los vientos.

<a id="impresión"></a>
## Impresión

Los STL ya vienen en la orientación correcta para imprimir. Cárgalos tal cual.

| Ajuste | Valor |
|--------|-------|
| Material | PLA (también vale PETG) |
| Boquilla / capa | 0,4 mm / 0,24 mm (primera capa 0,2 mm) |
| Paredes | 4 |
| Relleno | 15 % giroide |
| Soportes | No |
| Adherencia | Falda |

> [!TIP]
> Mira el tamaño de tu cama antes de elegir: la base y la cabeza triangulares miden 201 × 176 mm; las cuadradas,
> 174 × 174 mm.

> [!NOTE]
> Los agujeros de las varillas son de Ø10,4 mm. Si tu impresora deja los agujeros pequeños más justos de lo normal,
> pásales una broca. El techo de cada tubo es un puente corto y sale bien sin soporte.

<details>
<summary><b>Tiempo y PLA de cada pieza</b> (calculados por Cura con estos ajustes)</summary>

| Pieza | Tiempo | PLA |
|-------|--------|-----|
| Base triangular | 2 h 42 min | 37 g |
| Nodo triangular | 3 h 11 min | 45 g |
| Cabeza triangular | 3 h 38 min | 51 g |
| Base cuadrada | 3 h 31 min | 49 g |
| Nodo cuadrado | 4 h 10 min | 60 g |
| Cabeza cuadrada | 4 h 34 min | 64 g |
| Soporte interior | 2 h 41 min | 34 g |
| Anillo de vientos | 28 min | 7 g |

</details>

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

<a id="montaje"></a>
## Montaje

El [manual gráfico](docs/assembly-guide_es.pdf) muestra cada paso. En resumen:

<table>
  <tr>
    <td align="center" width="25%"><img src="images/assembly_step1.png" alt="Paso 1: base y varillas" width="200"><br><b>1 · Base</b></td>
    <td align="center" width="25%"><img src="images/assembly_step2.png" alt="Paso 2: nodo y tramo siguiente" width="200"><br><b>2 · Tramos</b></td>
    <td align="center" width="25%"><img src="images/assembly_step3.png" alt="Paso 3: X de cuerda en cada cara" width="200"><br><b>3 · Cuerda</b></td>
    <td align="center" width="25%"><img src="images/assembly_step4.png" alt="Paso 4: cabeza y mástil" width="200"><br><b>4 · Cabeza y mástil</b></td>
  </tr>
</table>

En naranja, lo que se añade en cada paso. Las imágenes son de la cuadrada; la triangular se monta igual.

1. **Base:** clava una piqueta por cada oreja, mete una varilla hasta el fondo en cada esquina y aprieta su M3. No lo aprietes demasiado.
2. **Tramos:** encaja un nodo sobre las varillas hasta el tope, aprieta los M3 y mete las varillas del tramo siguiente. Repite.
3. **Cuerda:** en cada cara de cada tramo, cruza dos cuerdas en X entre los agujeros de las esquinas y ténsalas.
4. **Cabeza y mástil:** encaja la cabeza en las últimas varillas, mete el mástil en el tubo central y aprieta los M3. Pon también las X del último tramo.

> [!WARNING]
> Las X de cuerda son imprescindibles: sin ellas la torre se tuerce. Si pasa de 1 m o hay viento, pon también vientos
> desde las orejas de la cabeza hasta 3 o 4 piquetas. Está pensada para antenas ligeras.

<a id="nodo-dentro-de-la-torre-soporte-interior"></a>
### Nodo dentro de la torre: soporte interior

<img src="images/inner_tray_mounted.png" alt="Soporte interior montado en la torre cuadrada" align="right" width="200">

Solo para la torre cuadrada. Antes de poner el nodo de encima, baja el soporte entre las 4 varillas **girado unos 12° en
sentido horario** (visto desde arriba) hasta que apoye en los tubos del nodo. Gíralo en sentido antihorario y las 4 pinzas
encajan a la vez. Para sacarlo, gíralo al revés.

La bandeja mide 64 × 64 mm, con 4 agujeros M3 a 40 × 40 mm para atornillar la caja y un paso de cable de Ø12 mm.

<br clear="right">

### Mástil con vientos

El anillo de vientos sirve para sujetar un mástil de una sola varilla, sin torre, hecho con los empalmes del trípode
[`3d-printed-antenna-tripod`](https://github.com/antonigaudi/3d-printed-antenna-tripod). Pon un anillo cada 60-90 cm, apretado con su M3 sobre la varilla (no sobre el empalme), y
lleva 3 cuerdas a piquetas separadas 120°.

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

## Archivos

```
stl/     STL listos para imprimir (ya orientados)
cad/     FreeCAD 1.1: antenna_tower_parts.FCStd (todas las piezas) y antenna_tower_assembly.FCStd
docs/    manual de montaje en PDF (español e inglés)
images/  renders
```

## Licencia

> [!IMPORTANT]
> [CC BY-NC-SA 4.0](LICENSE): puedes imprimir, modificar y compartir el diseño si citas al autor, no lo usas con fines
> comerciales y compartes tus versiones con la misma licencia. Si quieres vender impresiones, pregunta antes al autor.

<div align="center">

¿Te ha servido para tu nodo? Dale una ⭐ al repositorio y comparte una foto de tu montaje en *Issues*.

</div>
