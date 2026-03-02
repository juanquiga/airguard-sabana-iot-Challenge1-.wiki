# Desarrollo Teórico Modular

## Criterios de Diseño

- Claridad en la señal de alerta.
- Respuesta en tiempo real.
- Código organizado y legible.
- Bajo consumo de recursos.
- Simplicidad estructural.

---



 ## Definición de Rangos para la Clasificación de la Calidad del Aire (ICA)

El sistema clasifica la calidad del aire en tres niveles: Normal, Contaminado (Aire Denso) y Peligro (Alta Contaminación). Esta clasificación se basa en los valores obtenidos de dos variables principales: el nivel de partículas (PM) y el nivel de gases contaminantes.

Los valores leídos por el microcontrolador provienen de entradas analógicas que se escalan para simular mediciones reales. En el caso del material particulado (PM), los datos se convierten a un rango de 0 a 500. Para el gas contaminante, los datos se escalan a un rango de 0 a 100. Esta conversión permite trabajar con valores comparables a los utilizados en sistemas reales de monitoreo ambiental.

## 1. Nivel Normal

Se considera que el aire está en condiciones normales cuando:
	•	PM ≤ 100
	•	Gas ≤ 45

En este rango no se activa ninguna alerta sonora o visual. El sistema únicamente muestra en pantalla los valores ambientales medidos (temperatura, presión, partículas y gas).

Este nivel representa condiciones seguras, donde no existe un riesgo inmediato para la salud.

## 2. Nivel Contaminado (Aire Denso)

Se clasifica como aire denso o contaminado cuando:
	•	PM > 100
	•	o Gas > 45

Este nivel indica una condición de advertencia. Aunque no representa un peligro extremo, sí señala que la calidad del aire comienza a deteriorarse. En esta situación se activa una alerta preventiva mediante un LED encendido y un sonido de frecuencia media.

El objetivo de este rango es generar conciencia temprana y permitir tomar medidas antes de que la contaminación alcance niveles críticos.

## 3. Nivel Peligro (Alta Contaminación)

Se considera peligroso cuando:
	•	PM > 250
	•	o Gas > 75

En este caso, el sistema activa una alerta sonora de mayor intensidad y mantiene el indicador visual encendido. Este rango simula niveles críticos de contaminación, donde la exposición prolongada puede representar un riesgo significativo para la salud.

---

## Flujo Lógico del Sistema

1. Lectura de sensores.
2. Normalización de datos.
3. Cálculo del IRA.
4. Clasificación del nivel.
5. Activación de alertas.
6. Visualización en LCD.