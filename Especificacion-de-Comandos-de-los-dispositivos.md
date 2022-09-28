# CARACTERISTICAS DE LA COMUNICACION

Los proyectos diseñados en este git se basan en una comunicacion json entre la aplicacion y el dispositivo apoyandonos en el protocolo mqtt, de manera que aplicacion y dispositivo se conectan a un broker intercambiando informacion a traves de él.

La comunicacion se realiza sin establecimiento de sesion. Cada dispositivo se conecta al broker por un canal de suscripcion y envia la informacion a traves del correpondiente canal de publicación.