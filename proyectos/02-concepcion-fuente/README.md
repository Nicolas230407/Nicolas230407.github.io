# Proyecto 2 · Fuente variable para protoboard: concepción de una solución electrónica

**Materia:** Análoga III · Universidad Surcolombiana · noviembre de 2026
**Equipo:** Valentina Triviño Jaimes, Juan David Hernández, Nicolas Cortes Parra, Carlos Julio Bonilla Vargas, Santiago Gómez Gómez
**Orientador:** Ing. Julián Adolfo Ramírez Gutiérrez

📄 [Informe completo (PDF)](Informe_Proyecto_2.pdf)

![Esquemático de la fuente](p2-esquematico.jpg)

## Problema

> Estudiantes de Ingeniería Electrónica enfrentan escasez de fuentes de alimentación cuando varios grupos comparten el laboratorio y no tienen una fuente propia para terminar las prácticas fuera de él.

Llegamos a este problema con **Customer Discovery**, el ciclo crear–medir–aprender de **Lean Startup** y los cuatro gates del diseño en ingeniería. Antes descartamos dos ideas (una alarma para emergencias y un tema de energía) porque partían de soluciones y no de problemas.

## Proceso

- Conversaciones con compañeros, un monitor de laboratorio y el ingeniero.
- Encuesta anónima a estudiantes: nadie consideró que los equipos alcancen y al menos la mitad no tiene con qué terminar una práctica en casa.
- Comparación del voltaje máximo (30 V, 15 V o 12 V) según el costo del adaptador y la disipación del LM317.
- Matriz de decisión ponderada para elegir cómo regular:

| Alternativa | Puntaje |
|---|---:|
| **LM317 con jumpers (elegida)** | **80 %** |
| LM317 con potenciómetro | 68 % |
| Módulo reductor (buck) | 61 % |

## Concepto resultante

Fuente pequeña que se acopla junto a la protoboard, alimentada con un adaptador de 12 V y un LM317, con salidas de **3,3 V, 5 V y 9 V** seleccionables por jumpers y una **salida directa de unos 12 V**. Se definieron 11 requisitos medibles (tolerancia de ±5 %, 100 mA, protección contra polaridad invertida, LED indicador y puntos de medición, entre otros).

![Diagrama de bloques](p2-bloques.jpg)

## Lo que aprendí

- Hay que partir de usuarios y situaciones reales, no de una solución escogida de antemano.
- En una encuesta se pregunta por hechos concretos y recientes, no por opiniones sobre la idea.
- Primero se definen los requisitos y luego se compran los materiales.
