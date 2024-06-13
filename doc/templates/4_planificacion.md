# FASE DE PLANIFICACIÓN DEL PROYECTO

## Objetivos del proyecto

## Guía de planificación del proyecto

### Metodología

Se utilizará una metodología de gestión de proyectos con un enfoque incremental. La cual nos permitirá una adaptación continua a medida que se avanza en el proyecto, abordando cambios y ajustes de manera efectiva. Proporcionará una mayor flexibilidad y adaptación a los problemas que puedan aparecer a lo largo del proceso.


### Fases planificadas

#### Fase 1: Estudio de las necesidades y modelo de negocio

##### Tarea 1: Análisis de necesidades del sistema

Descripción: Identificar y documentar los requisitos específicos del sistema que va a necesitar la empresa, incluyendo seguridad, rendimiento y funcionalidad.

Recursos hardware/software: Ordenadores y software de análisis de requisitos.

Recursos humanos: Persona encargada del proyecto.

Duración: 1 semana.

#### Fase 2: Preparación del entorno de desarrollo 

##### Tarea 1: Adquisición de hardware 

Descripción: Adquirir los equipos necesarios para el servidor Ubuntu, asegurándose de que cumplan con los requisitos de hardware para el correcto funcionamiento del sistema.

Recursos hardware/software: Un equipo que cumpla con las especificaciones técnicas recomendadas para funcionar con un Ubuntu Server 24.04 LTS. Requisitos mínimos: 1 GHz de procesador, 1 GB RAM, 5 GB de disco duro libre,  Puerto USB o unidad DVD para el medio de          instalación.

Recursos humanos:  Responsable de compras.

Duración: 1 semana.

#### Fase 3: Configuración del servidor y los clientes 

#### Tarea 1: Instalación del sistema operativo y configuración

Descripción: Instalar el sistema operativo Ubuntu en el servidor/cliente, siguiendo las mejores prácticas de configuración, y adecuandonos a la configuración que se necesita para un correcto funcionamiento.

Recursos hardware/software: Servidor y clientes, imagen ISO de Ubuntu.

Recursos humanos: Administrador de sistemas.

Duración: 4 días.

#### Tarea 2: Instalación de Docker

Descripción: Instalar Docker en el servidor Ubuntu para facilitar el despliegue de contenedores.

Recursos hardware/software: Servidor, herramientas de instalación de Docker.

Recursos humanos: Administrador de sistemas.

Duración: 1 día.

#### Tarea 3: Implementación de ownCloud en Docker

Descripción: Configurar y desplegar ownCloud en un contenedor Docker en el servidor Ubuntu.

Recursos hardware/software: Servidor, Docker, imagen de ownCloud.

Recursos humanos: Conocimientos de Docker.

Duración:  1 día.

#### Tarea 4: Implementación de OpenLDAP en Docker

Descripción: Desplegar un servidor OpenLDAP en un contenedor Docker para la autenticación de usuarios en ownCloud.

Recursos hardware/software: Servidor, Docker, imagen de OpenLDAP.

Recursos humanos: Conocimientos de Docker.

Duración: 1 día.

### Tarea 5: Instalación de DNS con BIND

Descripción: Instalar y configurar un servidor DNS con BIND en el servidor Ubuntu para gestionar los nombres de dominio internos.

Recursos hardware/software: Servidor, software de BIND.

Recursos humanos: Administrador de sistemas con conocimientos de DNS.

Duración: 3 días.

#### Fase 4: Pruebas de funcionamiento y ajustes


#### Tarea 1: Pruebas de funcionalidad inicial

Descripción: Realizar pruebas básicas de funcionamiento, como la creación de usuarios y la subida de archivos en ownCloud.

Recursos hardware/software: Equipo de prueba, software de pruebas.

Recursos humanos: Equipo de prueba.

Duración: 1 semana.

#### Tarea 2: Integración de ownCloud con OpenLDAP

Descripción: Configurar ownCloud para la integración con OpenLDAP y realizar pruebas de autenticación.

Recursos hardware/software: Servidor, software de configuración de ownCloud.

Recursos humanos: Especialista en servidores.

Duración: 4 días.

#### Tarea 3: Configuración de copias de seguridad

Descripción: Desarrollar y configurar scripts en Bash para realizar copias de seguridad de los datos en ownCloud.

Recursos hardware/software: Servidor, software de scripting.

Recursos humanos: Especialista en seguridad informática.

Duración: 1 semana.

#### Tarea 4: Desarrollo de documentación

Descripción: Elaborar documentación detallada sobre el proyecto, incluyendo manuales de usuario, guías de instalación, configuración y mantenimiento, así como cualquier otra documentación relevante para el equipo de trabajo y los usuarios finales.

Recursos hardware/software: Ordenador con software de procesamiento de texto y herramientas de diseño gráfico, acceso a la información del proyecto.

Recursos humanos: Especialistas en el proyecto, redactores, diseñadores gráficos si es necesario.

Duración: 6 semanas.

### Diagrama de Gantt

![Proyecto_Diagrama](/doc/img/Proyecto_Diagrama.png)

## Presupuesto

| **MATERIALES**| **COSTE** |
|--|--|
|Dell PowerEdge T150 Intel Xeon E-2314/8G/1TB |789€|
|SAI - Woxter 650 VA |49.00€|
|Mano de Obra|5.500€|
| **COSTE TOTAL**| **6.338€**|

### WEBGRAFÍA
Guía para a elaboración de proyectos. Gobierno Vasco.
https://www.pluralismoyconvivencia.es/upload/19/71/guia_elaboracion_proyectos_c.pdf  (páxina 49 e seguintes)



