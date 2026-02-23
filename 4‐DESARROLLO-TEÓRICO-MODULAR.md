# Desarrollo Teórico Modular

## Criterios de Diseño

- Claridad en la señal de alerta.
- Respuesta en tiempo real.
- Código organizado y legible.
- Bajo consumo de recursos.
- Simplicidad estructural.

---

## Cálculo del Índice de Riesgo Ambiental (IRA)

El índice se calcula mediante la siguiente fórmula:

IRA = (0.4 × PM_norm) + (0.3 × Gas_norm) + (0.2 × Humedad_factor) + (0.1 × Temp_factor)

Donde:

- PM_norm y Gas_norm son valores normalizados.
- Humedad_factor y Temp_factor se activan cuando superan umbrales definidos.

La ponderación fue establecida considerando que la concentración de partículas tiene mayor impacto directo en la salud.

---

## Flujo Lógico del Sistema

1. Lectura de sensores.
2. Normalización de datos.
3. Cálculo del IRA.
4. Clasificación del nivel.
5. Activación de alertas.
6. Visualización en LCD.