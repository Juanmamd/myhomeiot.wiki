# My Home IOT

Es un proyecto para automatizar y gestionar tu hogar usando el software [HomeAssistant](https://www.home-assistant.io/).

Existen algunas premisas que vamos a cumplir durante todo el proyecto, te las presento antes de empezar a describir qué vamos a hacer realmente:
* No depende de la nube para funcionar. Pero sí puede tener paneles para visualizar datos o aplicaciones para recibir eventos.
* No depende de la WIFI para hacer su cometido fundamental. Es decir, los dispositivos deben tener su lógica interna básica para que puedan funcionar desconectados de la WIFI.
* Tecnologías abiertas, descartando protocolos y aplicaciones cerradas.
* Dispositivos económicos y heterogéneos, intentando construir nuestros propios dispositivos o cambiar el firmware de aquellos que son comerciales. 
* Siempre que sea posible, extraer todos los datos que pueda dar cada dispositivo, incluso agregando nuevos sensores para ampliar sus capacidades.
* Configurar toda la seguridad posible: tls, ssl, authenticación de usuarios, separación de redes (wifi específica para dispositivos), etc.
* Registro de logs y eventos y explotación de los mismos.



