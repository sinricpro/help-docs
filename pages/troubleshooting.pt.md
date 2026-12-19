---
title: Solução de Problemas
weight: 4
lang: pt
youtubeId: H-iftzWVTXE
youtubeId2: HEMifE1Xm7E
description: Resolva problemas comuns do Sinric Pro no ESP32 e ESP8266. Conexão instável, dispositivo offline, Alexa ou Google Home sem resposta.
---

## Dicas de solução de problemas 

* Sempre comece tentando nossos sketches de exemplo, alterando apenas as credenciais. Eles foram totalmente testados e funcionam corretamente.

* Há um problema conhecido no ESP32 e ESP8266 onde o WiFi fica instável quando ADC é usado.

* Habilite os logs do SDK para ver o que está sendo enviado e recebido, e para verificar erros e desconexões. Adicione `#define ENABLE_DEBUG` **antes** de `#include "SinricPro.h"`:

    ```c++
    #define ENABLE_DEBUG
    #include "SinricPro.h"
    ...
    ```

    Abra o Monitor Serial para ver os logs.

    * Para habilitar logs do ESP8266, no Arduino IDE:

        1. `Tools -> Debug Serial Port -> Serial`

        2. `Tools -> Debug Level -> SSL + HTTP_CLIENT`

    * Para habilitar logs do ESP32, no Arduino IDE:

        1. `Tools -> Core Debug Level -> Verbose`


* **Logs remotos (via WiFi):** Se a placa estiver instalada onde não é possível conectar um cabo USB, você pode ler os logs em um navegador na mesma rede (ESP8266 e ESP32). Siga a [receita de depuração remota](https://github.com/sinricpro/cookbook/tree/main/remote-debugging) (em inglês): copie `RemoteLog.h` para a pasta do seu sketch e adicione:

    ```c++
    // antes de #include "SinricPro.h"
    #define ENABLE_DEBUG
    #define DEBUG_ESP_PORT Log
    #define NODEBUG_WEBSOCKETS
    #define NDEBUG
    #include "RemoteLog.h"
    #include "SinricPro.h"

    // no setup(), depois que o WiFi conectar
    Log.begin();

    // no loop()
    Log.handle();
    ```

    A página de logs não tem senha, e os logs do SDK incluem sua App Key e os IDs dos dispositivos. Use apenas em uma rede confiável e remova esses valores antes de compartilhar os logs.

* Tente criar um hotspot do seu telefone móvel e conecte seu ESP ao SinricPro via hotspot. Se conseguir conectar ao SinricPro via hotspot, então o problema está com sua rede WiFi. 

* Tente mudar para uma rede WiFi diferente, se possível.

* Às vezes, devido a limitações de memória, o chip ESP pode falhar ao tentar estabelecer a conexão SSL com o servidor SinricPro. Neste caso, você pode tentar desabilitar o recurso SSL adicionando a seguinte linha no **topo do sketch**:

    ```#define SINRICPRO_NOSSL```

* Se você tiver algum delay(x); longo na função loop(), você pode precisar removê-los.
 
* Se nenhuma das opções acima funcionar para você, verifique [issues existentes](https://github.com/sinricpro/esp8266-esp32-sdk/issues) no repositório GitHub ou abra uma [nova](https://github.com/sinricpro/esp8266-esp32-sdk/issues/new)