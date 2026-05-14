# Práctica 7A — Reproducción de audio I2S desde memoria interna (PROGMEM)

## Descripción

Este ejercicio reproduce un archivo de audio en formato **AAC** almacenado directamente en la memoria Flash del ESP32 (PROGMEM) a través del bus **I2S**. La señal digital se envía al amplificador **MAX98357A**, que la convierte a señal analógica y la amplifica para un altavoz.

No se necesita ninguna tarjeta SD: el propio firmware contiene el audio como un array en `sampleaac.h`.

## Hardware necesario

| Componente | Cantidad |
|---|---|
| ESP32 (DevKit) | 1 |
| Amplificador I2S MAX98357A | 1 |
| Altavoz (4Ω o 8Ω) | 1 |
| Cables jumper | 5 |

## Conexionado

| MAX98357A | ESP32 |
|---|---|
| BCLK | GPIO 26 |
| LRC (WS) | GPIO 25 |
| DIN (SD) | GPIO 22 |
| GND | GND |
| VIN | 3.3V o 5V |

> El altavoz se conecta entre los pines **+** y **–** del MAX98357A.

## Software y dependencias

- **PlatformIO** con framework Arduino
- Librería: `earlephilhower/ESP8266Audio @ ^1.9.7`

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
lib_deps =
    earlephilhower/ESP8266Audio @ ^1.9.7
```

## Estructura de archivos necesaria

```
src/
├── main.cpp
└── sampleaac.h   ← array con el audio AAC en PROGMEM
```

El archivo `sampleaac.h` contiene el audio codificado como un array de bytes en Flash. Puede generarse desde cualquier archivo `.aac` con herramientas como `xxd` o los ejemplos de la propia librería ESP8266Audio.

## Funcionamiento del código

1. Se crea un objeto `AudioFileSourcePROGMEM` que apunta al array `sampleaac` en Flash.
2. Se instancia el decodificador `AudioGeneratorAAC` que procesa el stream AAC.
3. Se configura la salida `AudioOutputI2S` con:
   - Ganancia de `0.125` (valor seguro para no saturar el amplificador).
   - Pines I2S: **BCLK → GPIO 26**, **LRC → GPIO 25**, **DIN → GPIO 22**.
4. En el `loop()`, se llama repetidamente a `aac->loop()` para decodificar y enviar el audio frame a frame por I2S.
5. Cuando el archivo termina, `isRunning()` devuelve `false` y el programa imprime `"Reproduccion finalizada."` y entra en estado inactivo.

## Salida esperada por el puerto serie

```
Iniciando reproduccion I2S desde PROGMEM...
Reproduccion finalizada.
Sound Generator Idle...
Sound Generator Idle...
```

Durante la reproducción no hay salida serie (el procesador está ocupado decodificando). Al terminar el archivo, imprime el mensaje de finalización y luego el mensaje de inactividad cada segundo.

## Explicación del protocolo I2S en este ejercicio

El bus I2S utiliza **3 líneas**:

- **BCLK (GPIO 26)**: reloj de bit, sincroniza cada bit transmitido. Para audio a 44.1 kHz estéreo 16 bits la frecuencia es 44100 × 16 × 2 = **1.411 MHz**.
- **LRC/WS (GPIO 25)**: Word Select, indica si se está transmitiendo el canal izquierdo (LOW) o derecho (HIGH).
- **DIN (GPIO 22)**: datos serie, el audio se transmite en complemento a 2, MSB primero.

El ESP32 actúa como **maestro I2S** generando BCLK y LRC. El MAX98357A actúa como **esclavo**, recibe la señal digital, la convierte a analógica mediante su DAC interno y la amplifica hasta 3.2 W (altavoz 4Ω).