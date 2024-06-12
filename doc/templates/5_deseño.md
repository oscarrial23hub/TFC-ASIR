# FASE DE DISEÑO

## Arquitectura

La arquitectura de este proyecto está diseñada alrededor de un núcleo central dentro de la red interna de la empresa. En este núcleo se encuentra el servidor principal, que aloja dos contenedores esenciales: uno para ownCloud y otro para LDAP. Estos contenedores actúan como los pilares fundamentales del sistema, proporcionando almacenamiento en la nube privada y autenticación de usuarios respectivamente.

El servidor ownCloud es accesible para los clientes dentro de la oficina, lo que les permite almacenar, sincronizar y compartir archivos de manera eficiente. Este componente centraliza la gestión de datos, ofreciendo a los usuarios un acceso fácil y seguro a sus archivos desde cualquier dispositivo dentro de la red interna.

Por otro lado, el servidor LDAP desempeña un papel crucial en la autenticación de usuarios. Este verifica las credenciales de acceso de los usuarios antes de permitirles acceder al servidor ownCloud. Esto garantiza un nivel adicional de seguridad y control sobre quién puede acceder a los datos almacenados en la nube privada.

Y también contamos con el servidor DNS, el cual se encargará de traducir los nombres de dominio en IPs , para que lo identifiquen los equipos de la red.


![Servidor](/doc/img/Servidor.png)

## Casos de uso 

Los principales usuarios del sistema serán:

> **Administradores del Sistema:** Encargados de la configuración y administración de ownCloud, LDAP, así como de la gestión de usuarios y permisos.

> **Usuarios Finales:** Empleados de la empresa que utilizarán ownCloud para almacenar, sincronizar y compartir archivos, autenticándose a través del servidor LDAP y accediendo a recursos internos mediante el servidor DNS.

## Interfaces de Usuario

Se tes algún tipo de interfaz de usuario, sexa de tipo GUI ou tipo CLI

En el proyecto se utilizan diversas interfaces de usuario, tanto gráficas (GUI) como de línea de comandos (CLI), que son fundamentales para la administración y el uso del sistema. A continuación, se describen las principales interfaces empleadas:

**Interfaz Gráfica de Usuario (GUI)**
> **JXplorer**

JXplorer es la herramienta gráfica que utilizamos para la administración de directorios LDAP. Nos permite como administradores gestionar los datos de LDAP de una forma más visual y eficiente. Esto incluye la gestión de usuarios, grupos y otros elementos del directorio LDAP.

Se inlcuyen las siguiente capturas donde podemos ver de que forma inicia sesión el administrador: 

![JXplorer](/doc/img/inicio-sesión-JXplorer.png)

Y esta es la interfaz que nos permite administrar LDAP: 

![interfaz-JXplorer](/doc/img/interfaz-JXplorer.png)

> **ownCloud**

OwnCloud ofrece una interfaz web intuitiva para el acceso y la gestión de los archivos en la nube privada.

Nos proporciona diferentes vistas y herramientas tanto para administradores como para usuarios finales. Los administradores pueden gestionar permisos, usuarios y configuraciones del sistema, mientras que los usuarios pueden subir, descargar y compartir archivos.

A continuación se proporcionan capturas de pantalla del inicio de sesión y las interfaces tanto del administrador como de los usuarios finales: 

Inicio sesión: 

![inicio-sesion-ownCloud](/doc/img/ownCloud-admin-inicio-sesion.png
)

Interfaz administrador: 

![interfaz-ownCloud-admin](/doc/img/interfaz-admin.png)

Interfaz usuario final: 
(Podemos apreciar que las opciones que se ofrecen son menos que las del administrador)

![interfaz-ownCloud-usuario](/doc/img/interfaz-usuario.png)


**Interfaz de Linea de Comandos (CLI)**
> **PuTTY**

PuTTY es un cliente de terminal que nos permite la conexión remota al servidor mediante el protocolo SSH, este es mu utilizado para Windows, existen otros softwares similares como Remmina para Linux. 

Lo utilizaremos para poder acceder a nuestra máquina, resulta una herramienta cómoda si trabajas con servidores Ubuntu desde Windows como es mi caso, y desde el gestionaremos Docker y lo configuraremos.

Las siguientes capturas muestran como nos conectamos por ssh al servidor: 


![puTTY-ssh](/doc/img/puTTY-conexión-ssh.png)

Tras la introdución de los parametros, ya estaríamos conectados al servidor: 

![puTTY-sesion-iniciada](/doc/img/terminal-puTTY-sesión-iniciada.png)

## Calidad

Se establecerán procedimientos y actividades para garantizar la calidad del proyecto, incluyendo:

> **Pruebas Exhaustivas:** Para asegurar el correcto funcionamiento del sistema y la satisfacción de los usuarios.

> **Documentación Detallada:** Para facilitar la comprensión y mantenimiento del sistema en el futuro.

> **Formación del Personal:** Para asegurar que los usuarios finales estén capacitados para utilizar eficazmente el sistema.

> **Disponibilidad:** Asegurar que los servicios se mantienen funcionando, en el caso de errores serán fáciles de levantar de nuevo rápidamente gracias al uso de contenerdores.
