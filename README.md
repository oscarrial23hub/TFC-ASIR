# Proyecto fin de ciclo

Este proyecto ofrece una solución integral para empresas que necesitan un almacenamiento en la nube seguro y controlado. 

A través de la implementación de OwnCloud en un entorno empresarial, se busca proporcionar una plataforma confiable para almacenar, sincronizar y compartir archivos, manteniendo el control total sobre los datos sensibles de la empresa. 

Con un enfoque en la seguridad y la privacidad, este proyecto aborda las necesidades específicas de las empresas modernas en entornos empresariales.

## Información básica de tu proyecto

**Título**

> **Almacenamiento en la nube con OwnCloud**

**Subtítulo**

> **Solución segura y personalizada para el almacenamiento empresarial en la nube.**


Este proyecto tiene como objetivo la implementación y configuración de ownCloud en un entorno empresarial, proporcionando una solución de almacenamiento en la nube segura, flexible y eficiente. ownCloud es una plataforma de código abierto que permite a las empresas almacenar, sincronizar y compartir archivos mientras mantienen el control total sobre sus datos. La necesidad de un almacenamiento en la nube seguro y controlado es crítica en los entornos empresariales modernos, donde los servicios comerciales pueden no cumplir con los estándares de seguridad y privacidad requeridos.

El proyecto abarca desde la instalación de ownCloud en un servidor Linux utilizando tecnologías de virtualización y contenedores Docker, hasta la configuración de un servidor LDAP para la autenticación de usuarios y un servidor DNS con BIND para la resolución de nombres dentro de la red local. Se enfoca en asegurar la integridad y seguridad de los datos mediante políticas robustas de seguridad, cifrado de datos y conexiones SSL/TLS. Además, se incluyen medidas de respaldo y recuperación para garantizar la disponibilidad continua de la información.

El desarrollo de este proyecto no solo cubre una necesidad empresarial fundamental, sino que también abre oportunidades de negocio, ofreciendo una solución personalizable que puede ser comercializada a empresas que buscan mejorar su gestión de datos. Se realizarán pruebas exhaustivas para asegurar el correcto funcionamiento del sistema, y se proporcionará documentación detallada y capacitación al personal para una correcta adopción y uso de la plataforma.

## Instalación / Puesta en marcha

Para poner en marcha el sistema, se requiere un servidor Ubuntu Server,en mi caso sin interfaz gráfica y con conexión a internet. La instalación y puesta en marcha de este proyecto comienza con la preparación de un servidor Ubuntu Server sin interfaz gráfica. También será necesario disponer de conexión a internet. Seguidamente se instala Docker para facilitar la gestión de contenedores, los cuales se configurarán para ownCloud y OpenLDAP utilizando Dockerfiles.

## Uso

El sistema se utilizará para almacenar, sincronizar y compartir archivos de manera segura dentro de la empresa. Los usuarios podrán acceder a sus datos a través de una interfaz web o aplicaciones cliente, con autenticación centralizada mediante LDAP.

El uso del sistema ownCloud se centra en proporcionar a los empleados una plataforma segura y eficiente para almacenar, sincronizar y compartir archivos. Los usuarios podrán:

1. Acceso:

    - Iniciar sesión en ownCloud mediante sus credenciales LDAP.

    - Acceder a sus archivos desde cualquier dispositivo conectado a la red local o a través de una conexión segura.

2. Gestión de archivos:

    - Subir, descargar y organizar archivos y carpetas.
    
    - Compartir archivos con otros usuarios dentro de la organización, con control sobre los permisos de acceso.

3. Sincronización:

    - Configurar la sincronización automática de archivos entre dispositivos locales y la nube.

    - Utilizar clientes de sincronización de ownCloud disponibles para diferentes sistemas operativos.

4. Seguridad:

    - Beneficiarse del cifrado de datos y las políticas de seguridad establecidas.

    - Realizar copias de seguridad y restaurar archivos según sea necesario.

## Sobre el autor

Hola!, mi nombre es Óscar Rial Fernández. Actualmente me encuentro estudiando Administración de Sistemas Informáticos en Red. Escogí hacer un proyecto sobre la implementación y gestión de sistemas en la nube porque es una necesidad fundamental para todas las empresas modernas. Me motiva proporcionar soluciones eficientes y escalables a estas organizaciones.

Tengo experiencia trabajando con Docker, lo que me ha permitido comprender mejor cómo los contenedores pueden simplificar el despliegue de aplicaciones. Además, he trabajado en proyectos que implican la automatización de procesos y la implementación de infraestructuras seguras. 

A través de este proyecto, busco aplicar mis conocimientos y habilidades para crear una herramienta que facilite la administración de sistemas y mejore la eficiencia operativa de las empresas. Estoy entusiasmado por seguir aprendiendo y creciendo en este campo, y espero que este proyecto sea útil para quienes buscan mejorar sus sistemas informáticos.

## Licencia

Este proyecto está licenciado bajo la GNU Free Documentation License Version 1.3. Esto significa que cualquier persona es libre de copiar, distribuir y modificar el contenido del proyecto, siempre y cuando se mantenga la misma licencia para las versiones derivadas. El archivo de licencia lo puedes encontrar completo en el fichero [LICENSE](oscar-rial/LICENSE) en la raíz del repositorio del proyecto.

## Índice de la documentación del proyecto

Aquí encontrarás un enlace a cada una de las partes de la documentación del proyecto

1. Anteproyecto
    * 1.1. [Idea](doc/templates/1_idea.md)
    * 1.2. [Necesidades](doc/templates/2_necesidades.md)
2. [Análisis](doc/templates/3_analise.md)
3. [Planificación](doc/templates/4_planificacion.md)
4. [Diseño](doc/templates/5_deseño.md)
5. [Implantación](doc/templates/6_implantacion.md)


## Guía de contribución

Contribuir en el proyecto es una gran forma de ayudar a su mejora y apoyar el mismo, puede ayudarse de varias formas: 

Implementando nuevas funcionalidades que aumenten la utilidad del proyecto, como opciones de personalización o integraciones con servicios de terceros o soporte para múltiples idiomas. 

Optimizando el rendimiento del código, mejorando la eficiencia y velocidad para una mejor experiencia del usuario. Creando pruebas automatizadas para asegurar la calidad del código y detectar errores de manera temprana.

Desarrollando nuevas interfaces y plugins para ampliar la funcionalidad del proyecto y cubriendo necesidades que puedan ir surgiendo.

## Links
[Manual de docker](https://docs.docker.com/manuals/)

[Manual ownCloud](https://doc.owncloud.com/)

[GNU Free Documentation License Version 1.3](https://www.gnu.org/licenses/fdl-1.3.en.html#license-text)
