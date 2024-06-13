# FASE DE IMPLANTACIÓN

En esta fase, desplegaremos el proyecto, instalando y configurando todos los componentes necesarios. A continuación tenemos los 3 manuales, el de instalación, usuario y administrador.

## Manual de instalación

Configuración de la máquina desde Oracle VM VirtualBox Manager: 

**Requisitos de Hardware**
- CPU: 2 núcleos
- RAM: 4 GB
- Almacenamiento: 100 GB SSD (Variable según las necesidades de la oficina)

**Requisitos de Software**
- Sistema Operativo: Ubuntu 20.04 LTS
- JXplorer

### Configuración inicial


**1. Crear nueva máquina virtual en VirtualBox:**

![crear-maquina](/doc/img/crear-maquina.png)

Utilizaremos una imagen Ubuntu Server (Ubuntu 24.04 LTS), que previamente se ha descargado en la [página oficial](https://ubuntu.com/download/server) .

**2. Asignar memoria RAM y CPU**

Con las características que se pueden ver en la imagen serían suficientes (2 núcleos y 4 GB de RAM).

![Hardware-RAM-CPU-1](/doc/img/Hardware-RAM-CPU-1.png)

**3. Configuración de almacenamiento:**

Seleccionar el tamaño del disco duro (puede variar según las necesidades de cada oficina). 

**4. Acceso a internet:**

Configuaramos la máquina con un adapatador que nos proporcione acceso a internet para instalar los paquetes necesarios tras la instalación del sistema operativo.

**5. Instalación del sistema operativo:**

Seleccionar idioma, disco de instalación y crear un usuario como se muestra en la imagen:

![instalación-usuario](/doc/img/instalación-usuario.png)

**6. Instalación de OpenSSH:**

Durante la instalación, se ofrece la posibilidad de activar la instalación de OpenSSH para permitir el acceso remoto mediante SSH. Lo utilizaremos ya sea desde Windows mediante PuTTY o desde Linux mediante el terminal o mediante el software Remmina.

![OpenSSH-instalación](/doc/img/OpenSSH-instalación.png)

**7. Finalizar instalación:**

Continuamos con la instalación hasta completarla. 

![instalación-server](/doc/img/instalación-server.png)

El sistema descargará los paquetes necesarios y se reiniciará para completar la instalación.

![fin-instalación](/doc/img/fin-instalación.png)

**8. Iniciar sesión:**

Una vez reiniciado, podremos iniciar sesión y dar comienzo con las instalaciones. 

![server-inicio-sesión](/doc/img/server-inicio-sesión.png)

### Conexión Mediante SSH

En este punto ya podemos conectarnos por SSH, en mi caso lo haré con Remmina, ya que estoy utilizando Linux.

**1. Obtener la IP del servidor:**

Nos conectamos indicando la IP del servidor que obtendremos con el siguiente comando:

`$ ip addres`

![ip_addres](/doc/img/ip_addres.png)

**2. Conectarse con Remmina:**

Introducimos la IP obtenida en Remmina para conectar.

![Remmina](/doc/img/Remmina.png)

**3. Interfaz de Remmina:**

Remmina es un cliente de escritorio remoto de código abierto para Linux. Soporta protocolos como RDP, VNC y SSH, permitiendo conectarse fácilmente a ordenadores remotos. Su interfaz es intuitiva y facilita la gestión de múltiples conexiones. Es ideal para administradores de sistemas y soporte técnico remoto.

![remmina-conexión](/doc/img/remmina-conexión.png)

### Actualización de Repositorios

Antes de realizar cualquier tipo de instalación debemos actualizar los repositorios, lo haremos con los siguientes comandos: 

`$ sudo apt update`

![apt-update](/doc/img/apt-update.png)

`$ sudo apt upgrade`

![apt-upgrade](/doc/img/apt-upgrade.png)


Completados estos pasos, comenzaremos con la instalación.

### Instalación de Docker

**1. Establecer el repositorio apt de Docker:**

- Agregamos la clave GPG oficial de Docker: 

  `$  sudo apt-get install ca-certificates curl`

  `$ sudo install -m 0755 -d /etc/apt/keyrings`

  `$ sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc`

  `$ sudo chmod a+r /etc/apt/keyrings/docker.asc`

  ![clave-GPG-docker](/doc/img/clave-GPG-docker.png)


- Agregamos el repositorio a las fuentes de apt: 

  `
$ echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
`

  `$ sudo apt-get update`


  ![agregamos-repositorio](/doc/img/agregamos-repositorio.png)


- Instalar los paquetes de Docker: 


  `$ sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`


  ![paquetes-docker](/doc/img/paquetes-docker.png)


  Aquí ya se termina la instalación de docker, para una mayor comodidad y evitar utilizar la instrucción “sudo” cada vez que queremos ejecutar un comando de docker, tenemos la posibilidad de añadir al usuario al grupo docker. 

**2. Configurar Docker para evitar uso de 'sudo':**


- Añadir usuario al grupo docker:

  `$ sudo usermod -aG docker ${USER}`

- Para que esto se aplique debemos de cerrar sesión y volver a iniciarla o ejecutar el siguiente comando: 

  `$ su - ${USER}`

  ![sudo-docker](/doc/img/sudo-docker.png)

### Configuración de ownCloud con Docker Compose

En este apartado se muestra cómo configurar ownCloud utilizando Docker Compose. El cual permite desplegar y gestionar nuestra instancia de ownCloud de manera eficiente.

**1. Instalar Docker Compose (Requisito previo):**

Antes de comenzar con la creación del archivo debemos tener instalado el paquete docker-compose

`$ sudo apt-get install docker-compose`

![install-docker-compose](/doc/img/install-docker-compose.png)

**2. Crear la carpeta del proyecto**

Crearemos una carpeta donde tendremos el docker-compose.yml de ownCloud: 

`$ mkdir owncloud`

`$ cd owncloud`


**3. Crear el archivo ‘docker-compose.yaml’**

Este definirá los servicios necesarios para ejecutar ownCloud.

`$ nano docker-compose.yml`

![docker-compose-owncloud](/doc/img/docker-compose-owncloud.png)

**Descripción del archivo:**

- Configura y despliega los servicios Docker necesarios para ejecutar ownCloud junto con una base de datos MariaDB.

- Utiliza la versión 3 del formato de Docker Compose y define dos volúmenes locales: “file” donde se almacenan los datos de ownCloud y “mysql” para los datos de la base de datos MariaDB.


- El servicio owncloud se configura con la imagen docker apropiada, asignándole un nombre al contenedor y se reinicia automáticamente en caso de fallo, siempre que se reinicie o apague el servidor, mapea el puerto interno 8080 al puerto del host, y depende del servicio mariadb. Además incluye variables de entorno para la configuración y un chequeo de salud. 


- El servicio mariadb también se configura con su respectiva imagen Docker, su nombre de contenedor, políticas de reinicio para que siempre que se reinicie o apague el servidor el servicio se inicie de nuevo, variables de entorno para las credenciales, comandos adicionales de configuración y un chequeo de salud. 


En resumen, este archivo asegura un despliegue eficiente y fiable de ownCloud con su base de datos mariadb.


**4. Crear el archivo .env**

Crearemos un archivo .env en la misma carpeta que se encuentra el archivo docker-compose.yaml:

`$ nano .env`

Este archivo contendrá las siguientes variables de entorno, versiones y credenciales necesarias para configurar los servicios de ownCloud y MariaDB: 

![nano-env](/doc/img/nano-env.png)

**5. Desplegar los servicios**

Una vez tenemos el archivo docker-compose.yml y el archivo .env configurados y estamos situados en el directorio en que estes se encuentran, podemos desplegar los servicios utilizando el siguiente comando:

`$ docker-compose up -d `

![compose-owncloud](/doc/img/compose-owncloud.png)


Este comando iniciará los contenedores en segundo plano, descargando las imágenes necesarias y configurando los servicios de acuerdo con los archivos definidos. Como se aprecia en la imagen, tenemos 2 containers corriendo, el de owncloud y el de mariadb.

### Configuración de LDAP con Docker Compose

En esta fase configuraremos el servicio LDAP utilizando Docker Compose, lo cual permite desplegar y gestionar esta instancia con mayor facilidad y eficiencia.


**1. Crear la carpeta del proyecto**

Crearemos la carpeta en el directorio /home/oscar, donde también se encuentra el otro fichero de ownCloud. 


`$ mkdir ldap`

`$ cd ldap`

**2. Crear el archivo ‘docker-compose.yaml’**

En este archivo definiremos los servicios necesarios para ejecutar LDAP.

`$ nano docker-compose.yml`

![docker-compose-ldap](/doc/img/docker-compose-ldap.png)

**Descripción del archivo:**

- Este archivo configura y despliega el servicio Docker necesario para ejecutar un servidor LDAP. En el archivo podemos ver que el servicio openldap se configura con la imagen Docker de bitnami/openldap:2. 

- Se asignan los puertos 1389 y 1636 del contenedor a los mismos puertos del host, permitiendo el acceso al servicio LDAP. 

- Las variables de entorno configuran el nombre de usuario y la contraseña del administrador, así como algunos de los usuarios finales y sus contraseñas. 

- Este archivo asegura que los datos de LDAP se almacenan de manera persistente en el volumen openldap_data. 


**3. Desplegar los servicios**

Una vez tenemos configurado el docker-compose.yml, podemos desplegar los servicios utilizados con el siguiente comando dentro del directorio donde se encuentra el archivo docker-compose.yaml. 


`$ docker-compose up -d`

El comando iniciará los contenedores en segundo plano, descargando la imagen necesaria y configurando el servicio LDAP de acuerdo con el archivo definido. 

![compose-openldap](/doc/img/compose-openldap.png)

### Instalación y Configuración de un Servidor DNS con BIND

Configuraremos el servidor DNS utilizando BIND en el servidor Linux para asegurar que los clientes puedan resolver nombres de dominio a través de este servidor.

**1. Actualización del Sistema e Instalación de BIND**

Actualiza la lista de paquetes e instala BIND en tu servidor.

`$ sudo apt update`

`$ sudo apt install bind9`

![bind-instalado](/doc/img/bind-instalado.png)

**2. Configuración de BIND - Editar el archivo "named.conf.local"**

`$ cd /etc/bind`

`$ sudo nano named.conf.local`

![named.conf.local](/doc/img/named.conf.local.png)

Este archivo define la configuración específica para zonas locales. En este caso, define la zona "empresa.local" y especifica que este servidor es el maestro (type master) y proporciona la ubicación del archivo de zona.

**3. Crear el archivo de zona**

Crea el directorio para las zonas si no existe y luego crea y edita el archivo de zona para "empresa.local".

`$ sudo nano zones.empresa.local`

![zones.empresa.local](/doc/img/zones.empresa.local.png)

Este archivo define los registros DNS específicos para la zona "empresa.local". Incluye el registro SOA, que es crucial para la zona, y define registros A (dirección) para el dominio raíz, el servidor de nombres y un subdominio llamado "owncloud".

**Opcionalmente** configuraremos el archivo named.conf.options. (Nosotros no contamos con salida a internet, por lo que no va a cambiar nada del funcionamiento)

Configuramos los forwarders, ya que cuando un servidor DNS configurado con forwarders recibe una consulta para la que no tiene una respuesta en su propia base de datos (o cache), reenviará esa consulta a uno o más servidores DNS externos especificados como forwarders. En la siguiente imagen se puede ver como indicamos los DNS de google. 

`$ sudo nano named.conf.options `

![named.conf.options](/doc/img/named.conf.options.png)


**4. Reiniciar y Verificar BIND**

Reiniciamos el servicio de BIND para aplicar los cambios y verificar su estado.

`$ sudo systemctl restart bind9`

`$ sudo systemctl status bind9`

![systemctl-bind9](/doc/img/systemctl-bind9.png)

### Configuración del cliente

Para que los clientes utilicen el servidor DNS configurado, siguiendo los siguientes pasos en cada cliente:

**1. Detener y Deshabilitar systemd-resolved**

Esto lo realizamos con el objetivo de evitar conflictos que pueden darse con este servicio.

Detener y deshabilitar el servicio systemd-resolved.

`$ sudo systemctl stop systemd-resolved`

`$ sudo systemctl disable systemd-resolved`

![stop-disabled-resolved](/doc/img/stop-disabled-resolved.png)

**2.Eliminar y Configurar "resolv.conf"**

Elimina el archivo resolv.conf y crea uno nuevo con la dirección del servidor DNS. Esto se hace para evitar problemas por los enlaces simbólicos.

`$ sudo rm /etc/resolv.conf`

`$ sudo nano /etc/resolv.conf`

![eliminar-configurar-resolv](/doc/img/eliminar-configurar-resolv.png)

El archivo "resolv.conf" especifica los servidores DNS que el sistema debe utilizar para la resolución de nombres de dominio. En este caso, se configura para utilizar el servidor DNS configurado previamente.

**3. Configurar NetworkManager**

Editar el archivo de configuración de NetworkManager para que no gestione la configuración de DNS.

`$ sudo nano /etc/NetworkManager/NetworkManager.conf`

Añadir o modificar la sección [main] para que quede así:

![networkmanager](/doc/img/networkmanager.png)

Esta configuración asegura que NetworkManager no sobrescriba el archivo resolv.conf y permita que se utilice la configuración DNS manualmente especificada.

**4. Reiniciar NetworkManager y Verificar systemd-resolved**

`$ sudo systemctl restart NetworkManager`

`$ sudo systemctl status systemd-resolved`

![Network-manager-status](/doc/img/Network-manager-status.png)

De esta forma verificamos el correcto funcionamiento: 

![comprobacion-dig](/doc/img/comprobacion-dig.png)


### Asignación de IP estática

**1. Configuración de red en VirtualBox:**

Configuraremos nuestra máquina con la siguiente configuración de red: 

![host-only-adapter-network](/doc/img/host-only-adapter-network.png)

De esta forma estamos creando una especie de red local privada (nubre privada), donde las máquinas pueden comunicarse entre sí y con el host, pero están aisladas del resto de la red y de internet.

**2. Configurar IP estática:**

- Editar archivo “00-installer-config.yaml”.

  `$ sudo nano /etc/netplan/00-installer-config.yaml`

  El resultado será similar al de la imagen, donde indicamos la ip que le queremos asignar a nuestro server, junto a la puerta de enlace y, desactivamos el DHCP: 

  ![netplan-ip-static](/doc/img/netplan-ip-static.png)

- Aplicar configuración: 
  
  Guardaremos el archivo y introduciremos el siguiente comando para aplicar la configuración:

  `$ sudo netplan apply`

  Si al ejecutar este comando no nos imprime por pantalla ningún error, ya tendríamos la configuración aplicada.

- Comprobar configuración:

`$ ip address`

![ip-address-2](/doc/img/ip-address-2.png)


### Integración de ownCloud con LDAP

Gracias a la facilidad que nos ofrece la interfaz de ownCloud, podemos integrar LDAP de una forma sencilla para poder realizar la gestión de los usuarios.

**1. Iniciar sesión en ownCloud:**

Iniciaremos sesión con el usuario “admin” en una de nuestras máquinas clientes, previamente configurada para poder conectarse al servidor de ownCloud. 

![integración-admin-inicio](/doc/img/integración-admin-inicio.png)

Introduciendo las credenciales como se ve en la captura, accederemos a ownCloud como administradores.

**2. Habilitación de la app LDAP Integration**

- Accedera la ventana Settings > Apps

  ![integración-settings-0](/doc/img/integración-settings-0.png)

  ![integración-settings-1](/doc/img/integración-settings-1.png)


  En la parte superior se puede observar un botón “Show disabled apps”, lo pulsamos para empezar a buscar hasta encontrar la app “LDAP Integration”,haremos click en el botón Enable, para habilitarla.

  ![integración-settings-2](/doc/img/integración-settings-2.png)


- Refrescamos la página y ya podremos ver un nuevo apartado en los Settings, “User Authentication”.


  ![integración-settings-3](/doc/img/integración-settings-3.png)


**3. Configuración de la app LDAP Integration**

- Accedemos al apartado “User Authentication”, veremos un formulario donde introduciremos la información de nuestro server.

- Introducir IP del servidor y puerto configurado en docker-compose.yaml de openldap.


- Introducimos tanto el User DN del administrador y su contraseña.

- Tenemos la opción de escribir manualmente el dominio raíz de la base de datos de LDAP o directamente detectarlo automáticamente con el botón “Detect Base DN”.

![user-authenticatión-01](/doc/img/user-authenticatión-01.png)

- Haremos click en el botón de la zona inferior, “Continue”, nos llevará al siguiente apartado, “Users”, el cual dejaremos por defecto. 

- En la siguiente pestaña “Login Attributes”, habilitaremos el Login mediante email, pulsando en el botón “LDAP / AD Email Address:”, 

  ![user-authenticatión-02](/doc/img/user-authenticatión-02.png)

- Configuración “Advanced” (opciones avanzadas).

  - Activar configuración, marcando la casilla “Configuration Active”

  - Aumentaremos el tiempo de Network Timeout a 60 para evitar Timeouts generados por ralentización de la red.

  - Cambiaremos en el apartado Directory Settings el User Display Name Field por displayname.

    ![user-authenticatión-02](/doc/img/user-authenticatión-02.png)


  - En el apartado “Base User Tree”, agregaremos el árbol de usuarios: “ou=users,dc=empresa,dc=local”. Y haremos lo mismo para el árbol de grupos: “dc=empresa,dc=local”

  - Agregaremos “mail” en el campo de correo.
Por último comprobaremos la validez de la configuración, haciendo click en Test Configuration.


    ![user-authenticatión-03](/doc/img/user-authenticatión-03.png)


    ![user-authenticatión-04](/doc/img/user-authenticatión-04.png)


- En el apartado “Expert”, añadiremos el atributo UUID para los usuarios: “entryuuid”, y comprobaremos la configuración, si los pasos se han realizado correctamente, en este punto ya tendríamos finalizada la configuración.


### Configuración de copias de seguridad

**Introducción**

Utilizamos un script de Bash diseñado para realizar copias de seguridad de los volúmenes de Docker utilizados por los contenedores de ownCloud y LDAP. La copia de seguridad incluye los datos almacenados en los volúmenes de Docker y un volcado de la base de datos MySQL.

**Pasos para la configuración y ejecución de copias de seguridad**

**1. Crear el directorio de copias de seguridad:**

Asegúrate de que el directorio donde se almacenarán las copias de seguridad existe. Si no, créalo:

`$ mkdir -p /home/oscar/backups`

**2. Configurar el script de copia de seguridad:**

Crea un archivo de script con el siguiente contenido y guárdalo.

`$ nano backup_script.sh`

![seguridad-script](/doc/img/seguridad-script.png)

**3. Asignar permisos de ejecución al script:**

`$ chmod +x backup_script.sh`

**4. Programar la ejecución del script:**

Para programar la ejecución automática del script, utilizamos cron. Abre el archivo crontab con sudo (para los comandos de docker si fuera necesario) para editar:

`$ sudo crontab -e`

Añade la siguiente línea para que el script se ejecute los sabados a las 2 de la mañana:

`0 2 * * 6 /bin/bash /home/oscar/backup_script.sh`

![crontab](/doc/img/crontab.png)

**Funcionamiento del script**

**1. Definición de variables:**

- BACKUP_DIR: Define el directorio donde se almacenarán las copias de seguridad.

- DATE: Obtiene la fecha actual en formato YYYY-MM-DD, para usarla en los nombres de los archivos de respaldo.

**2. Detener los contenedores:**

- 'docker stop owncloud_server ldap_openldap_1 owncloud_mariadb': 

  Detiene los contenedores de Docker owncloud_server, ldap_openldap_1 y owncloud_mariadb para asegurar la consistencia de los datos durante la copia de seguridad.

**3. Crear copias de seguridad de los volúmenes:**

- 'tar -czf "$BACKUP_DIR/ldap_backup_$DATE.tar.gz" -C /var/lib/docker/volumes/ldap_openldap_data/ .':

   Crea un archivo comprimido (tar.gz) del volumen de datos de LDAP y lo guarda en el directorio de copias de seguridad.
   Y lo mismo ocurre para el volumen de archivos y del servidor de ownCloud.

**4. Crear copia de seguridad de la base de datos MySQL:**

- 'docker exec owncloud_mariadb /usr/bin/mysqldump -u root --password=owncloud owncloud > "$BACKUP_DIR/owncloud_mysql_backup_$DATE.sql" ':

  Realiza un volcado de la base de datos owncloud y guarda el archivo resultante en el directorio de copias de seguridad.

**5. Reanudar los contenedores:**

- ' docker start owncloud_server ldap_openldap_1 owncloud_mariadb ': 

  Reinicia los contenedores detenidos para que los servicios vuelvan a estar operativos.

Cuando se realiza la copia obtendremos estes archivos: 

![copia-realizada](/doc/img/copia-realizada.png)

En el caso de querer **restaurar las copias** de seguridad si se produjese algún fallo utilizariamos los siguientes comandos: 

**1. Detener los contenedores:**

  `$ docker stop owncloud_server ldap_openldap_1 owncloud_mariadb`


**2. Restaurar los volúmenes desde los archivos de copia de seguridad**

- LDAP:

  `$ tar -xzf /home/oscar/backups/ldap_backup_YYYY-MM-DD.tar.gz -C /var/lib/docker/volumes/ldap_openldap_data/_data/`

- ownCloud Files:

  `$ tar -xzf /home/oscar/backups/owncloud_files_backup_YYYY-MM-DD.tar.gz -C /var/lib/docker/volumes/owncloud_files/_data/`

- ownCloud Server:

  `$ tar -xzf /home/oscar/backups/owncloud_server_backup_YYYY-MM-DD.tar.gz -C /var/lib/docker/volumes/owncloud_server/_data/`

Nota! Debemos cambiar la fecha por la correspondiente a esa copia de seguridad.

**4. Restaurar Base de Datos:**

  Iniciar contenedor: 

  `$ docker start owncloud_mariadb`

  Restauración Base de Datos: 

  `$ cat /home/oscar/backups/owncloud_mysql_backup_YYYY-MM-DD.sql | docker exec -i owncloud_mariadb /usr/bin/mysql -u root --password=owncloud owncloud`

**5. Reiniciar contenedores:**

`$ docker start owncloud_server ldap_openldap_1 owncloud_mariadb`



## Manual de Usuario para ownCloud

### Introducción

Este manual está diseñado para ayudar a los usuarios a familiarizarse con ownCloud, un sistema de almacenamiento y sincronización de archivos en la nube. Aquí aprenderás a realizar tareas básicas como subir y compartir archivos, colaborar con otros usuarios y configurar la seguridad de tus datos.

### Acceso a ownCloud 

Abriremos el navegador y introducimos la URL de ownCloud: 

`owncloud.empresa.local`

![owncloud.empresa.local](/doc/img/owncloud.empresa.local.png)

**Inicio de sesión**

Iniciamos sesión con nuestras credenciales de usuario:

![owncloud-inicio-user1](/doc/img/owncloud-inicio-user1.png)

Cuando un usuario inicia sesión por primera vez, verá esta ventana emergente. Nos indica que también existe la opción de instalar la aplicación, para distintos dispositivos.

![owncloud-ventana-app](/doc/img/owncloud-ventana-app.png)

### Subir archivos

Tras cerrar la ventana que aparece al iniciar sesión por primera vez, nos encontramos con el entorno principal de ownCloud.

![entorno-principal-owncloud](/doc/img/entorno-principal-owncloud.png)

1. Accede al directorio donde deseas subir tu archivo

2. Haz click en el botón “Upload” (Subir)

![upload-file](/doc/img/upload-file.png)

3. Selecciona el archivo desde tu ordenador y confirma la subida

![upload-seleccion](/doc/img/upload-seleccion.png)

4. Haz click en el botón “Abrir”, el archivo ya quedaría subido

![archivo-subido](/doc/img/archivo-subido.png)

### Descargar Archivos

1. Haz click en los tres puntos del archivo deseado

![download-archivo](/doc/img/download-archivo.png)

2. En el desplegable seleccionamos la opción “Download”

![download-archivo-2](/doc/img/download-archivo-2.png)

Como se aprecia en la imagen, ya tendríamos el archivo descargado.


### Crear Carpetas

1. Navegamos hasta el directorio donde deseamos crear nuestra carpeta

2. Haz click en el icono “+”

![new-file](/doc/img/new-file.png)

3. En el menú desplegable seleccionamos “Folder”, y introducimos un nombre

![new-folder-crear](/doc/img/new-folder-crear.png)

4. Haremos click en “Create”, ya estaría creada

![new-folder-creada](/doc/img/new-folder-creada.png)


### Eliminar archivos/carpetas

1. Haremos click en los tres puntos del archivo/carpeta que deseamos eliminar

![eliminar-archivo-carpeta](/doc/img/eliminar-archivo-carpeta.png)

2. Presionamos el botón “Delete” y automáticamente se eliminará y se redigirá al apartado inferior llamado “Deleted files”


### Recuperar archivos/carpetas eliminadas

1. Navegaremos hasta la sección Deleted files

![deleted-files](/doc/img/deleted-files.png)

2. Dentro de esta sección encontramos al lado de cada archivo/carpeta un botón “Restore”, simplemente con hacer click en este, se restaurará el objeto seleccionado y volverá a la ubicación de donde se había eliminado.

![deleted-files-2](/doc/img/deleted-files-2.png)

![restore-realizado](/doc/img/restore-realizado.png)

Como se puede apreciar en la imagen de la parte superior, el archivo y la carpeta han sido restaurados.


### Compartir Archivos y Carpetas Mediante nombre de usuario

Para que podamos compartir archivos con un usuario, ese usuario debe haber iniciado sesión en owncloud en alguna ocasión, para que se muestre como existente en ownCloud.

**Activar Usuario**

Iniciaremos sesión con “user2” por primera vez para activarlo y que el “user1” pueda compartir carpetas/archivos con el. 

Repetiremos los pasos anteriormente mencionados, para acceder a ownCloud con el “user2”.

Una vez iniciada la sesión, la cerraremos e iniciaremos con “user1”.

### Compartir Archivos

1. Navega hasta el directorio donde se encuentre el archivo a compartir.

2. Haz click en el icono Compartir, del archivo seleccionado.

![icono-compartir](/doc/img/icono-compartir.png)

3. Introducimos el nombre del usuario con quien queremos compartir el archivo.

Como se puede ver en la captura, la opción de compartir ofrece distintas opciones, si hacemos click la tuerca situada al lado del usuario:

- Indicar una fecha de expiración, para que el archivo deje de compartirse con el  otro usuario a partir de una fecha.

- Permisos para compartir el archivo.

- Permisos para editar el archivo.

- Permisos para cambiar el archivo.

![archivo-compartido-user1](/doc/img/archivo-compartido-user1.png)

Si nos fijamos ahora en el archivo podemos ver, que al lado del icono de compartir, indica “Shared” , es decir que se ha compartido.

Cerramos la sesión, haciendo click en “Log out”

![cerrar-sesión-shared](/doc/img/cerrar-sesión-shared.png)

Iniciamos sesión con “user2”

![arch-compartido-user2-comprobacion](/doc/img/arch-compartido-user2-comprobacion.png)

Como vemos, el archivo se ha compartido de forma correcta, y nos indica el usuario que lo ha compartido.

### Compartir carpetas

1. Crearemos la carpeta siguiendo las indicaciones, para crear carpetas.

2. Haz click en el icono de compartir.

3. Selecciona al usuario con el que compartirás esa carpeta.

![compartir-carpeta-user2](/doc/img/compartir-carpeta-user2.png)

Al igual que para compartir archivos, disponemos de diferentes opciones y permisos: 

- Indicar una fecha de expiración, para que la carpeta deje de compartirse con el  otro usuario a partir de una fecha.

- Permisos para compartir la carpeta.

- Permisos para editar.

- Permisos para crear dentro de la carpeta.

- Permisos para hacer cambios dentro de la carpeta.

- Permisos para eliminar.

Si pulsamos en la “X”, ya quedaría la carpeta compartida.

![carpeta-shared](/doc/img/carpeta-shared.png)

Para comprobarlo, desde el “user2”, iniciamos sesión.

![carpeta-shared-user2-comprobacion](/doc/img/carpeta-shared-user2-comprobacion.png)

### Compartir Carpetas con Grupos

Podemos compartir archivos y carpetas con el grupo desde la vista principal de archivos:

- Seleccionamos el archivo o carpeta que deseamos compartir, hacemos click en el icono de compartir.

- Contamos con diferentes opciones en cuanto a permisos a la hora de compartirlas, al igual que para las carpetas y archivos.

  ![carpetas-grupos-2](/doc/img/carpetas-grupos-2.png)

  - Permisos para compartir.

  - Permisos para editar.

  - Permisos para crear dentro de la carpeta.

  - Permisos para hacer cambios dentro de la carpeta.

  - Permisos para eliminar.


### Compartir archivos/carpetas mediante Link Público 

1. Navega hasta el directorio donde se encuentre el archivo/carpeta a compartir.

2. Haz click en el icono Compartir, del archivo/carpeta seleccionado.

3. Seleccionamos la opción “Public Links”

![shared-public-link-1](/doc/img/shared-public-link-1.png)

4. Creamos un link público, desde el botón: “Create public link”

![shared-public-link-2](/doc/img/shared-public-link-2.png)

5. Se desplegará una especie de formulario con diferentes opciones: 

- Nombre del link.

- Para los archivos : Descargar y Visualizar / Descargar, Visualizar y Editar.

- Para las carpetas: Descargar y Visualizar /  Descargar, Visualizar y Subir contenido / Descargar, Visualizar, Subir contenido y Editar / Recibir archivos de varios destinatarios sin revelar el contenido de la carpeta.

- Agregar una contraseña.

- Indicar fecha de expiración.
	
![formulario-shared-link-relleno](/doc/img/formulario-shared-link-relleno.png)

![form-shared-link-carpeta-relleno](/doc/img/form-shared-link-carpeta-relleno.png)

6. Haz click en “Share”, ya quedaría compartido

![shared-public-link-3](/doc/img/shared-public-link-3.png)

Como se puede apreciar en la imagen contamos con diferentes opciones: 

- Copiar en el portapapeles

- Editar la configuración de cómo lo compartimos

- Compartirla en alguna red social

- Eliminar link

Copiamos el lik en el portapapeles. Como se trata de un link público, todo el mundo que lo posee y conoce su contraseña podrá acceder. 

7. Introducimos el link copiado en el navegador

![public-link-password](/doc/img/public-link-password.png)

8. Introducimos la contraseña, y hacemos click en el botón “Proceed". 
Se muestra el contenido para descargar y tenemos acceso a este:

![public-link-acceso-correcto](/doc/img/public-link-acceso-correcto.png)


Estas funcionalidades que hemos visto en el manual de usuario son algunas de las más importantes, existen muchas más que se podrán ver con detalle en el siguiente enlace de la documentación oficial de ownCloud.


[10.8_ownCloud_User_Manual](src/10.8_ownCloud_User_Manual.pdf)


### Añadir la Aplicación de Escritorio de ownCloud

Disponiendo de conexión a Internet descargaremos la aplicación.

**1. Descargar la Aplicación: **

- Visita la página oficial de descargas de ownCloud: [ownCloud Desktop Client](https://owncloud.com/desktop-app/).

- Selecciona el instalador correspondiente a tu sistema operativo (Windows, macOS, Linux). Y descargamos AppImage 

![descarga-owncloud](/doc/img/descarga-owncloud.png)

**2. Instalar la Aplicación:**

Abrimos un terminal y introducimos los siguientes comandos: 

`$ wget -nv https://download.owncloud.com/desktop/ownCloud/stable/latest/linux/Ubuntu_23.10/Release.key -O - | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/owncloud-client.gpg > /dev/null`

`$ sudo apt update`

`$ sudo apt install apt-transport-https`

`echo 'deb https://download.owncloud.com/desktop/ownCloud/stable/latest/linux/Ubuntu_23.10/ /' | sudo tee -a /etc/apt/sources.list.d/owncloud-client.list`

`$ sudo apt update`

`$ sudo apt install owncloud-client`

![owncloud-desktop](/doc/img/owncloud-desktop.png)

- Abrimos la aplicación de ownCloud.

- Ingresamos la URL del servidor ownCloud.

En este caso lo realizaremos con http en vez de https, ya que no tenemos configurado un certificado.

Cuando nos salga una ventana de advertencia, aceptaremos y continuaremos.

![direccion-server](/doc/img/direccion-server.png)

- Proporcionar credenciales de usuario.

![credenciales-app](/doc/img/credenciales-app.png)

- Seleccionar las carpetas que deseas sincronizar entre tu dispositivo y el servidor ownCloud.

![user1config-avanzada](/doc/img/user1config-avanzada.png)

Tras finalizar, tendremos sincronizados los archivos, de forma que cualquier cambio lo tendremos tanto en la nube como en local.

![archivos-sincronizados](/doc/img/archivos-sincronizados.png)

Cualquier nuevo archivo, se sincroniza de forma que podemos acceder a el desde la nube también.

![archivos-sincronizados-2](/doc/img/archivos-sincronizados-2.png)

## Manual de Administrador

### Introducción

Este manual está diseñado para los administradores del sistema ownCloud integrado con LDAP, en él se proporcionan instrucciones detalladas para la gestión de usuarios utilizando el software JXplorer. 

### Requisitos previos

- Acceso a las credenciales del administrador para conectarnos a JXplorer

- JXplorer instalado en la máquina desde donde se gestionan los usuarios

### Instalación de JXplorer

Descargar JXplorer desde la página oficial: [JXplorer](https://jxplorer.org/downloads/users.html). 
 En sistemas operativos linux, podemos realizar la descarga desde App Center.

#### Si descargamos el archivo en la página oficial, haremos lo siguiente:

1. Nos movemos a la carpeta donde se ha descargado

`$ cd ~/Descargas`

2. Asignamos permisos de ejecución

`$ chmod +x jxplorer-3.3.1.run`

3. Ejecutamos el archivo .run

`$ ./jxplorer-3.3.1.2-linux-installer.run`

![jxplorer-install](/doc/img/jxplorer-install.png)

4. Tras esto continuaríamos siguiendo las indicaciones del asistente de instalación.

#### También podemos realizar la instalación mediante el comando: 

`$  sudo apt install jxplorer`

Una vez instalado ya podemos empezar a utilizarlo.

### Guía de uso de JXplorer

**Abrir JXplorer**

Tenemos la opción de iniciarlo desde el terminal:

`$ jxplorer`

![abrir-jxplorer](/doc/img/abrir-jxplorer.png)


**Conectar al servidor LDAP**

1. En la ventana de JXplorer, selecciona “File > Connect”

![conectar-jxplorer-1](/doc/img/conectar-jxplorer-1.png)

2. Se abrirá una ventana, donde tendremos que rellenar los campos necesarios:

![form-jxplorer](/doc/img/form-jxplorer.png)

- Host: Dirección IP del servidor LDAP.

- Port: 1389

- Base DN: ou=users,dc=empresa,dc=org

- User DN: cn=admin,dc=empresa,dc=local

- Password: adminpassword

3. Hacemos click en OK para conectarnos.

![inicio-jxplorer](/doc/img/inicio-jxplorer.png)

### Crear y Eliminar usuarios

#### Crear Usuario:

1. Hacemos click en New:

![crear-usu-01](/doc/img/crear-usu-01.png)

2. Introducimos el nombre del usuario que deseamos crear: 

![crear-usu-02](/doc/img/crear-usu-02.png)

3. Introducimos los campos necesarios: 

- gidNumber = 1002

- homeDirectory = /home/user1

- sn = user1sn

- uid = user1

- uidNumber = 1002

- displayName = user1

- mail = user1@empresa.local

- userPassword = abc123.

![crear-usu-03](/doc/img/crear-usu-03.png)

4. Para asignar la contraseña, haremos click en "userPassword", seleccionaremos “plain” (texto plano)  en el extensible, e introduciremos el password.

![crear-usu-04](/doc/img/crear-usu-04.png)

5. Para finalizar la creación del usuario, haremos click en Submit. Y el usuario ya estaría creado.

![crear-usu-05](/doc/img/crear-usu-05.png)

6. Para la creación del resto de usuarios repetiremos los mismos pasos.

![crear-usu-06](/doc/img/crear-usu-06.png)

#### Eliminar Usuario:

Haciendo click en el botón “Delete” eliminamos el usuario deseado, solo tendríamos que confirmarlo en la ventana emergente, presionando “OK”.

![eliminar-usu-01](/doc/img/eliminar-usu-01.png)

### Creación y gestión de grupos

La gestión de grupos en ownCloud permite organizar usuarios en categorías específicas, facilitando la administración y el control de permisos y accesos. 

Crear y gestionar grupos es especialmente útil en entornos colaborativos, como el nuestro, donde se necesita asignar permisos y compartir archivos o carpetas entre varios usuarios de manera eficiente. 

Los grupos permiten:

- Compartir archivos y carpetas con todos los miembros del grupo de una sola vez.

- Facilitar la administración de usuarios, aunque nuestros clientes objetivo sean pequeñas empresas.

**Pasos para Crear Grupos en ownCloud**

**1. Acceder a la Interfaz de Administración:**

- Iniciamos sesión en ownCloud con la cuenta de administrador.

- Hacemos click en el icono del perfil en la esquina superior derecha y seleccionamos "Users".

  ![users-groups](/doc/img/users-groups.png)

**2. Crear un Nuevo Grupo:**

- En la barra lateral izquierda, en el botón "Add Grupos", al hacer click encontraremos un campo de texto para añadir un nuevo grupo.

- Escribimos el nombre del nuevo grupo y presionamos "Enter" o hacemos click en el botón de añadir "+".

- El grupo recién creado aparecerá en la lista de grupos.

  ![crear-grupo](/doc/img/crear-grupo.png)

**3. Añadir Usuarios al Grupo:**

- Haremos click en el desplegable Groups, junto al nombre del usuario y seleccionamos el grupo al que queremos añadirlo.

  ![desplegable-groups](/doc/img/desplegable-groups.png)

- Repetiremos estes pasos para todos los usuarios que querramos añadir.

Con estos pasos ya tendríamos a los usuarios en sus grupos y como administradores podríamos compartir carpetas con los grupos:

![carpetas-grupos-1](/doc/img/carpetas-grupos-1.png)

 O permitir que lo hagan los propios usuarios.

### Configuración de Cuotas

Las cuotas de usuario en ownCloud permiten a los administradores limitar la cantidad de almacenamiento que cada usuario puede utilizar. Esta funcionalidad es crucial para gestionar eficientemente los recursos del servidor y asegurarse de que ningún usuario acapare más espacio del asignado, afectando así la disponibilidad de recursos para otros usuarios.

**Pasos para Configurar Cuotas de Usuario en ownCloud**

**1. Acceder a la Interfaz de Administración:**

- Iniciamos sesión como administradores.

- Hacemos click en el icono del perfil en la esquina superior derecha y seleccionamos "Users".

**2. Asignar una Cuota de Almacenamiento:**

- Junto al nombre de usuario veremos una columna llamada "Quota".

- Hacemos click en el campo de cuota del usuario deseado.

- Introducimos una de las cantidades que vienen por defecto o una cantidad de espacio personalizada: 

  ![cuota-1](/doc/img/cuota-1.png)

- Tras esto ya quedaría asignada. Cuando el usuario agote el espacio disponible o intente subir archivos y no dispongo del espacio suficiente recibirá mensajes similares al siguiente: 

  ![non-espacio](/doc/img/non-espacio.png)
