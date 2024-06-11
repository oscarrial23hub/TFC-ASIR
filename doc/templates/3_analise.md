# REQUERIMIENTOS DEL SISTEMA
Este documento describe los requirimentos para Almacenamiento en la Nube con ownCloud especificando que funcionalidades ofrecerá y de que forma.

## Descripción General

El proyecto consiste en implementar ownCloud mediante un contenedor de docker en un servidor Linux , de forma que sea una opción válida para una empresa de tamaño pequeño, donde se trabajará en local. Además de ownCloud, se configurará un servidor LDAP en Docker para la autenticación de usuarios. También se instalará BIND directamente en el servidor para proporcionar el servicio DNS interno. Esto permitirá a la empresa disponer de un sistema integral de almacenamiento en la nube privada y autenticación de usuarios, manteniendo el control sobre sus datos en un entorno local.

## Funcionalidades

 1. Configuración del servidor de almacenamiento ownCloud: Instalación y configuración de ownCloud como plataforma de almacenamiento para la nube privada, permitiendo a los usuarios almacenar, sincronizar y compartir archivos de forma eficiente, manteniendo el control sobre sus datos en un entorno local.

 2. Configuración del directorio activo (LDAP): Implementación de un servidor LDAP en Docker para la autenticación de usuarios en ownCloud, permitiendo un inicio de sesión único y centralizado para todos los empleados.

 3. Configuración del DNS (BIND): Establecimiento de un servidor BIND para la resolución de nombres de dominio dentro de la red local de la empresa, facilitando el acceso a los recursos internos y mejorando la conectividad dentro de la oficina.
 
## Requerimientos no funcionales

Seguridad: Garantizar la seguridad de los datos y la privacidad de los usuarios mediante la configuración adecuada de ownCloud, LDAP y BIND, con medidas como el cifrado de datos y el control de acceso.

Rendimiento: Asegurar un rendimiento óptimo del sistema para satisfacer las necesidades de la empresa, minimizando los tiempos de respuesta y maximizando la disponibilidad de los servicios.

## Tipos de usuarios

Administrador del Sistema: Encargado de la configuración y administración de ownCloud, LDAP y BIND, así como de la gestión de usuarios y permisos..

Usuarios Finales: Empleados de la empresa que utilizarán ownCloud para almacenar, sincronizar y compartir archivos, autenticándose a través del servidor LDAP y accediendo a recursos internos mediante el servidor DNS.

## Evaluación de la viabilidade técnica del proyecto

### Hardware requerido

Dado que todos los servicios se ejecutarán en un mismo servidor y ownCloud y LDAP estarán en contenedores Docker, mientras que BIND se instalará localmente, con un hardware como el que se ve a continuación, tendríamos más que suficiente.

- Procesador: Intel Xeon E-2314

- Memoria RAM: 8 GB DDR4

- Almacenamiento: 1x HDD de 1000 GB (SATA, 7200 RPM)

- Red: Tarjeta de red Gigabit Ethernet (2x puertos LAN)

- Fuente de Alimentación: 300W 

- Sistema Operativo: Ubuntu Server 20.04 LTS 

Como componentes adicionales, podría ser de utilidad un sistema de alimentación ininterrumpida. 

- SAI de 650 VA

### Software

Implementación de ownCloud, LDAP y BIND en sistemas operativos Linux para servidores, utilizando tecnologías de virtualización como Docker para simplificar la gestión y empleando JXplorer a la hora de gestionar todo lo relacionado con LDAP.

## Arquitectura del sistema

El sistema estará compuesto por ownCloud como plataforma de almacenamiento en la nube, un servidor LDAP en Docker para la autenticación de usuarios y un servidor BIND para el servicio DNS interno. Estos componentes trabajarán de manera integrada en la red local de la empresa, proporcionando una solución completa y segura para sus necesidades de almacenamiento y autenticación.

## Análise de riesgos y interesados

**Riesgos:**

- Disrupción en la conectividad: Interrupciones en la red local pueden afectar el acceso a los servicios, impactando la productividad.

- Vulnerabilidades de seguridad: Falta de medidas de seguridad puede exponer los sistemas a riesgos de seguridad.

- Fallos de hardware: Las averías en servidores o equipos pueden ocasionar una pérdida temporal de acceso a los datos y servicios.

**Interesados:**

- Usuarios finales (empleados), los cuales dependen de los servicios para realizar su trabajo diario.

- Administradores de sistemas, que buscan mantener una buena disponibilidad y seguridad en los sistemas.

- Propietarios de la empresa, interesados en mejorar la productividad y proteger la información de la empresa.

## Actividades

Las actividades necesarias para llevar a cabo el proyecto son las siguientes:

1. Investigación y análisis detallado de los requisitos del sistema, teniendo en cuenta el tamaño y las necesidades específicas de la empresa.

2. Planificación de los requerimientos del proyecto y definir objetivos principales.

3. Configuración y puesta en marcha de ownCloud, LDAP y BIND en la red local de la empresa, asegurando una integración adecuada y un funcionamiento óptimo.

4. Realización de pruebas exhaustivas para garantizar el correcto funcionamiento del sistema y la compatibilidad con el entorno de la empresa.

5. Documentación detallada de todos los procedimientos, configuraciones realizadas, y capacitación del personal en el uso adecuado del sistema.

## Mejoras futuras

El proyecto podría beneficiarse de futuras mejoras que fortalezcan aún más su seguridad y capacidad de manejo de datos. 

Una mejora interesante para el futuro sería la implementación de una VPN (Red Privada Virtual) para conectar de forma segura a los recursos del sistema de manera remota. La adición de una VPN permitiría a los usuarios acceder a los servicios de la empresa desde ubicaciones externas, garantizando la protección de los datos durante la transmisión y asegurando que solo los usuarios autorizados puedan acceder a los recursos sensibles. Esta mejora implicaría la configuración de un servidor VPN, la gestión de usuarios y permisos, y la integración con los sistemas de autenticación existentes para proporcionar un acceso seguro y controlado a los recursos de la empresa desde cualquier lugar.