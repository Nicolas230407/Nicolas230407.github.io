# Proyecto 6 · Póster: Diseño de fuente variable portátil

**Síntesis de los proyectos 4 y 5** · Análoga III · Universidad Surcolombiana · 2026-B
**Equipo:** Valentina Triviño Jaimes, Santiago Gómez Gómez, Carlos Julio Bonilla Vargas, Nicolas Cortes Parra, Juan David Hernández Londoño

📄 [Póster final (PDF)](Poster_Proyecto_6.pdf)

## Versiones del póster que diseñé

| Versión | Archivo | Qué cambió después |
|---|---|---|
| 1 · 17 de noviembre | [PDF](versiones/Poster_P6_version1_17nov.pdf) | Se reorganizó con el ciclo de Lean Startup y una tabla de decisiones A → D |
| Antepenúltima · 26 de noviembre | [PDF](versiones/Poster_P6_version4_26nov.pdf) | Se agregaron las mediciones del Proyecto 4 y se aclaró que no se cumplió el precio |
| Final · 29 de noviembre | [PDF](Poster_Proyecto_6.pdf) | Versión entregada |

El póster cuenta el recorrido completo con el ciclo de Lean Startup (ideas → crear → producto → medir → datos → aprender):

1. Problema y primer supuesto, a partir de 15 personas entrevistadas o encuestadas.
2. Evolución del esquemático en cuatro versiones (A a D) y por qué se pasó de una a otra.
3. El PMV fabricado del Proyecto 4.
4. Comparación entre la versión del Proyecto 4 y la versión industrial del Proyecto 5.

## Cumplimiento de los requerimientos

| Requerimiento | Resultado | Estado |
|---|---|---|
| Salidas de 3,3 / 5 / 9 V con ±5 % | PCB fresada (P4): 3,2 · 4,9 · 9,0 V medidos. Diseño industrial (P5): 3,31 V teórico | ✅ Cumple |
| Portátil, junto a la protoboard | Placa de 60 × 45 mm | ✅ Cumple |
| Un solo voltaje a la vez | Selección con jumpers | ✅ Cumple |
| LED seguro (≤ 20 mA) | ≈ 9 mA con 1 kΩ | ✅ Cumple |
| Protección y verificación | Diodo D5 y puntos VIN, VOUT y GND | ✅ Cumple |
| PCB fabricable | ERC y DRC sin errores; archivos aceptados por JLCPCB | ✅ Cumple |
| Bajo costo (≤ USD 20) | USD 73,14 | ❌ No cumple |

El diseño final cumplió todos los requerimientos técnicos. El único que no se cumplió fue el precio: la cotización de USD 73,14 superó por mucho el límite de USD 20. La placa industrial no se fabricó, así que sus 3,31 V siguen siendo un valor teórico.

![Póster](p6-poster.jpg)
