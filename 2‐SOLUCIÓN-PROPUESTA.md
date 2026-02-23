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