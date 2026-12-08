# Introduccion
Una cosa que quiero hacer en este HomeLab es poder trabajar incluso cuando no estoy conectado a la red local, para ello quiero buscar una solucion que me permita desde mi portatil personal acceder a Proxmox y los distintos proyectos que estoy realizando. Para solucionar esta necesidad voy a insalar una VPN y asi poder conectardme de forma segura.<br>


## Detalles del proyecto
Para la VPN quiero usar **Tailscale** y lo voy a montar en un contenedor **LXC Debian 13**. La decision de montarlo en un contenedor se debe a que consume menos recursos que una VM, ya que comparte el mismo Kernel que el MiniPC donde se monta.<br>


## Esquema de red
| Equipo | Direccion IP |
|--------|--------------|
| Router | `192.168.1.1` |
| Proxmox | `192.168.1.10` |
| LXC Tailscale | `192.168.1.20` |
<br>


## Crear contenedor LXC
Para la creacion del contenedor LXC, lo primero que voy a hacer es descargar la plantilla de Debian 13. Para ello, voy a entrar en el almacenamineto local del servidor y voy a abrir `Plantillas de CT`, y despues seleccionar `Plantillas`. Tras eso se abre un menu donde busco `DEBIAN 13` y procedo a descargarla.<br>

![Descargar plantilla](./Imagenes/descarga_plantilla.png)<br>

Una vez descargada la plantilla, en la interfaz web de **Proxmox** seleccionamos `Crear CT` y rellenamos la plantilla con los siguientes datos:
1. **CT ID:** `120`
2. **Hostname:** `tailscale-router`
3. **Contrasenia:** La contyrasenia del usuario `root` del contenedor
4. **Contenedores sin privilegios:** Marcamos la casilla
5. **Nodo:** Selecciono `proxmox-server`

![Configuracion general de la plantilla](./Imagenes/conf_general_contenedor.png)<br>

Tras este paso, procedo a indicar el almacenamiento y la plantilla que usa:<br>

![Almacenamineto y plantilla del contenedor](./Imagenes/almacenamiento_y_plantilla_contenedor.png)<br>

Despues de indicar la plantilla, selecciono el tamanio del disco del contenedor, en este caso voy a asignar 8GB:<br>

![Dsico del contenedor](./Imagenes/disco_contenendor.png)<br>

Con todo lo anterior, ahora selecciono los recursos del contenedor. Voy a asignar 1 nucleo para la CPU y 1024 MB para la memoria del y 512 MB de Swap. Con esto busco que no tenga problemas con la memoria RAM, ya que 1 GB de RAM deberia ser suficiente pero que para casos de emergencia tenga la memoria **Swap** (memoria del disco donde almacenar datos fuera de la RAM).

![CPU del contenedor](./Imagenes/CPU_ontendor.png)<br>
![Mmemoria del contenedor](./Imagenes/memoria_contenedor.png)<br>

Ahora que ya tengo todos los recursos del contenedor voy a configurar la red. En este apartado indicaremos como nombre `eth0`, puente `vmbr0` (normalmente indica el puente conectado al LAN), IPv4 `Static` y `192.168.1.20/24`, de puerta de enlace `192.168.1.1`, y tambien dejo activado el firewall de Proxmox.<br>

![Configuracion de red del contenedor](./Imagenes/red_contenedor.png)<br>

