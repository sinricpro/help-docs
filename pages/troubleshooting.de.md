---
title: Fehlerbehebung
weight: 4
lang: de
description: Häufige Sinric Pro Probleme auf ESP32 und ESP8266 beheben. Instabile Verbindung, Gerät offline, Alexa oder Google Home reagiert nicht.
---

### Tipps zur Fehlerbehebung 

### Verbindung ist instabil (Gerät wechselt im SinricPro Dashboard ständig zwischen „online“ und „offline“) 

Beim ESP32 / ESP8266 wirkt sich ein delay() (oder lang blockierender Code) direkt auf die Leistung und Stabilität des WLANs aus. Das liegt an der Funktionsweise des WLAN-Stacks. Kurze Verzögerungen (wenige ms) sind in der Regel unproblematisch. Lange Verzögerungen (> ~100ms) können dagegen zu WLAN-Timeouts, verlorenen Paketen oder Verbindungsabbrüchen führen.

Wenn in deiner loop()-Funktion ein langes delay(x); steht, musst du diese Stellen möglicherweise so umschreiben, dass sie nicht blockieren.

Beispiel (schlechter Code):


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

Beispiel (guter Code):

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

### Bekanntes Problem: Instabiles WLAN auf ESP32/ESP8266 bei Verwendung von ADC-Pins

Wenn du mit **ESP32** oder **ESP8266** entwickelst und dein WLAN sich unberechenbar verhält, etwa mit häufigen Verbindungsabbrüchen, schwachem Signal oder fehlgeschlagenen Verbindungsversuchen, dann hast du es möglicherweise mit einer gut dokumentierten Eigenheit der Hardware zu tun: **instabiles WLAN, während Pins des Analog-Digital-Wandlers (ADC) verwendet werden**.

#### Was passiert da?

Sowohl der ESP32 als auch der ESP8266 nutzen für das WLAN-Funkmodul und den ADC-Betrieb gemeinsame interne Ressourcen. Wenn der ADC aktiv abtastet (vor allem mit hoher Frequenz oder bei kontinuierlichem Auslesen), kann das die HF-Schaltung stören, die für die WLAN-Kommunikation zuständig ist. Die Folgen:

- Abgebrochene WLAN-Verbindungen
- Höhere Latenz oder Paketverlust
- Probleme, die Verbindung zum Access Point aufrechtzuerhalten
- Im Extremfall ein kompletter WLAN-Ausfall bis zum Neustart

Das Problem fällt besonders auf, wenn du:

- Analoge Sensoren (z. B. Potentiometer, LDRs, analoge Joysticks) in engen Schleifen ausliest
- `analogRead()` häufig und ohne Verzögerungen aufrufst
- Am ADC des ESP32 mit hoher Auflösung oder Abtastrate misst

#### Workarounds und bewährte Vorgehensweisen

1. **Verzögerungen zwischen ADC-Messungen einfügen**  
   Vermeide kontinuierliches Polling. Füge zwischen den analogen Messungen kleine Verzögerungen ein (z. B. `delay(10)` oder `vTaskDelay()`), damit der WLAN-Stack Luft zum Atmen hat.

   ```cpp
   int sensorValue = analogRead(A0);
   delay(10); // Let WiFi recover
   ```

## Keine Verbindung zu SinricPro

* Richte auf deinem Mobiltelefon einen Hotspot ein und verbinde deinen ESP darüber mit SinricPro. Wenn die Verbindung über den Hotspot klappt, liegt das Problem an deinem WLAN.

* Wechsle nach Möglichkeit in ein anderes WLAN.

* Probiere immer zuerst unsere Beispiel-Sketches aus und ändere dabei nur die Zugangsdaten. Sie wurden gründlich getestet und funktionieren nachweislich.

#### Logging

##### Logging im SinricPro SDK

* Aktiviere das SDK-Logging, um zu sehen, was gesendet und empfangen wird, und um Fehler und Verbindungsabbrüche zu prüfen. Füge `#define ENABLE_DEBUG` **vor** `#include "SinricPro.h"` ein:

    ```c++
    #define ENABLE_DEBUG
    #include "SinricPro.h"
    ...
    ```

    Öffne den Serial Monitor, um die Logs anzuzeigen.

##### Logging im ESP8266/ESP32-Core

* So aktivierst du ESP8266-Logs in der Arduino IDE:

    1. `Tools -> Debug Serial Port -> Serial`

    2. `Tools -> Debug Level -> SSL + HTTP_CLIENT`

* So aktivierst du ESP32-Logs in der Arduino IDE:

    1. `Tools -> Core Debug Level -> Verbose`

##### Remote-Logging (über WLAN)

Wenn das Board an einem Ort verbaut ist, an dem du kein USB-Kabel anschließen kannst, kannst du die Logs in einem Webbrowser im selben Netzwerk lesen (ESP8266 und ESP32). Folge dem [Rezept zum Remote-Debugging](https://github.com/sinricpro/cookbook/tree/main/remote-debugging) (auf Englisch): Kopiere `RemoteLog.h` neben deinen Sketch und füge Folgendes hinzu:

```c++
// vor #include "SinricPro.h"
#define ENABLE_DEBUG
#define DEBUG_ESP_PORT Log
#define NODEBUG_WEBSOCKETS
#define NDEBUG
#include "RemoteLog.h"
#include "SinricPro.h"

// in setup(), nachdem das WLAN verbunden ist
Log.begin();

// in loop()
Log.handle();
```

Die Log-Seite hat kein Passwort, und die SDK-Logs enthalten deinen App Key und deine Geräte-IDs. Verwende sie nur in einem vertrauenswürdigen Netzwerk und entferne diese Werte, bevor du Logs weitergibst.

#### Speicherbeschränkungen

* Manchmal kann der ESP-Chip wegen begrenzten Speichers beim Aufbau der SSL-Verbindung zum SinricPro-Server scheitern. In diesem Fall kannst du versuchen, SSL zu deaktivieren, indem du `#define SINRICPRO_NOSSL` **ganz oben im Sketch (vor #include "SinricPro.h")** einfügst:

    ```c++
    #define SINRICPRO_NOSSL
    #include "SinricPro.h"
    ...
    ```


 
* Wenn dir nichts davon hilft, sieh im GitHub-Repository nach bestehenden [Issues](https://github.com/sinricpro/esp8266-esp32-sdk/issues) oder eröffne ein [neues](https://github.com/sinricpro/esp8266-esp32-sdk/issues/new)

* Komm zu SinricPro auf Discord : https://discord.gg/CqjBrkM6
