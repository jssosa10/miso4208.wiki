![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Contexto de ejecución del proceso de pruebas

* presupuesto de pruebas (4 horas persona y las horas máquina que se necesiten)
* infraestructura disponible (AWS, Servidores locales) 
* herramientas a usar en discusión posibilidades(Appium ,testsigma)


# Objetivo de proceso de pruebas

El objetivo para esta app se divide entre requisitos funcionales y no funcionales ya que debemos probar atributos de calidad como la latencia y concurrencia entre los mensajes a si como en la parte funcional que los mensajes lleguen correctamente y que las funcionalidades esten trabajando como es debido.

# Funcionalidades

* Chat grupal con todos los usuarios conectados.
* Chat privado con cualquier usuario.
* Elige tu propio apodo.
* Establece el tema del chat grupal.
* Bandeja del sistema / soporte de área de notificación.
* Vea quién está escribiendo actualmente.
* Enviar y recibir archivos.
* Utiliza el modo de ausencia cuando no quieras que te molesten.
* Elija el color que usará para sus propios mensajes y mensajes de información.
* Registro de chat
* Modo consola
* Emoticonos
* Enviar mensajes en cualquier idioma compatible con Unicode.(No se necesita configuración).

# Tipos y niveles de pruebas
Para la funcionalidad principal de envió de mensajes.

* Unidad: pruebas unitarias entre los componentes de la app , solo servicios no interfaz
* Integracion: Pruebas entre varios servicios que se comuniquen en la app (Ej: eventos con el componente de red)
* Sistema: Prueba de todo el flujo de envió de mensajes también con archivos
* Aceptacion: Prueba con usuario final desde la aplicacion intercambiendo mensajes entre varios usuarios
