# Introduccion
Quiero instalar y configurar DNS en un servidor para que resuelva el nombre de la pagina web de un proyecto y los nombres de los distintos servidores. Quiero que resuleva los nombres de los servidores para no tener que escribir la IP al conectarme por SSH.<br>

Este servidor estara en un contenedor LXC con **Debian 13** y usara el servicio de **Bind9**.<br>

## Creacion del servidor
Para este servidor creare un contenedor LXC 