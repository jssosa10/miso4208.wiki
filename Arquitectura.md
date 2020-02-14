![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Diagrama de componentes

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/Architecture/Diagrama%20de%20Componentes(1).svg)

# Diagrama de despliegue
![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/Architecture/Diagrama%20de%20Despliege.svg)


# Diagrama modelo de datos

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/Architecture/Data%20Model(1).svg)

# Descripción arquitectura.

La arquitectura propuesta para la ejecución automatica de las pruebas esta compuesta por 4 componentes principales, donde la principal división se da por las responsabilidades que cada uno presenta.

En una primera lugar estara un aplicación web, que permitira al usuario controlar sus aplicaciones, 
es decir crear la infromación relevante de estas y poder subir versiones para ser probadas, al hacer esto 
se debe proveer la información como el tipo de app, la estrategia de pruebas junto a los elementos necesarios para correr las pruebas definidas en esta. Finalmente el componente debe ser capaz de recibir un apk o una url correspondinete a la applicación a probar.

Seguidamente tenemos un servidor encargado de recibir la información de la web app y crear ujn task que
sera publicado en la cola de mensajes **broker** (probeblemnte un cola en la nube), además este servidor sera el encargado de registrar la información de la applicacion bajo pruebas en la base de datos y inicializar el reporte de
resultados respectivo.

Además contamos con un componente **Orchestator** encargado revisar el estado de la cola de mensajes y a partir de
 esta información crear o eliminar  instancias del componente **worker** de tal forma que se pueda atender de forma eficiente
las preubas a realizar.

Finalmente el componente **Worker** es el encargado de ejecutar las pruebas y publicar sus resultados en la base de datos de forma que estos sean accesibles para los usuarios.  