# Dispositivos y hardware

* Servidor principal: Raspberry Pi (3 ó 4). También podría ser cualquier miniPC, como veremos más adelante intentaremos ser agnósticos con el hardware

**Dispositivos comerciales**

* Sonoff mini para control de luces e interruptores, personalizándolos con Tasmota o ESPHome
* Sonoff basic, personalizado con Tasmota y ESPHome para sensores ambientales conectados a corriente AC. Por lo tanto no es fácil moverlos de un sitio a otro, al tener que estar conectado.

**Dispositivos DiY**

* ESP8266/ESP32 para construir sensores ambientales alimentados por baterías que puedan colocarse en sitios distintos.
* ESP32 + camara web, para videovigilancia y reconocimiento de imágenes
* Receptor y emisor de RF 433Mhz, para integrarnos con dispositivos con esta tecnología. Alarmas analógicas, mandos a distancia, estaciones climáticas, lectores de consumo, etc
* Sensores de humedad para plantas.

**Software instalado**

* Homeasisstant, instalación Hassio basada en docker. 
* RTL-SDR para sintonizar 433 Mhz y gestionar eventos y mandos a distancia

**Integraciones con otras aplicaciones**

* Google Drive para copias de seguridad
* Google calendar para control de dispositivos y programación
* Asistentes de voz (Amazon, Google, Apple, etc)
* Losant? Otras aplicaciones IoT en la nube

