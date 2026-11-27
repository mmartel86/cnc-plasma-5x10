# Mesa CNC de corte por plasma 5×10 ft · 5×10 ft CNC Plasma Table

[Español](#español) · [English](#english)

> Diseño completo en Fusion 360, planos de corte (DXF), lista de materiales y costeo verificado
> con proveedores de un prototipo comercial de mesa de plasma.

![Mesa de plasma 5x10](images/01_general.png)

![Pórtico y eje Z](images/04_portico_eje_z.png)

---

## Español

### Resumen
| | |
|---|---|
| Área útil | 1524 × 3048 mm (5 × 10 ft) |
| Estructura | Ángulo 2"×3/16, diagonales de solera, larguero y pórtico de PTR 2×4" |
| Movimiento X/Y | Guías HGR20 + carros HGH20CA, cremallera M1.5 y piñón 20T con reducción por banda HTD 5M 3:1 |
| Eje Z | Guías HGR15, husillo SFU1204, NEMA 23, portaantorcha con anticolisión |
| Motores | NEMA 24 4.2 N·m lazo abierto + drivers DM556 (gantry dual en Y) |
| Control | PC con LinuxCNC / QtPlasmaC, tarjeta Mesa 7I96S + THCAD-2 (control de altura por voltaje de arco) |
| Cuba | Cama de agua de 100 mm, lámina cal. 14, 22 lamas reemplazables |
| **Costo de materiales** | **≈ $60,650 MXN** (82 % verificado con proveedores, nov 2026) |

### Lo que demuestra este proyecto
- **Diseño mecánico**: dimensionamiento de guías, carros, transmisión piñón-cremallera y reducción por banda.
- **Diseño para fabricación**: 13 placas listas para corte CNC con lista de corte (`dxf/`).
- **Ingeniería de costo**: se bajó de ≈ $166k (Hiwin, PTR, controlador comercial) a ≈ $60.6k sin perder
  rigidez donde importa. Ver [`docs/costeo.md`](docs/costeo.md).
- **Automatización CAD**: buena parte del modelo (piñones involutos, cremalleras, poleas, cadenas
  portacables, barrenado de placas) se generó con scripts de la API de Fusion 360.

### Contenido
| Carpeta | Qué hay |
|---|---|
| `dxf/` | Placas en DXF 1:1 + `Lista_de_corte.csv` (espesor, cantidad, barrenos) |
| `docs/costeo.md` | Costeo por partida, supuestos, fuentes y la ruta de reducción de costo |
| `images/` | Renders del modelo |
| `cad/` | Ensamble completo en STEP (comprimido) |

### Más vistas
![Vista izquierda](images/02_general_izq.png)
![Frente](images/03_frente.png)

### Estado
Diseño y costeo terminados. Siguiente paso: cotizar corte de placas y construir el primer prototipo.

---

## English

### Overview
A complete 5×10 ft CNC plasma table designed in Fusion 360, with cut-ready DXF plates, a bill of
materials and a supplier-verified cost of **≈ 60,650 MXN (~US$3,000)** for materials.

| | |
|---|---|
| Work area | 1524 × 3048 mm |
| Frame | 2"×3/16 angle, flat-bar bracing, 2×4" rectangular tube rails and gantry beam |
| X/Y motion | HGR20 rails + HGH20CA blocks, M1.5 rack & 20T pinion, HTD 5M 3:1 belt reduction |
| Z axis | HGR15 rails, SFU1204 ball screw, NEMA 23, breakaway torch holder |
| Drives | NEMA 24 4.2 N·m open loop + DM556 (dual-motor gantry on Y) |
| Control | PC running LinuxCNC / QtPlasmaC, Mesa 7I96S + THCAD-2 (arc-voltage torch height control) |

### What it shows
- Mechanical design and component sizing for a rack-and-pinion gantry machine.
- Design for manufacturing: 13 plates ready for CNC cutting, with a cut list.
- Cost engineering: from ≈ 166k MXN down to ≈ 60.6k MXN, with every assumption and source documented.
- CAD automation: involute gears, racks, pulleys, drag chains and hole patterns generated with the Fusion 360 API.

---

**Autor / Author:** Marco Rodríguez · Ensenada, B.C., México
