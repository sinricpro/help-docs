---
title: Solución de problemas
weight: 4
lang: es
description: Soluciona los problemas más comunes de Sinric Pro en ESP32 y ESP8266. Conexión inestable, dispositivo sin conexión, Alexa o Google Home no responden.
---

### Consejos para la solución de problemas 

### La conexión es inestable (el dispositivo alterna entre "online" y "offline" en el panel de SinricPro) 

En ESP32 / ESP8266, añadir un delay() (o código que bloquea durante mucho tiempo) afecta directamente al rendimiento y la estabilidad del Wi-Fi, debido a cómo funciona la pila Wi-Fi. Las esperas cortas (unos pocos ms) suelen ser seguras. Pero las esperas largas (> ~100 ms) pueden provocar timeouts del Wi-Fi, paquetes perdidos o desconexiones.

Si tienes algún delay(x); largo en la función loop(), es posible que tengas que reescribirlo para que no sea bloqueante.

Ejemplo (código incorrecto):


```c++
const int ledPin = 2;

void setup() {   
    pinMode(ledPin, OUTPUT);
}

void loop() {
    delay(5000) //!!!!!!!!!!! DO NOT DO THIS!!!!!!!!!
    digitalWrite(ledPin, !digitalRead(ledPin));
}
```

Ejemplo (código correcto):

```c++
const int ledPin = 2;

// Variables to manage timing
unsigned long previousMillis = 0;  // Stores last time LED was updated
const long interval = 1000;        // Interval for blinking (milliseconds)

void setup() {
    // Initialize the LED pin as an output
    pinMode(ledPin, OUTPUT);
}

void loop() {
    // Get the current time
    unsigned long currentMillis = millis();

    // Check if the interval has passed
    if (currentMillis - previousMillis >= interval) {
        // Save the current time
        previousMillis = currentMillis;

        // Toggle the LED state
        digitalWrite(ledPin, !digitalRead(ledPin));
    }
}
```

### Problema conocido: inestabilidad del WiFi en ESP32/ESP8266 al usar pines ADC

Si estás desarrollando con **ESP32** o **ESP8266** y notas un comportamiento errático del WiFi — como desconexiones frecuentes, señal débil o conexiones fallidas — puede que te hayas topado con una peculiaridad de hardware bien documentada: **inestabilidad del WiFi cuando se usan los pines del conversor analógico-digital (ADC)**.

#### ¿Qué está pasando?

Tanto el ESP32 como el ESP8266 comparten recursos internos entre la radio WiFi y las operaciones del ADC. Cuando el ADC está muestreando activamente (sobre todo a alta frecuencia o con lecturas continuas), puede interferir con la circuitería de RF responsable de la comunicación WiFi. Esto provoca:

- Conexiones WiFi que se caen
- Mayor latencia o pérdida de paquetes
- Dificultad para mantener la asociación con los puntos de acceso
- En casos extremos, fallo total del WiFi hasta reiniciar

Este problema se nota especialmente al:

- Leer sensores analógicos (p. ej., potenciómetros, LDR, joysticks analógicos) en bucles muy rápidos
- Usar `analogRead()` con frecuencia y sin esperas
- Muestrear a alta resolución o velocidad en el ADC del ESP32

#### Soluciones alternativas y buenas prácticas

1. **Añade esperas entre las lecturas del ADC**  
   Evita el sondeo continuo. Introduce pequeñas esperas (p. ej., `delay(10)` o `vTaskDelay()`) entre las lecturas analógicas para darle un respiro a la pila WiFi.

   ```cpp
   int sensorValue = analogRead(A0);
   delay(10); // Let WiFi recover
   ```

## No se puede conectar a SinricPro

* Crea un punto de acceso (hotspot) con tu teléfono móvil y conecta tu ESP a SinricPro a través de él. Si puedes conectarte a SinricPro mediante el punto de acceso, el problema está en tu red WiFi.

* Si es posible, prueba con otra red WiFi.

* Empieza siempre probando nuestros sketches de ejemplo, cambiando solo las credenciales. Se han probado a fondo y funcionan correctamente.

#### Logs

##### Logs del SDK de SinricPro

* Habilita los logs del SDK para ver qué se envía y se recibe, y para revisar errores y desconexiones. Agrega `#define ENABLE_DEBUG` **antes** de `#include "SinricPro.h"`:

    ```c++
    #define ENABLE_DEBUG
    #include "SinricPro.h"
    ...
    ```

    Abre el Monitor Serie para ver los logs.

##### Logs del core de ESP8266/ESP32

* Para habilitar los logs de ESP8266, en el Arduino IDE:

    1. `Tools -> Debug Serial Port -> Serial`

    2. `Tools -> Debug Level -> SSL + HTTP_CLIENT`

* Para habilitar los logs de ESP32, en el Arduino IDE:

    1. `Tools -> Core Debug Level -> Verbose`

##### Logs remotos (por WiFi)

Si la placa está instalada donde no puedes conectar un cable USB, puedes leer los logs en un navegador web de la misma red (ESP8266 y ESP32). Sigue la [receta de depuración remota](https://github.com/sinricpro/cookbook/tree/main/remote-debugging) (en inglés): copia `RemoteLog.h` junto a tu sketch y agrega:

```c++
// antes de #include "SinricPro.h"
#define ENABLE_DEBUG
#define DEBUG_ESP_PORT Log
#define NODEBUG_WEBSOCKETS
#define NDEBUG
#include "RemoteLog.h"
#include "SinricPro.h"

// en setup(), después de conectar el WiFi
Log.begin();

// en loop()
Log.handle();
```

La página de logs no tiene contraseña, y los logs del SDK incluyen tu App Key y los IDs de tus dispositivos. Úsala solo en una red de confianza y elimina esos valores antes de compartir los logs.

#### Limitaciones de memoria

* A veces, debido a limitaciones de memoria, el chip ESP puede fallar al intentar establecer la conexión SSL con el servidor de SinricPro. En ese caso, puedes probar a desactivar SSL agregando `#define SINRICPRO_NOSSL` **al principio del sketch (antes de #include "SinricPro.h")**:

    ```c++
    #define SINRICPRO_NOSSL
    #include "SinricPro.h"
    ...
    ```


 
* Si nada de lo anterior te funciona, revisa las [incidencias](https://github.com/sinricpro/esp8266-esp32-sdk/issues) existentes en el repositorio de GitHub o abre una [nueva](https://github.com/sinricpro/esp8266-esp32-sdk/issues/new)

* Únete a SinricPro en Discord : https://discord.gg/CqjBrkM6
