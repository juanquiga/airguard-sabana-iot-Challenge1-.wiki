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

## Simulacion

Presentamos nuestra simulación del reto:

<img width="710" height="455" alt="image" src="https://github.com/user-attachments/assets/1608dd5c-355e-4162-808b-d5c857931420" />

esta simulación es capaz de saber cuando el ambiente es sano o contaminado, funciona con el siguiente codigo:

#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include "DHT.h"

// --- CONFIGURACIÓN DE PINES ---
#define DHTPIN 15          // Pin de datos del DHT22
#define DHTTYPE DHT22      
#define PIN_GAS 34         // Potenciómetro 1 (Simula MQ-135)
#define PIN_PM 35          // Potenciómetro 2 (Simula Material Particulado)
#define PIN_BUZZER 13      // Alerta sonora
#define PIN_LED_INT 2      // LED interno del ESP32

// Inicialización de objetos
DHT dht(DHTPIN, DHTTYPE);
LiquidCrystal_I2C lcd(0x27, 16, 2); 

void setup() {
  Serial.begin(115200);
  dht.begin();
  
  // Inicializar LCD
  lcd.init();
  lcd.backlight();
  
  pinMode(PIN_BUZZER, OUTPUT);
  pinMode(PIN_LED_INT, OUTPUT);
  
  // Mensaje de bienvenida (Punto extra por profesionalismo)
  lcd.setCursor(0, 0);
  lcd.print("SISTEMA AMBIENTAL");
  lcd.setCursor(0, 1);
  lcd.print("SABANA CENTRO");
  delay(3000);
  lcd.clear();
}

void loop() {
  // 1. LECTURA DE SENSORES
  float h = dht.readHumidity();
  float t = dht.readTemperature();
  
  // Convertimos la señal analógica (0-4095) a unidades entendibles
  int valorGasRaw = analogRead(PIN_GAS);
  float nivelGas = (valorGasRaw / 4095.0) * 100.0; // 0 a 100% de saturación
  
  int valorPMRaw = analogRead(PIN_PM);
  float nivelPM = (valorPMRaw / 4095.0) * 500.0;  // 0 a 500 ug/m3 (Rango PM2.5)

  // 2. LÓGICA DE FUSIÓN (El cerebro del Challenge 1)
  // Se activa si el PM es peligroso (>150) O si hay mucho gas (>60%)
  // También si hay riesgo de incendio (Calor extremo + Aire seco)
  bool alertaCritica = (nivelPM > 150.0 || nivelGas > 60.0 || (t > 38.0 && h < 20.0));

  // 3. ACCIÓN Y VISUALIZACIÓN IN SITU
  if (alertaCritica) {
    // Alerta Visual en LCD
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("!!! PELIGRO !!!");
    lcd.setCursor(0, 1);
    lcd.print("AIRE CONTAMINADO");
    
    // Alerta Sonora y LED
    digitalWrite(PIN_LED_INT, HIGH);
    tone(PIN_BUZZER, 800); // Tono de advertencia
  } else {
    noTone(PIN_BUZZER);
    digitalWrite(PIN_LED_INT, LOW);
    
    // Mostrar datos normales en la LCD
    // Fila 0: Temperatura y Humedad
    lcd.setCursor(0, 0);
    lcd.print("T:"); lcd.print(t, 1); lcd.print("C  H:"); lcd.print(h, 0); lcd.print("%");
    
    // Fila 1: Gas y PM (Simulados)
    lcd.setCursor(0, 1);
    lcd.print("G:"); lcd.print(nivelGas, 0); lcd.print("% PM:"); lcd.print(nivelPM, 0);
  }

  // 4. REPORTE POR SERIAL (Para tu sustento técnico)
  Serial.print("Temp: "); Serial.print(t);
  Serial.print(" | Hum: "); Serial.print(h);
  Serial.print(" | Gas%: "); Serial.print(nivelGas);
  Serial.print(" | PM ug/m3: "); Serial.println(nivelPM);

  delay(2000); // Actualización cada 2 segundos (Tiempo Real)
}

<img width="737" height="594" alt="image" src="https://github.com/user-attachments/assets/3a3a007c-37fb-4e11-b90f-e1ddb11d90e4" />

<img width="730" height="552" alt="image" src="https://github.com/user-attachments/assets/bdfe153d-44c4-4481-aadb-36062cf2afc0" />

