![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Descripción app y arquitectura

Kouchat es un chat Serverless es decir no necesita un servidor central para que los usuarios puedan intercambiar mensajes, tiene su versión web y su versión móvil construida en android.

![KuoChat Architecture](https://github.com/jssosa10/miso4208/blob/master/src/common/images/ArchitectureKouChat.svg)

En el diagrama observamos la arquitectura de la funcionalidad principal del envió de mensajes y archivos, primero el usuario que entra a la aplicación se registra y se une a una sala de chat luego se tiene una funcionalidad en la cual el usuario solo va a estar conectado cuando se encuentre una red LAN validad ya se por Wifi o una red interna local, los mensajes que se envíen ya sea a personas directamente o a "topics" o canales solo les van a llegar a los usuarios que estén dentro de esa red.
Luego otro componente encargado de escuchar los mensajes los traslada a el controller quien a su vez se encarga de enviar los mensajes a los dispositivos necesarios.
Esta funcionalidad es serverless el componente controller no necesita de un servidor para el envio de mensajes si no q los hace directamente a los usuarios por medio de interfaces de red.

# Contexto de ejecución del proceso de pruebas

* presupuesto de pruebas (4 horas persona y 0 horas máquina)
* infraestructura disponible (AWS, Servidores locales) 
* herramientas a usar (Appium ,testsigma)


# Objetivo de proceso de pruebas



# Funcionalidades

# Tipos y niveles de pruebas
