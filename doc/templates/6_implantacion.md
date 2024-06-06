# FASE DE IMPLANTACIÓN

En esta fase, desplegaremos el proyecto, instalando y configurando todos los componentes necesarios.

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

Tras esto indicaremos el tamaño que queremos para el disco duro y ya podríamos arrancar nuestra máquina. Para ello la configuraremos con acceso a internet, ya que una vez instalado el sistema operativo, realizaremos las instalaciones de los paquetes que sean necesarios.


Para la instalación del sistema operativo, tendremos que ir tocando distintos aspectos, como la selección de idiomas, disco donde se realizará la instalación del sistema operativo y creación de usuario como vemos en la imagen: 


![instalación-usuario](/doc/img/instalación-usuario.png)

















En el siguiente paso de la instalación se nos propone, la instalación de OpenSSH, la activaremos, ya que para acceder desde un escritorio remoto a la máquina virtual lo necesitamos. Tanto desde Windows mediante PuTTY o desde Linux mediante el terminal o con el software Remmina, vamos a conectarnos mediante SSH.


![OpenSSH-instalación](/doc/img/OpenSSH-instalación.png)




























A continuación seguiremos avanzando en las siguientes ventanas de instalación hasta llegar a la ventana final de instalación, donde automáticamente, se finaliza la instalación descargando todos los paquetes que necesita el sistema.


![instalación-server](/doc/img/instalación-server.png)


































Se procede a reiniciar el equipo, para completar esta fase.
![fin-instalación](/doc/img/fin-instalación.png)
































Al finalizar el reinicio ya podremos iniciar sesión y dar comienzo con las instalaciones. 

![server-inicio-sesión](/doc/img/server-inicio-sesión.png)








































En este punto ya podemos conectarnos por SSH, en mi caso lo haré con Remmina, ya que estoy utilizando Linux.


Nos conectamos indicando la IP del servidor que obtendremos con el siguiente comando 
$ ip addres
![ip_addres](/doc/img/ip_addres.png)







La ip que tenemos es la que introduciremos en Remmina.


![Remmina](/doc/img/Remmina.png)






























Remmina es un cliente de escritorio remoto de código abierto para Linux. Soporta protocolos como RDP, VNC y SSH, permitiendo conectarse fácilmente a ordenadores remotos. Su interfaz es intuitiva y facilita la gestión de múltiples conexiones. Es ideal para administradores de sistemas y soporte técnico remoto.


![remmina-conexión](/doc/img/remmina-conexión.png)
































Actualización de Repositorios:

Antes de realizar cualquier tipo de instalación debemos actualizar los repositorios, lo haremos con los siguientes comandos: 


$ sudo apt update


![apt-update](/doc/img/apt-update.png)



$ sudo apt upgrade


![apt-upgrade](/doc/img/apt-upgrade.png)


Una vez hemos completado estos pasos, comenzaremos con instalación.






Instalación de Docker utilizando el repositorio apt


Primero debemos establecer el repositorio apt de Docker, con los siguientes comandos: 


Agregamos la clave GPG oficial de Docker: 


$  sudo apt-get install ca-certificates curl
$ sudo install -m 0755 -d /etc/apt/keyrings
$ sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
$ sudo chmod a+r /etc/apt/keyrings/docker.asc


![clave-GPG-docker](/doc/img/clave-GPG-docker.png)


Agregamos el repositorio a las fuentes de apt: 


$ echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
$ sudo apt-get update


![agregamos-repositorio](/doc/img/agregamos-repositorio.png)


Instalamos los paquetes de Docker: 


$ sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin


![paquetes-docker](/doc/img/paquetes-docker.png)


Tras esto ya finalizamos nuestra instalación de docker, para una mayor comodidad y evitar utilizar la instrucción “sudo” cada vez que queremos ejecutar un comando de docker, tenemos la posibilidad de añadir al usuario al grupo docker. 


$ sudo usermod -aG docker ${USER}


Para que esto se aplique debemos de cerrar sesión y volver a iniciarla o ejecutar el siguiente comando: 


$ su - ${USER}


 
![sudo-docker](/doc/img/sudo-docker.png)




ownCloud
Configuración de ownCloud con Docker Compose
En este apartado se muestra cómo configurar ownCloud utilizando Docker Compose. El cual permite desplegar y gestionar nuestra instancia de ownCloud de manera eficiente.

Requisitos previos: 

Antes de comenzar con la creación del archivo debemos tener instalado el paquete docker-compose

$ sudo apt-get install docker-compose

