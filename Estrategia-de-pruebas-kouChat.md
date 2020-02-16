![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Descripción app y arquitectura

Kouchat es un chat Serverless es decir no necesita un servidor central para que los usuarios puedan intercambiar mensajes, tiene su versión web y su versión móvil construida en android.

![KuoChat Architecture](https://github.com/jssosa10/miso4208/blob/master/src/common/images/ArchitectureKouChat.svg)

En el diagrama observamos la arquitectura de la funcionalidad principal del envió de mensajes y archivos, primero el usuario que entra a la aplicación se registra y se une a una sala de chat luego se tiene una funcionalidad en la cual el usuario solo va a estar conectado cuando se encuentre una red LAN validad ya se por Wifi o una red interna local, los mensajes que se envíen ya sea a personas directamente o a "topics" o canales solo les van a llegar a los usuarios que estén dentro de esa red.
Luego otro componente encargado de escuchar los mensajes los traslada a el controller quien a su vez se encarga de enviar los mensajes a los dispositivos necesarios.
Esta funcionalidad es serverless el componente controller no necesita de un servidor para el envio de mensajes si no q los hace directamente a los usuarios por medio de interfaces de red.

# Contexto de ejecución del proceso de pruebas
**Presupuesto**

Se estima que esta aplicación puede tomar 30 horas / hombre de esfuerzo para validar su funcionalidad a través de pruebas manuales End2End dado los posibles flujos encontrados en la exploración inicial

**infraestructura disponible** (AWS, Servidores locales) 

**Herramientas a usar**

en discusión posibilidades(Appium ,testsigma)

**Funcional o no funcional?**

La pruebas inicialmente serán funcionales al ser exploratorias y End2End.


# Objetivo de proceso de pruebas

El objetivo para esta app se divide entre requisitos funcionales y no funcionales ya que debemos probar atributos de calidad como la latencia y concurrencia entre los mensajes a si como en la parte funcional que los mensajes lleguen correctamente y que las funcionalidades esten trabajando como es debido.

# Funcionalidades

* **Chat grupal con todos los usuarios conectados**.
* ****Chat privado con cualquier usuario.****
* Elige tu propio apodo.
* Establece el tema del chat grupal.
* **Bandeja del sistema / soporte de área de notificación.**
* Vea quién está escribiendo actualmente.
* Enviar y recibir archivos.
* Utiliza el modo de ausencia cuando no quieras que te molesten.
* Elija el color que usará para sus propios mensajes y mensajes de información.
* Registro de chat
* Modo consola
* Emoticonos
* Enviar mensajes en cualquier idioma compatible con Unicode.(No se necesita configuración).

# Tipos y niveles de pruebas
A este corte las pruebas serán de tipo manuales (smoke) / End2End desde un nivel de pruebas aceptación / sistema

|         | Aceptación | Sistema | Integración | Unitaria |
|---------|:----------:|:-------:|:-----------:|:--------:|
| Smoke   |            |   ✔️   |             |          |
| End2End |     ✔️     |    ✔️  |             |          |
|         |            |         |             |          |

