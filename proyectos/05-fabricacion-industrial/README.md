# Proyecto 5 · Fuente variable para protoboard: del PMV a la fabricación industrial

**Materia:** Análoga III · Universidad Surcolombiana · 26 de noviembre de 2026
**Equipo:** Valentina Triviño Jaimes, Juan David Hernández, Nicolas Cortes Parra, Carlos Julio Bonilla Vargas, Santiago Gómez Gómez
**Orientador:** Ing. Julián Adolfo Ramírez Gutiérrez

📄 [Informe completo (PDF)](Informe_Proyecto_5.pdf)

![Render 3D de la PCB](imagenes/p5-3d-top.jpg)

## Objetivo

Evolucionar la fuente del Proyecto 4 hacia un diseño fabricable y ensamblable industrialmente (JLCPCB), con un presupuesto máximo de USD 20 por pedido sin transporte.

## Mejoras sobre el PMV

- Salida de 3,3 V corregida: 62 Ω + 330 Ω → **3,31 V** teórico, dentro de ±5 %.
- **Diodo D5** para proteger el LM317 cuando se usa la salida directa.
- **Puntos de prueba** VIN, VOUT y GND.
- Migración a **SMD**: 20 componentes SMD y 6 THT solo para conectores.

## PCB

| Parámetro | Valor |
|---|---|
| Dimensiones | 60 × 45 mm (FR-4, 1,6 mm) |
| Capas | 2 de cobre, ruteo solo en F.Cu |
| Vías | 0 |
| Plano de tierra | Zona GND en F.Cu |

## Verificación

| Indicador | Inicio | Final |
|---|---:|---:|
| Errores ERC | 2 | **0** |
| Avisos ERC | 6 | 3 (justificados) |
| Conexiones pendientes | 45 | **0** |
| Errores / avisos DRC | — | **0 / 0** |

## Paquete de fabricación

```
kicad/          ← proyecto KiCad (.kicad_pro, .kicad_sch, .kicad_pcb), BOM y posiciones
fabricacion/
├── gerber/                     ← capas Gerber y perforación (PTH / NPTH)
├── Proyecto5_Gerber_Drill.zip  ← el mismo paquete comprimido, listo para subir a JLCPCB
├── BOM_JLCPCB.csv              ← lista de materiales en formato JLCPCB
└── CPL_JLCPCB.csv              ← posición de componentes en formato JLCPCB
```

JLCPCB procesó todos los archivos y mostró la vista previa del ensamblaje.

## Análisis de costos

La cotización (26 de noviembre de 2026, cinco PCB y ensamblaje de dos unidades) fue de **USD 73,14**, frente a un límite de USD 20, así que **no cumple el presupuesto**. El 67 % del costo viene de la tarifa de configuración del ensamblaje y la carga de alimentadores, no de la placa ni de los componentes. Las propuestas para la siguiente versión: modalidad económica de PCBA, componentes *Basic* en lugar de *Extended*, unificar referencias y comparar otros fabricantes.

## Lo que aprendí

ERC y DRC sin errores verifican el diseño, pero no reemplazan la prueba física. El costo industrial depende tanto de cómo se arma el pedido como del circuito.
