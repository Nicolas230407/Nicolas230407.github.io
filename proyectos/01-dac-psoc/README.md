# Proyecto 1 · Caracterización experimental del VDAC8 de la PSoC 5LP

**Exploración analógica con PSoC 5LP** · Análoga III · Universidad Surcolombiana · 2026
**Equipo (Grupo 3, DAC de tensión):** Juan David Hernández Londoño, Valentina Triviño Jaimes, Nicolas Cortes Parra, Carlos Julio Bonilla Vargas, Santiago Gómez Gómez
**Docente:** Ing. Julián Adolfo Ramírez Gutiérrez

📄 [Informe completo (PDF)](Informe_Proyecto_1.pdf)

![Tensión de salida frente al código digital](imagenes/p1-grafica-codigo.jpg)

## Pregunta del experimento

¿Cómo se comporta el VDAC8 de la PSoC 5LP al variar el código digital de entrada, y cómo influye la carga conectada a su salida en la tensión obtenida?

## Montaje y configuración

- Tarjeta **PSoC 5LP CY8CKIT-059**, programada en **PSoC Creator**.
- Componente **VDAC8** en el rango de 0 a 4,080 V (16 mV/bit), velocidad *Slow*, fuente *CPU / Data Bus* y modo *Register Write*.
- Salida por el puerto **P3[0]** (pin físico 29), medida con multímetro digital.
- El código se cambia con `VDAC8_1_SetValue(D)`.

Tensión ideal de salida:

```
Vout = D / 256 · 4,096 V = D · 0,016 V      (D = 0 … 255)
```

![Configuración del VDAC8](imagenes/p1-configuracion.jpg)

## Resultados

### Código digital y tensión de salida

| Código D | Hex | V teórica (V) | V medida (V) | Error (V) |
|---:|:---:|---:|---:|---:|
| 0 | 00 | 0,000 | 0,00 | 0,000 |
| 32 | 20 | 0,512 | 0,52 | +0,008 |
| 64 | 40 | 1,024 | 1,05 | +0,026 |
| 96 | 60 | 1,536 | 1,56 | +0,024 |
| 100 | 64 | 1,600 | 1,63 | +0,030 |
| 128 | 80 | 2,048 | 2,07 | +0,022 |
| 160 | A0 | 2,560 | 2,58 | +0,020 |
| 192 | C0 | 3,072 | 3,08 | +0,008 |
| 224 | E0 | 3,584 | 3,57 | −0,014 |
| 255 | FF | 4,080 | 4,05 | −0,030 |

- Error absoluto promedio: **18,2 mV**. Error absoluto máximo: **30 mV**.
- Mínimo (D = 0): 0,00 V. Máximo (D = 255): **4,054 V**, es decir, −26 mV respecto al teórico.

### Efecto de la carga (D = 128) y resistencia de salida

Con el modelo de Thévenin, `Rout = RL · (Voc / VL − 1)`, con Voc = 2,07 V:

| RL (kΩ) | VL (V) | Rout estimada (kΩ) |
|---:|---:|---:|
| 20 | 1,13 | 16,64 |
| 10 | 0,77 | 16,88 |
| 4,7 | 0,44 | 17,41 |
| 2,7 | 0,29 | 16,60 |
| 1 | 0,11 | 17,82 |

Resistencia de salida estimada: **≈ 17,1 kΩ**, a un 6,7 % del valor típico de la documentación (unos 16 kΩ).

![Tensión frente a resistencia de carga](imagenes/p1-grafica-carga.jpg)

![Prueba de carga](imagenes/p1-prueba-carga.jpg)

## Conclusiones

- La relación entre el código y la tensión es prácticamente lineal y las mediciones quedan cerca del modelo ideal.
- La salida del VDAC8 tiene una resistencia interna alta, de unos 17 kΩ. Con cargas de pocos kΩ la tensión cae mucho, así que para alimentar una carga real hace falta un búfer (por ejemplo, un amplificador operacional como seguidor).

## Archivos

```
01-dac-psoc/
├── Informe_Proyecto_1.pdf   ← informe final
├── latex/
│   ├── main.tex             ← fuente LaTeX del informe
│   └── figuras/             ← figuras, fotos de medición y gráficas
└── imagenes/                ← imágenes usadas en el portafolio
```
