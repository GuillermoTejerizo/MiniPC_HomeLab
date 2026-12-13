# Introduccion
Siempre he querido tener la posibilidad de poder descargar cualquier archivo que almaceno desde cualquier lugar, pero no queria usar el metodo comun de usar **WinSCP** para transferir archivos desde un servidor. Ante esta situacion, se me ha ocurrido hacer una plataforma web desde la que descaragr los archivos.<br>

Otras de las cosas que quiero hacer, es poder aniadir distintas cuentas para cada persona y que pueda descargar los archivos que necesite y autorice. Esto es debido a que a parte de apuntes, documentos personales o proyectos, quiero tener guardados juegos. La parte a la que quiero que tengan acceso es a la de videojuegos y apuntes, las partes con informacion privada no tiene que ser accesible ni visible por esos usuarios.<br>

## Arquitectura
Como van a poder conectarse distintas personas (a parte de mi) desde distintos sitios, no solo los dispositivos de la red, es necesario plantear una arquitectura que de salida por Internet:<br>

![Topologia de red](./Imagenes/Topologia_red_PoryectoWeb.png)<br>

Para acceder a la Web se podra hacer desde la red local o desde fuera a traves de **Tailscale** (tailscale-router). Para poder acceder sin tener que poner la IP del servidor web, **web-archivos**, voy a usar el dominio **biblioteca.com**, el cual lo gestiona el servidor **dns-home**. Dentro de la pagina, pedira credenciales de acceso a traves de un sistema de login que comprobara la BBDD del servidor **bd-node**. Los archivos subidos se alamcenaran en un almacenamiento virtual en el disco del **HomLab**.<br>

**Informacion de los servidores:**<br>
| Nombre | IP | Sistema Operativo | Servicio |
|--------|----|-------------------|----------|
| **tailscale-router** | `192.168.1.20` | Debian 13 | Tailscale |
| **dns-node** | `192.168.1.50` | Debian 13 | Bind9 |
| **web-archivos** | `192.168.1.30` | AlmaLinux 9 | Apache y PHP |
| **bd-node** | `192.168.1.40` | AlmaLinux 9 | MySQL |
<br>

*La instalacion y configuracion de los servidores **tailscale-router** y **dns-node** se realiza fuera de este directorio, siendo concretos en lo0s directorios VPN y DNS. La instalacion y configuracion de los servidores **web-archivos** y **bd-node** estaran este directorio.