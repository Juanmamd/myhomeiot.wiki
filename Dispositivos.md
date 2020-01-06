Raspberry Pi 3 o 4 (o dispositivo similar)
- Conexión LAN al router ADSL
- Emite una SSID específica para dispositivos domóticos. Así se aisla la red WIFI de usuarios de la de dispositivos
- Conectado por HDMI a la TV para controlarla
- Posible micrófono para un asistente por voz
- Dongle de radio para capturar eventos 433Mhz. Posiblemente para emitir comandos 433 Mhz también.

Sonoff con tasmota o ESPHome
- Sonoff mini para control de luces e interruptores
  - Detector de movimiento por microondas rcwl-0516 conectado al Sonoff
  - Resistencia LDR conectado al rcwl-0516 para tener en cuenta la iluminación. No se tendrá el dato de iluminación en el sonoff, la LDR solo sirve para regular cuándo se activa el RCWL.
- Sonoff basic con DHT11/DHT22 y LDR para monitorización ambiental y control de algún dispositivo
- Sonoff DHT16 para control del depósito de agua, mediante lectura de la temperatura y control de la resistencia para calentar.

ESP8266/ESP32 con ESPHome
- Dispositivos en cajas DIY con sensores varios:
  - DHT11/DHT22 para temperatura y humedad
  - rcwl-0516 para detección de personas
  - LDR para lectura de iluminación
  - 