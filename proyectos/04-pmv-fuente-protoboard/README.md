# Proyecto 4 · Fuente variable para protoboard: del concepto al PMV

**Materia:** Análoga III · Universidad Surcolombiana · noviembre de 2026
**Equipo:** Valentina Triviño Jaimes, Juan David Hernández, Nicolas Cortes Parra, Carlos Julio Bonilla Vargas, Santiago Gómez Gómez
**Orientador:** Ing. Julián Adolfo Ramírez Gutiérrez

📄 [Informe completo (PDF)](Informe_Proyecto_4.pdf)

![PCB del PMV en KiCad](imagenes/pcb_PMV_PRO4.png)

## Qué se hizo

Llevamos el concepto del Proyecto 2 a un **producto mínimo viable (PMV)**:

- Esquemático y PCB en **KiCad**, de una sola cara y pensada para **fresado CNC**. La placa pasó por cinco versiones hasta quedar compacta, con plano de tierra.
- Simulación en **Multisim**.
- Montaje en protoboard, medición con un multímetro **UT61E+** y carcasa **impresa en 3D**.

| Prueba en protoboard | Carcasa 3D |
|---|---|
| ![Prueba](imagenes/p4-prueba.jpg) | ![Carcasa](imagenes/p4-carcasa.jpg) |

## Diseño

Tensión de salida del LM317 (hoja de datos de TI), con R1 = 240 Ω:

```
Vout = 1,25 V · (1 + R2 / R1) + Iadj · R2
```

| Jumper | R2 | Voltaje calculado |
|---|---:|---:|
| JP1 (9 V) | 390 Ω + 1,1 kΩ = 1490 Ω | 9,08 V |
| JP2 (5 V) | 100 Ω + 620 Ω = 720 Ω | 5,04 V |
| JP3 (3,3 V) | 39 Ω + 330 Ω = 369 Ω | 3,19 V |

## Resultados

| Salida | Calculado | Medido | ¿Cumple ±5 %? |
|---|---:|---:|---|
| 3,3 V | 3,19 V | 3,1 V | ❌ −6 % |
| 5 V | 5,04 V | 5,0 V | ✅ |
| 9 V | 9,08 V | 8,9 V | ✅ |
| Directa | 11,3 V | 11,3 V | ✅ (≥ 11 V) |

**Diagnóstico:** la salida de 3,3 V quedó por debajo del mínimo (3,135 V). Cambiando 39 Ω por 62 Ω, R2 = 392 Ω y la salida calculada sube a **3,31 V**. También se cambió la resistencia de los LED de 360 Ω a 1 kΩ, con lo que su corriente baja de unos 26 mA a unos 9 mA.

## Lo que aprendí

- Registrar cada medición en el momento, con foto, instrumento y condiciones.
- Una verificación por requisito deja claro qué cumple, qué no y qué falta probar.
