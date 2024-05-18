# FASE DE DESEÑO

## Arquitectura

La arquitectura de este proyecto está diseñada alrededor de un núcleo central dentro de la red interna de la empresa. En este núcleo se encuentra el servidor principal, que aloja dos contenedores esenciales: uno para ownCloud y otro para LDAP. Estos contenedores actúan como los pilares fundamentales del sistema, proporcionando almacenamiento en la nube y autenticación de usuarios respectivamente.

El servidor ownCloud es accesible para los clientes dentro de la oficina, lo que les permite almacenar, sincronizar y compartir archivos de manera eficiente. Este componente centraliza la gestión de datos, ofreciendo a los usuarios un acceso fácil y seguro a sus archivos desde cualquier dispositivo dentro de la red interna.

Por otro lado, el servidor LDAP desempeña un papel crucial en la autenticación de usuarios. Este verifica las credenciales de acceso de los usuarios antes de permitirles acceder al servidor ownCloud. Esto garantiza un nivel adicional de seguridad y control sobre quién puede acceder a los datos almacenados en la nube.


![Arquitectura](/doc/img/Arquitectura.png)

## Casos de uso 

Los principales usuarios del sistema serán:

> **Administradores del Sistema:** Encargados de la configuración y administración de ownCloud, LDAP, así como de la gestión de usuarios y permisos.

> **Usuarios Finales:** Empleados de la empresa que utilizarán ownCloud para almacenar, sincronizar y compartir archivos, autenticándose a través del servidor LDAP y accediendo a recursos internos mediante el servidor DNS.

## Interfaces de Usuario

Se tes algún tipo de interfaz de usuario, sexa de tipo GUI ou tipo CLI

## Diagrama de despregamento

## Outros diagramas, esquemas ou documentacion (seguridade, redundancia, expliacións, configuracións...)

## Calidade

Se establecerán procedimientos y actividades para garantizar la calidad del proyecto, incluyendo:

> Pruebas Exhaustivas: Para asegurar el correcto funcionamiento del sistema y la satisfacción de los usuarios.

> Documentación Detallada: Para facilitar la comprensión y mantenimiento del sistema en el futuro.

> Formación del Personal: Para asegurar que los usuarios finales estén capacitados para utilizar eficazmente el sistema.

> Disponibilidad: Asegurar que los servicios se mantienen funcionando, en el caso de errores serán fáciles de levantar de nuevo rápidamente gracias al uso de contenerdores.