![install-docker-compose](/doc/img/install-docker-compose.png)

Paso 1: Crear la carpeta del proyecto


En primer lugar crearemos una carpeta donde tendremos el docker-compose.yml de ownCloud: 


$ mkdir owncloud
$ cd owncloud


Paso 2: Crear el archivo ‘docker-compose.yaml’


Crearemos un archivo docker-compose.yml el cual definirá los servicios necesarios para ejecutar ownCloud.


$ nano docker-compose.yml


![docker-compose-owncloud](/doc/img/docker-compose-owncloud.png)








Descripción del archivo	


Este archivo configura y despliega los servicios Docker necesarios para ejecutar ownCloud junto con una base de datos MariaDB. Utiliza la versión 3 del formato de Docker Compose y define dos volúmenes locales: “file” donde se almacenan los datos de ownCloud y “mysql” para los datos de la base de datos MariaDB.


El servicio owncloud se configura con la imagen docker apropiada, asignándole un nombre al contenedor y se reinicia automáticamente en caso de fallo y siempre que se reinicie o apague el servidor, mapea el puerto interno 8080 al puerto del host, y depende del servicio mariadb. Además incluye variables de entorno para la configuración y un chequeo de salud. 


El servicio mariadb también se configura con su respectiva imagen Docker, su nombre de contenedor, políticas de reinicio para que siempre que se reinicie o apague el servidor el servicio se inicie de nuevo, variables de entorno para las credenciales, comandos adicionales de configuración y un chequeo de salud. 


En resumen, este archivo asegura un despliegue eficiente y fiable de ownCloud con su base de datos mariadb.


Paso 3: Crear el archivo .env


Para definir las variables de entorno necesarias, crearemos un archivo .env en la misma carpeta del archivo docker-compose.yaml:


Crearemos el archivo con el siguiente comando: 


$ nano .env


Este archivo contendrá las siguientes variables de entorno, versiones y credenciales necesarias para configurar los servicios de ownCloud y MariaDB: 


![nano-env](/doc/img/nano-env.png)
















Paso 4: Desplegar los servicios


Una vez tenemos el archivo docker-compose.yml y el archivo .env configurados, podemos desplegar los servicios utilizando el siguiente comando ( dentro del directorio owncloud/ , donde se encuentran los archivos creados para el despliegue) : 


$ docker-compose up -d 


![compose-owncloud](/doc/img/compose-owncloud.png)


Este comando iniciará los contenedores en segundo plano, descargando las imágenes necesarias y configurando los servicios de acuerdo con los archivos definidos. Como se aprecia en la imagen, tenemos 2 containers corriendo, el de owncloud y el de mariadb.


Llegados a este punto la configuración de ownCloud, se daría por concluida.




Configuración de LDAP con Docker Compose


En este apartado configuraremos el servicio LDAP utilizando Docker Compose, lo cual permite desplegar y gestionar esta instancia con mayor facilidad y eficiencia.


Paso 1: Crear la carpeta del proyecto


Crearemos la carpeta en el directorio /home/oscar, donde también se encuentra el otro fichero de ownCloud. 


$ mkdir ldap
$ cd ldap


Paso 2: Crear el archivo ‘docker-compose.yaml’


En este archivo definiremos los servicios necesarios para ejecutar LDAP.


$ nano docker-compose.yml


![docker-compose-ldap](/doc/img/docker-compose-ldap.png)





Este archivo configura y despliega el servicio Docker necesario para ejecutar un servidor LDAP. En el archivo podemos ver que el servicio openldap se configura con la imagen Docker de bitnami/openldap:2. Se asignan los puertos 1389 y 1636 del contenedor a los mismos puertos del host, permitiendo el acceso al servicio LDAP. Las variables de entorno configuran el nombre de usuario y la contraseña del administrador, así como algunos de los usuarios finales y sus contraseñas. Este archivo asegura que los datos de LDAP se almacenan de manera persistente en el volumen openldap_data. 


Paso 4: Desplegar los servicios


Una vez tenemos configurado el docker-compose.yml, podemos desplegar los servicios utilizados con el siguiente comando dentro del directorio donde se encuentra el archivo docker-compose.yaml . 


$ docker-compose up -d


Con este comando iniciamos los contenedores en segundo plano, descargando la imagen necesaria y configurando el servicio LDAP de acuerdo con el archivo definido. 


![compose-openldap](/doc/img/compose-openldap.png)










Asignación de IP estática

Requisitos Previos

