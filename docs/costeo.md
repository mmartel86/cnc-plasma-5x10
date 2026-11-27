# Costeo del prototipo / Prototype costing

**Fecha de consulta / Prices checked:** 16/nov/2026 · MXN con IVA · Ensenada, B.C.
Cantidades tomadas del modelo de Fusion 360. "Estimado" = no se encontró precio exacto.
No incluye PC, cortadora de plasma, antorcha de máquina ni envíos. Mano de obra propia.

## Supuestos / Assumptions
- Precios de lista en la página de cada proveedor el día de la consulta (vigencia corta, sobre todo importados).
- Tipo de cambio usado para Mesa Electronics: ~20 MXN/USD + envío e importación estimados.
- Acero con flete local (Tijuana–Rosarito–Tecate); fuera de esa zona sumar flete.
- Guías lineales genéricas (no Hiwin original). Motores en lazo abierto.

## Resumen / Summary
| Grupo / Group | Importe (MXN) |
|---|---:|
| Acero y cuba / Steel & water tank | 15,368 |
| Movimiento / Motion (rails, rack, pinions, Z) | 18,094 |
| Transmisión / Belt drives | 3,661 |
| Motores y electrónica / Motors & electronics | 14,784 |
| Varios / Misc. | 8,742 |
| **Total prototipo** | **≈ 60,650** |

82 % del total (≈ $49,600) son precios verificados; 18 % (≈ $11,000) siguen estimados.

## Ingeniería de costo / Value engineering
| Versión | Costo | Decisión |
|---|---:|---|
| Diseño original (PTR, Hiwin, lazo cerrado) | ≈ $166,000 | Descartado |
| Mismo diseño con guías genéricas | ≈ $91,400 | Descartado |
| **Prototipo (ángulo, solera, LinuxCNC)** | **≈ $60,650** | **Vigente** |

Cambios principales: patas y travesaños de ángulo 2"×3/16 en vez de PTR; diagonales de solera;
cuba de 100 mm en lámina cal. 14; placas de 1/4" (salvo laterales del pórtico 3/8");
control por PC con Mesa 7I96S + THCAD-2 (LinuxCNC/QtPlasmaC) en lugar de controlador comercial;
motores NEMA 24 lazo abierto con DM556; eje Z con guías HGR15 y husillo SFU1204.

## Detalle / Detail
### Acero y cuba
| Partida | Cantidad × precio | Fuente | Importe |
|---|---|---|---:|
| PTR 2×4" cal. 11 | 2 tramos × $1,300 | Distribuidor de acero | 2,600 |
| Ángulo 2"×3/16" | 4 tramos × $655 | Distribuidor de acero | 2,620 |
| Solera 1/4"×2" (diagonales) | 3 tramos × $491 | Distribuidor de acero | 1,473 |
| Lámina cal. 14 4×10 | 3 hojas × $1,605 | Distribuidor de acero | 4,815 |
| Ángulo 1-1/2"×1/8" | 2 tramos | estimado | 660 |
| Solera 1/8"×1-1/2" (22 lamas) | 6 tramos | estimado | 1,200 |
| Placas con corte (1/4" y 3/8") | ver `dxf/` | estimado | 2,000 |

### Movimiento
| Partida | Cantidad × precio | Fuente | Importe |
|---|---|---|---:|
| Guías HGR20 + carros HGH20CA (X, Y) | — | Tienda nacional | 8,446 |
| Kit Z: 2 × HGR15 350 mm + 4 carros | 1 × $931 | Mercado Libre | 931 |
| Cremallera M1.5 15×15 | 3×2 m + 2×1.5 m | AliExpress | 6,196 |
| Piñón 20T M1.5 + maquinado | 3 | Amazon MX / estimado | 1,647 |
| Husillo SFU1204 400 mm + BK10/BF10 | 1 × $727 | Amazon MX | 727 |
| Cople flexible 6.35×8 | 1 × $147 | Mercado Libre | 147 |

### Transmisión
| Partida | Cantidad × precio | Fuente | Importe |
|---|---|---|---:|
| Poleas HTD 5M 45T + 15T | 3 juegos | AliExpress | 1,500 |
| Banda HTD 375-5M-15 | 3 × $429 | Mercado Libre | 1,287 |
| Chumacera KFL002 15 mm | 6 × $79 | Mercado Libre | 474 |
| Eje 15 mm y separadores | — | estimado | 400 |

### Motores y electrónica
| Partida | Cantidad × precio | Fuente | Importe |
|---|---|---|---:|
| NEMA 24 4.2 N·m | 3 × $579 | StepperOnline | 1,737 |
| NEMA 23 2.2 N·m (Z) | 1 × $605 | Mercado Libre | 605 |
| Driver DM556 | 4 × $296 | Mercado Libre | 1,184 |
| Mesa 7I96S + THCAD-2 | US$228 + envío | Mesa Electronics | 5,250 |
| Fuente 48 V 600 W | 1 × $484 | Mercado Libre | 484 |
| Fuente 24 V | 1 | estimado | 250 |
| Gabinete 40×30×20 | 1 × $729 | Mercado Libre | 729 |
| Paro de emergencia, clemas | — | estimado | 450 |
| Cable blindado 18/4 (30 m) | 1 × $3,857 | Mercado Libre | 3,857 |
| Sensores inductivos LJ12A3 | 5 × $238 | Mercado Libre | 238 |

### Varios
| Partida | Cantidad × precio | Fuente | Importe |
|---|---|---|---:|
| Cadena portacables 25×38 | 5 m × $442 | Mercado Libre | 2,210 |
| Nivelador M16 | 6 × $189 | Mercado Libre | 1,134 |
| Portaantorcha con anticolisión | 1 × $1,698 | Mercado Libre | 1,698 |
| Tornillería | — | Mercado Libre / estimado | 700 |
| Pintura | — | estimado | 1,500 |
| Consumibles de taller | — | estimado | 1,500 |

## Pendiente / Open items
- Cotizar el corte de placas con los DXF (`dxf/`), hoy estimado.
- Confirmar barreno de poleas y diámetro del portaantorcha.
- Banda 375-5M-15 obliga a ranurar barrenos del motor (+17 mm).
