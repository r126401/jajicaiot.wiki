# CARACTERÍSTICAS DE LA COMUNICACIÓN

Los proyectos diseñados en este git se basan en una comunicación json entre la aplicación y el dispositivo apoyándonos en el protocolo mqtt, de manera que aplicación y dispositivo se conectan a un broker intercambiando información a través de él.

La comunicación se realiza sin establecimiento de sesión. Cada dispositivo se conecta al broker por un canal de suscripción y envía la información a través del correspondiente canal de publicación.

## Tipos de eventos de comunicación

### 1. Comándos. Los dispositivos son capaces de recibir un set de comandos orientados a la petición de informacion al dispositivo.
### 2. Mensajes espontaneos. Son mensajes enviados por los dispositivos para reportar la informacion específica o alarmado por anomalias de funcionamiento detectados en el propio dispositivo.


## Formato de los mensajes.

### Formato de la cabecera.

Todos los mensajes tienen una cabecera común que reconocerá el dispositivo y que devolverá en la respuesta enviada a un comando. Igualmente, enviará dicha cabecera en los mensajes espontáneos que envíe.

La información mas relevante de la cabecera es la siguiente:

`{
  "comando": {
    "token": "bc3d1040-8611-4b7a-a7c9-12206669a51c",
    "date": "28/09/2022 10:53:43",
    "dlgComando": 51,
    "nombreComando": "ESTADO"
  }
}`





