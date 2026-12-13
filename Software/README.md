# Introduccion
He adquirido un miniPC con el que quiero probar a hacer distintos laboratorios. La idea de este Home Lab es probar distintos SO y distribuciones de Linux y Windows, ademas de probar a instalar y configurar distintos servicios. Alguno de ellos quiero implementarlos en mi dia a dia.<br>

## Especificaciones del hardware
Los componentes de este MiniPC son:
1. Procesador: Intel N100 - Cuenta con 4 nucleos y 4 nucleos, tiene una frecuencia maxima de 3,40 GHz.
2. RAM: 16 GB DDR4.
3. Almacenamiento: Cuenta con SSD de 512 GB.
4. Conexiones: Ethernet (2 x RJ45), 2 x USB 3.1, 2 x USB 2.0, HDMI 2.1, DP 1.4 y USB-C.

## Software
El MiniPC cuenta con WIndows 11 instalado de fabrica, pero debido a la funcion que quiero darle voy a instalar **Proxmox** para virtualizar distintas maquinas virtuales y aplicar distintas funciones a cada una.<br>

### Instalacion
Para la instalacion de Proxmox, descargo **Proxmox VE ISO Installer** de la [web oficial](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso).<br>

Tambien voy a necesitar usar **Rufus**, quiero hacer que un pendrive sirva como arranque de un SO, para ello lo voy a descargar de su [web oficial](https://rufus.ie/es/).<br>

Para hacer que el pendrive seuna memoria de arranque de un SO, ejecutamos **Rufus** con el pendrive conectado al ordenador, y en la aplicacion seleccionamos la unidad de almacenamiento (pendrive) y la ISO descargada de **Proxmox**. Cuando aparece **PREPARADO** en el **Estado** se puede empezar.<br>

![Rufus](./Imagenes/rufus.png)<br>

**Nota:** Cuando se usa Rufus para hacer un pendrive como una memoria de arranque, borra todo el contenido almacenado.<br>

Apago en MiniPC y conecto el USB. Al encenderlo presiono **F7** para acceder a la BIOS y seleccionar el USB de arranque. Aparece un menu donde seleccionar el arranque, y selecciono la opcion **UEFI: SMI USB DISK 1100, Partition 2** (la memoria USB).<br>

![UEFI](./Imagenes/UEFI.jpg)<br>

Al seleccionar el USB aparece la interfaz **Proxmox**, ahi selecciono la opcion **Install Proxmox VE (Graphical)**<br>

![Instalador de Proxmox](./Imagenes/proxmox.jpg)<br>

Tras eso, acepto la licencia, selecciono el SSD de 512 GB de destino, establezco el pais (Spain), la zona horariam el teclado, y la contrasenia de root y correo.<br>

Por ultimo, configuro la interfaz de red. La **red domestica** esta en el rango **192.168.1.0/24** y el router es **192.168.1.1**. Para la interfaz de red he asignado:

| Parametro | Dato/info | Funcion |
|-----------|-----------|---------|
| Hostname | `proxmox-server.home.arpa` | La parte `proxmox-server` indica el **hostname** de Proxmox, y `.home.arpa` que indica el nombre de dominio |
| IP Address | `192.168.1.10` | La direccion IP del servidor Proxmox |
| Gateway | `192.168.1.1` | Direccion IP de la puerta de enlace, el router |
| DNS Server | `192.168.1.1` | Direccion IP del servidor DNS, el router |
<br>

**Nota:**<br>
```
El nombre de dominio 'homre.arpa' es un dominio reservado oficialmente para redes domsticas en el estandar RFC 8375, publicado por el IETF. Su finalidad es permitir nombres internos en la red domestica sin necesidad de registrar un dominio en Internet, lo que evita que entren en confilcto con los dominios publicos.

Otras alternativas que valore son: un dominio propio,; '.lan' he visto que es una opcion bastante utilizada por la gente, pero no esta reservado oficialmente y prefiero evitar algun problema en el futuro; y '.local', pero puede entrar en confilto con mDNS.

mDNS es un protocolo multicast, permite que un equipo encuentre dispositivos en la red local sin necesidad de tener un servidor DNS configurado. Puede dar conflicto si el DNS esta configurado como '.local' porque algunos sistemas operativos pueden perguntar al mDNS en lugar del DNS. 
Como dato curioso del mDNS, esta definido en el estandar RFC 6762, y en lugar de usar el puerto 53, como DNS, usa el puerto 5353.
```
<br>

Con todo ya instalado puedo acceder desde mi equipo personal al servidor desde un buscador, simplemente poniedo en la URL la direccion y el puerto: `https://192.168.1.10:8006`.<br>

![Acceso a Proxmox](./Imagenes/interfaz_proxmox.png)<br>

### Configuracion
Debido a que para acceder por el buscador tengo que usar el usuario `root`, y es un fallo de seguridad, voy a deshabilitar el usuario `root` y crear un usuario personal con el que trabajar y administrar. Para llevar esto a cabo voy a deshabilitar la conexion por **SSH** de `root`, ademas voy a crear dos usuarios: `adminlinux` es un usuario Linux con capacidad de elevar privilegios mediante **sudo** y pensado en administrar el SO y usar SSH; `operador@pve` es un usuario de Proxmox (sin cuenta Linux) que servira para encender, apagar, reiniciar y acceder a las consolas de la VM autorizadas, pero no podra crearlas o eliminarlas.<br>

**Dato:**<br>
```
A la hora de acceder por el navegador a Proxmox, hay una seccion llamada 'Realm'. Dentro de esta seccion podemos escoger varias opciones: 'Linux PAM standard authentication', sirve para hacer login con usuarios del propio Linux (equivalente a usuario@pam); 'Proxmox VE authentication server', sirve para hacer login con usuarios de Proxmox (equivalente a usuario@pve) y no son usuarios que existan en Linux.

Otro dato curioso es que Proxmox VE funciona sobre Debian, siendo este el Linux base del servicio de Proxmox.
```
<br>

#### Usuario adminlinux
Desde el servidor fisico voy crear el usuario:<br>
```bash
adduser adminlinux
```
<br>

Para asegurar si esta sudo instalado de base uso:<br>
```bash
which  sudo
```
<br>

Al no devolver ninguna ruta, me indica que no esta instalado. Procedo a instalarlo:<br>
```bash
apt update
apt install sudo
```
<br>

Tras instalar sudo, agrego el usuario `adminlinux` en el grupo `sudo` para darle privilegios:<br>
```bash
usermod -aG sudo adminlinux
```
<br>

Ahora puedo hacer login con **adminlinux**, pero no tengo permisos de administrador. Esto evita que pueda crear VM o realizar cualquier cosa en la interfaz web (*Aunque el usuario pertenezca al grupo sudo en linux no le da permisos de administrador en Proxmox*). Para que el usuario tenga permisos, con **root** se los asignos en **Centro de datos > permisos > Agregar**, y en la ventana que se despliega indico la ruta, el usuario y el rol ademas de indicar que se propagan los permisos:<br>

![Permisos del usuario adminlinux](./Imagenes/permisos_adminlinux.png)<br>


#### Usuario operador@pve
Este usuario voy a crearlo desde el navegador. Para ello se realiza desde **Centro de datos > Permisos > Usuarios > Agregar**, aqui indico el nombre, el dominio (*Proxmox VE*) e indico que que este activo:<br>

![Crear usuario operador](./Imagenes/crear_operador.png)<br>

Para dar los permisos que quiero al usuario tengo que crear un rol personalizado para despues asignarlo de la misma forma que hice antes, para poder crearlo hay que ir a **Centro de datos > Permisos > Roles > Crear**. El rol lo voy a llamar `VMOperador` e indicaremos los siguientes privilegios:<br>

| Permiso | Funcion |
|---------|---------|
| `VM.Audit` | Permite consultar la configuracion y el estado de las VM |
| `VM.PowerMgmt` | Permite gestionar el encendido, apagado, parada y reinicio de las VM |
| `VM.Console` | Permite acceder a la consola de las VM |
<br>

![Crear rol VMOperador](./Imagenes/rol_VMOperador.png)<br>



## Problemas
### apt update
A la hora de realizar un `apt update` me salio el siguiente error:<br>

![Error apt update](./Imagenes/apt_update.png)<br>

Este error indica que el servidor de **Proxmox** rechaza la peticion porque no tengo error para acceder a esos repositorios. Esto se debe a que esos repositorios son **Enterprise** y es necesario tener un suscripcion valida. En mi caso tengo que acceder a los repositorios **No-Subscription**, asi ya podemos tener actualizado Proxmox. Para solucionar el problema tengo que deshabilitar el repositorio **Enterprise de Ceph** y habilitar el repositorio **No-Subscription**.<br>

En `/etc/apt/sources.list.d` hay tres archivos;<br>

```
ceph.sources
debian.sources
pve-enterprise.sources
```
<br>

Lo primero es hacer una copia de seguridad:<br>

```bash
mkdir -p /root/backup-repositorios
cp -a /etc/apt/sources.list.d/. /root/backup-repositorios
```
<br>

Con la copia de seguridad ya realizada, voy a proceder a deshabilitar **Enterprise**. Para ello modifico el archivo `/etc/apt/sources.list.d/pve-enterprise.sources`, agrego `Enable: no`. Tambien modifico el archivo `/etc/apt/source.list.d/ceph.sources` y agrego al final `Enable: no`.<br>

Ahora activo el repositorio **No-Subscription**, y para ello creo el archivo `/etc/apt/sources.list.d/proxmox.sources` y agrego:<br>

```
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```
<br>

Al volver intentar `apt update` ya no aparecen los errores y podemos usar `apt upgrade` para actualizar.