# Solución Propuesta

## Descripción General

Se diseñó un sistema autónomo basado en ESP32 que:

1. Lee variables ambientales.
2. Calcula un índice de riesgo ponderado.
3. Clasifica el entorno en cuatro niveles.
4. Activa alertas visuales y sonoras.

El sistema opera sin conexión a internet, realizando todo el procesamiento localmente.

---

## Restricciones de Diseño

### Técnicas
- Procesamiento local sin uso de red.
- Uso de sensores de bajo costo.
- Compatibilidad con arquitectura ESP32.
- Consumo moderado de memoria.

### Económicas
- Componentes comerciales accesibles.
- Presupuesto limitado.

### Regulatorias
- Referencia a recomendaciones internacionales sobre calidad del aire.
- Uso académico sin certificación oficial.

### Espacio
- Diseño compacto y portable.

### Temporales
- Desarrollo dentro del periodo académico asignado.

### Escalabilidad
- Posibilidad futura de agregar conectividad o almacenamiento de datos.

Arquitectura del Sistema

Diagrama de Bloques Hardware


Descripción:
Los sensores envían datos al ESP32. El microcontrolador procesa la información y activa dispositivos de salida como LCD, LED RGB, NeoPixel y buzzer.

## Diagrama de Bloques Software

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/be15c741-a83e-4f1c-b77f-996b9b9295a0" />



Flujo:
	1.	Lectura de sensores
	2.	Normalización
	3.	Cálculo del índice
	4.	Clasificación
	5.	Activación de alertas
	6.	Visualización

────────────────────────

## Diagrama de Clases

Estructura propuesta:

Clase Sensor
	•	leer()
	•	obtenerValor()

Clase SensorGas hereda Sensor
Clase SensorParticulas hereda Sensor
Clase SensorAmbiental hereda Sensor

Clase CalculadorIndice
	•	normalizar()
	•	calcularIndice()
	•	clasificar()

Clase SistemaAlerta
	•	activarLED()
	•	activarBuzzer()

Clase PantallaLCD
	•	mostrarDatos()

Clase SistemaPrincipal
	•	setup()
	•	loop()
	•	ejecutarCiclo()

Relaciones:
SistemaPrincipal usa sensores, CalculadorIndice, SistemaAlerta y PantallaLCD.

<img width="1536" height="1024" alt="image3333" src="https://github.com/user-attachments/assets/0acef249-ba0e-4eca-9af2-fe326fe86799" />


────────────────────────

## Diagrama de Secuencia

Flujo principal:

SistemaPrincipal → Sensor : leer()
Sensor → SistemaPrincipal : valor
SistemaPrincipal → CalculadorIndice : calcularIndice()
CalculadorIndice → SistemaPrincipal : nivel
SistemaPrincipal → SistemaAlerta : activar()
SistemaPrincipal → PantallaLCD : mostrarDatos()


<img width="1536" height="1024" alt="image2222" src="https://github.com/user-attachments/assets/c694231c-03f9-4a20-ab8d-f0cecda22e20" />

