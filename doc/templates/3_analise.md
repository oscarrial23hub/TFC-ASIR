# REQUERIMENTOS DO SISTEMA
Este documento describe los requirimentos para Almacenamiento en la Nube con Own Cloud especificando que funcionalidades ofrecerá y de que forma.

## Descrición Xeral

El proyecto consiste en implementar ownCloud medainte un contenedor de docker en un servidor Linux , de forma que sea una opción válida para una empresa de tamaño pequeño, donde se trabajará en local. Además de ownCloud, se configurará un servidor LDAP en Docker para la autenticación de usuarios y un servidor BIND (tambien en Dokcer) para el servicio DNS interno. Esto permitirá a la empresa disponer de un sistema integral de almacenamiento en la nube y autenticación de usuarios, manteniendo el control sobre sus datos en un entorno local.

## Funcionalidades
Describir que servizos ou operacións se van poder realizar por medio do noso proxecto, indicando que actores interveñen en cada caso.
Enumeralas (cunha breve descripción se aplica), de maneira que na fase de deseño poidamos definir o diagrama ou configuración correspondente a cada funcionalidade.

Exemplo:
 1. Xestión de clientes na BD
 2. Xestión de pedidos
 ...
 3. Configuración do directorio activo
 4. Configuración do DNS
 
## Requerimentos non funcionais
Requerimentos relativos a rendemento, seguridade, etc. se procede

## Tipos de usuarios
Tipos de usuario que poderán acceder ó noso sistema. Poderán diferenciarse polos permisos sobre os datos, pantallas que se lles amosan, operacións que poden levar a cabo, etc.

Exemplo:
  * Usuario xerente, que terá acceso a ...
  * Usuario técnico, que poderá...


## Avaliación da viabilidade técnica do proxecto

### Hardware requerido
Analizar as opcións hardware existentes e xustificar a idoneidade dos compoñentes seleccionados.

### Software
Analizar as opcións software existentes e xustificar a idoneidade dos compoñentes seleccionados.

## Arquitectura do sistema

Analizar cal é a arquitectura do sistema e qué compoñentes ten.
Mostrar os elementos, a relación entre eles e cómo funcionarían como
un único sistema. 

## Análise de riscos e interesados
Determinar todas aquelas persoas, entidades ou cousas que poden ter un impacto (positivo ou negativo) no proxecto ou na idea de negocio, e indicar as medidas a levar a cabo para tratar de potenciar os impactos positivos e evitar ou mitigar os posibles impactos negativos.

## Actividades
Definir, de forma xeral, os pasos que se han seguir para levar a cabo o proxecto, de forma que na fase de planificación nos sirvan como referencia para detallar as tarefas, recursos e temporalización necesaria para cada fase.

## Melloras futuras
É posible que o noso proxecto se centre en resolver un problema concreto que se poderá ampliar no futuro con novas funcionalidades, novas interfaces, etc.