Configuraremos nuestra máquina con la siguiente configuración de red: 

![host-only-adapter-network](/doc/img/host-only-adapter-network.png)

De esta forma estamos creando una especie de red local privada, donde las máquinas pueden comunicarse entre sí y con el host, pero están aisladas del resto de la red y de internet.

Configuración IP estática

Para asignar una IP estática a nuestro servidor, debemos configurar el archivo “00-installer-config.yaml”.

$ sudo nano /etc/netplan/00-installer-config.yaml

En él agregaremos la configuración del dhcp, de la IP y de la puerta de enlace.

Deberíamos obtener un resultado similar al de la imagen, en el cual indicamos la ip que le queremos asignar a nuestro server, junto a la puerta de enlace y, desactivamos el DHCP: 

![netplan-ip-static](/doc/img/netplan-ip-static.png)




Guardaremos el archivo y introduciremos el siguiente comando para aplicar la configuración:

$ sudo netplan apply

Si al ejecutar este comando no nos imprime por pantalla ningún error, ya tendríamos la configuración aplicada.
Lo comprobamos: 

$ ip address
![ip-address-2](/doc/img/ip-address-2.png)
Integración de ownCloud con LDAP

Gracias a la facilidad que nos ofrece la interfaz de ownCloud, podemos integrar LDAP de una forma sencilla para poder realizar la gestión de los usuarios.

Requisitos previos

Iniciaremos sesión con el usuario “admin”  en una de nuestras máquinas clientes, previamente configurada para poder conectarse al servidor de ownCloud.

![integración-admin-inicio](/doc/img/integración-admin-inicio.png)

Introduciendo las credenciales como se ve en la captura, accederemos a ownCloud como administradores.

Paso 1: Habilitación de la app LDAP Integration

Accederemos a la ventana Settings


![integración-settings-0](/doc/img/integración-settings-0.png)


Una vez dentro nos dirigimos a donde pone “Apps”.


![integración-settings-1](/doc/img/integración-settings-1.png)


En la parte superior se puede observar un botón “Show disabled apps”, el cual tenemos que pulsar para empezar a buscar hasta dar con la app “LDAP Integration”, una vez encontrada haremos click en el botón Enable, para habilitarla.


![integración-settings-2](/doc/img/integración-settings-2.png)


Seguidamente refrescamos la página y ya podremos ver un nuevo apartado en los Settings, “User Authentication”.


![integración-settings-3](/doc/img/integración-settings-3.png)


Paso 2: Configuración de la app LDAP Integration


Accederemos al apartado este apartado “User Authentication”, nos encontraremos una especie de formulario donde introduciremos la información de nuestro server.


En primer lugar introducimos la IP de nuestro server y el respectivo puerto que configuramos en el docker-compose.yaml de openldap. A continuación introducimos tanto el User DN del administrador y su contraseña. Tras esto tenemos la opción de escribir manualmente el dominio raíz de la base de datos de LDAP o directamente detectarlo automáticamente con el botón “Detect Base DN”.


![user-authenticatión-01](/doc/img/user-authenticatión-01.png)

Haremos click en el botón de la zona inferior, “Continue”, nos llevará al siguiente apartado, “Users”, el cual dejaremos por defecto. 


En la siguiente pestaña “Login Attributes”, habilitaremos el Login mediante email, pulsando en el botón “LDAP / AD Email Address:”, 


![user-authenticatión-02](/doc/img/user-authenticatión-02.png)


Continuamos con la configuración en el apartado “Advanced”.


Activamos la configuración, marcando la casilla “Configuration Active”
Aumentaremos el tiempo de Network Timeout a 60 para evitar Timeouts generados por ralentización de la red.
Cambiaremos en el apartado Directory Settings el User Display Name Field por displayname.


![user-authenticatión-02](/doc/img/user-authenticatión-02.png)


En el apartado “Base User Tree”, agregaremos el árbol de usuarios: “ou=users,dc=empresa,dc=local”. Y haremos lo mismo para el árbol de grupos: “dc=empresa,dc=local”
Agregaremos “mail” en el campo de correo.
Por último comprobaremos la validez de la configuración, haciendo click en Test Configuration.


![user-authenticatión-03](/doc/img/user-authenticatión-03.png)


![user-authenticatión-04](/doc/img/user-authenticatión-04.png)


En el último apartado “Expert”, añadiremos el atributo UUID para los usuarios: “entryuuid”, y comprobaremos la configuración, si los pasos se han realizado correctamente, en este punto ya tendríamos finalizada la configuración.