Ahora que se ha creado el contenedor hay que hacer algun cambio antes de iniciarlo. [La documentacion de Tailscale](https://tailscale.com/docs/features/containers/lxc/lxc-unprivileged) indica que en los contenedores LCX, para que funcione taiscale es necesario **TUN** (una interfaz de red virtual que permite enviar y recibir paquetes IP como si fuera trafico de otra tarjeta de red). Para aniadir **TUN** mirar en la seccion de **problemas**.<br>

Una vez realizado todo lo anterior, enciendo el contenedor y compruebo la configuracion de red y el dispositivo TUN.<br>


## Instalar Tailscale
Antes de instalar nada, lo primero es actualizar todas las actualizaciones disponibles. Despues voy a instalar `curl` para poder descargar **Tailscale** desde su [repositorio oficial](http://tailscale.com/install.sh):<br>
```Bash
curl -fsSL https://tailscale.com/install.sh | sh
```
<br>

| Elemento | Funcion |
|----------|---------|
| `curl` | Descargar el contenido de una URL |
| `-f` | Hace que `curl` falle ante errores de **HTTP** |
| `-s` | Reduce los mensajes de la descarga |
| `-S` | Muestra los errores |
| `-L` | Sigue las redirecciones |
| `| sh` | Ejecuta el archivo descargado |
<br>

Tras la instalacion, configuramos el servicio para que se levante siempre que se reinicie Debian:<br>
```Bash
systemctl enable tailscaled
```
<br>

## Configurar Tailscale

### 1.- Activar el reenvio de paquetes
Lo primero que voy a hacer en la configuracion de Tailscale es activar IPv4 forwarding para que el contenedor pueda reenviar el trafico entre Tailscale y la LAN:<br>
```Bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf >/dev/null && sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```
<br>

| Elemento | Funcion |
|----------|---------|
| `echo` | Muestra en la salida del terminal |
| `|` | Envia la salida al siguiente comando |
| `tee` | Escribe en un archivo y si existe lo sobrescribe |
| `>/dev/null` | Descarta la salida de `tee` pero sin ocultar errores |
| `&&` | Si el comando anterior termino correctamente, ejecuta el siguiente |
| `sysctl -p` | Lee el archivo y lo aplica en el momento, tambien conserva el ajuste al caragarse en el arranque |
<br>

Compruebo que que este activo:<br>
```Bash
sysctl net.ipv4.ip_forward
```
<br>

![Comprobacion del renvio de paquetes](./Imagenes/reenvio_paquetes.png)<br>

### 2.- Conectar cuenta de Tailscale
Es necesario conectar la cuenta de Tailscale con el contenedor para registrarlo en la red privada de Tailscale y permitir que otros equipos autorizados lo encuentren. Al registrarlo, Tailscale le asigna claves criptograficas y una identidad. Para poder registrarlo hago en la consola:<br>
```Bash
tailscale up
```
<br>

Esto muestra una URL, la abro en el navegador e inicio sesion con la cuenta de Tailscale con la que voy a administrar la tailnet (red privada de Tailscale). Tras iniciar sesion conecta el equipo a la red.<br>

Antes de continuar con la configuracion, compruebo que el contenedor esta conectado con los siguientes comandos: `tailscale status` y `tailscale ip`.<br>

### 3.- Publicar red LAN
Para que los dispositivos autorizados puedan llegar a la red LAN hay que publicarla, para ello desde la consola del contenedor uso el comando:<br>
```Bash
tailscale set --advertise-routes=192.168.1.0/24
```
<br>

Para terminar, en la interfaz web de Tailscale, busco el equipo y abro la **configuracion de rutas** y apruebo la red.<br>

### 4.- Configuracion de permisos de usuarios
Para el acceso de la VPN, quiero que mi cuenta personal tenga acceso a Proxmox y los distintos proyectos que vaya realizando, ademas, quiero dar permisos de acceso a invitados para un proyecto futuro donde podran acceder a una pagina web. La forma en la que voy a configurar los permisos es:<br>

**4.1.- Crear grupos** donde voy a organizar a los usuarios. De momento, son solo dos grupos: `home-admin` y `web-access`, el primer grupo contendra a los usuarios que administren el HomeLab y tendran acceso a Proxmox y los distintos pryectos, y el segundo grupo contendra a los usuarios a los que les permita acceder para conectarse a la web de distintos proyectos.<br>

Para crear los grupos, tengo que acceder a la interfaz web de **Tailscale** y seleccionar **Access controls > Definitions > Groups > Create group**<br>

![Crear los grupos](./Imagenes/crear_grupos.png)<br>

**4.2.- Asignar permisos** a los dsitintos grupos. Para agregar reglas y otorgar permisos, hay que acceder a **Access controls > General access rules** y ahi se agregan las regas. La primera regla que voy a agregar es para el grupo `home-admin`, que tendra acceso amplio y podra acceder a todos los equipos de la red `192.168.1.0/24` y con todos los puertos y protocolos. Y la segunda regla que voy a agregar es para eel grupo `web-access`, que podra acceder al equipo `192.168.1.30` (un servidor web) con permisos para el puerto **443** y el protocolo **TCP** para usar **HTTPS**.<br>

![Agregar reglas](./Imagenes/cambiar_permisos.png)<br>

**4.3.- Deshabilitar acceso SSH** a traves de Tailscale para todos los usuarios, ya que los miembros del grupo `home-admin` podran acceder a la consolas de los distintos servidores a traves de Proxmox. Para ello, desde el contenedor `tailscale-router` compruebo el estado con:<br>
```Bash
tailscale debug prefs | grep -1 RunSSH
```
<br>

En mi caso esta deshabilitado (suele ser por defecto), pero si el resultado del comando es `RunSSH: true` se puede usar el comando `tailscale set -ssh=false` para deshabilitarlo.<br>

![Comprobacion del SSH deshabilitado](./Imagenes/ssh_deshabilitado.png)<br>


# Problemas

## 1.- CG-NAT
AL principio queria usar **OpenVPN**, pero el servicio no es compatible con CG-NAT. Tras comprobar si tenia CG-NAT y ver si y llamar a mi operadora a ver si podia tener una IP propia y llevarme la negativa he decidido cambiar la VPN.<br>

### Comprobaciones 
En mi red LAN, el router es propio y no es de una operadora, el router es un **TP-Link Archer NX200**. Lo primero que voy a hacer es comprobar si tengo **CG-NAT** (permite a un operador de internet compartir una misma direccion IPv4 publica entre varios clientes), para ello, accedo a la administracion del router y anoto la IP WAN. En este caso no son la misma IP, lo que indica que tengo CG-NAT y no voy a poder usar **OpenVPN**. Como alternativa voy a usar **Tailscale**, ya que es compatible con CG-NAT.<br>

## 2.- Agregar TUN al contenedor de Tailscale
Para que funcione sin problema Tailscale en un contenedor LXC es necesario agregar **TUN**, y la forma en la que se haria desde la interfaz grafica de Proxmox seria:
1. Seleccionar el contenedor y que este apagado.
2. Entrar en el apartado `Recursos`.
3. Seleccionar `Agregar` y `Dispositivo Passthrough`.
4. Se abre un menu y en `Device Path` escribo `/dev/net/tun`

En mi caso no puedo agregar el dispositivo, probablemente por falta de permisos del usuario de Proxmox.<br>

### Solucion
Para poder solucionar el error, me conecto al nodo de **Proxmox** y accedo con un usuario con permisos de root. En la terminal de **Proxmox** agrego TUN con el comando:<br>
```Bash
pct set 120 --dev0 /dev/net/tun
```
<br>

Y para comprobar si se ha realizado correctamente, uso:<br>
```Bash
pct config 120
```
<br>

En el ultimo comando nos aparece la configuracion del contenedor con el ID `120` y tiene que aparecer una linea similar a:<br>

![Configuracion contenedor con TUN](./Imagenes/TUN_contenedor.png)<br>