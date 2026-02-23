# Arquitectura del Sistema

## Arquitectura de Hardware

Componentes principales:

- ESP32
- Sensor BME280
- Dos entradas analógicas (simulación partículas y gases)
- Pantalla LCD 16x2 I2C
- LED RGB
- Tira NeoPixel
- Buzzer

### Flujo de Hardware

Sensores → ESP32 → Cálculo del IRA → Sistema de alerta (LCD + LEDs + Buzzer)

---

## Arquitectura de Software

El sistema se organiza en módulos:

- Módulo de lectura de sensores  
- Módulo de normalización  
- Módulo de cálculo del índice  
- Módulo de clasificación  
- Módulo de alertas  
- Módulo de visualización  

Esta estructura facilita mantenimiento y escalabilidad.