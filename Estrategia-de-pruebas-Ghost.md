![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Descripción
Ghost es una herramienta de gestión de contenido Open source para gestión de blogs, con multitud de integraciones y que permite una completa personalización del aspecto, esta desarrollado en JavaScript con NodeJS.

Se realizan pruebas exploratorias para conocer la herramienta y el contexto en que debe ser ejecutado y las herramientas necesarias.

# Contexto
* Presupuesto

Se utilizaran recursos propios como equipos de computo propias de los integrantes del grupo y herramientas Open Source para la ejecución de pruebas exploratorias y pruebas automatizadas.
Se utilizaran maquinas virtuales otorgadas por la universidad de los andes para la implementación de la arquitectura.

* Tiempo disponible

Se estima que esta aplicación puede tomar 20 horas/persona de esfuerzo para validar su funcionalidad a través de pruebas manuales y 20 horas/persona de pruebas automatizadas End2End.

* Herramientas a usar
La herramienta de pruebas para pruebas tipo End2End  se tendrá en cuenta el framework de pruebas Cypress y se utilizara explorador Chrome. Localmente se utilizara como herramientas de entorno de desarrollo visual Studio code y el paquete npm para la ejecucion de las pruebas.

* Funcional o no funcional?

Las pruebas serán a nivel funcional y a nivel no funcional se ha previsto revisar tiempos de ejecución mas óptimos para dicha aplicación y sus usuarios.

# Objetivos
 Crear un sistema con la capacidad de probar los flujos del core de la aplicación ghost mas importantes de comienzo a fin, validando los requisitos funcionales y a nivel no funcional tiempos de ejecución.

# Funcionalidades

## 1.  Al iniciar el Admin de Ghost
 * Crear cuenta
 * Invitar usuarios
 * Ver sitio

## 2.  Modulo de Gestión
 * Lista de post(core)
 * Editar post (core)
 * Publicar o despublicar post (core)
 * Eliminar post (core)
 * Configuración de post(cargar imagen,asociar tag,fecha de publicación,metadata,redes sociales) (core)
 * Lista de paginas (core)
 * Editar pagina (core)
 * Publicar o despublicar pagina (core)
 * Eliminar pagina (core)
 * Configuración de pagina(cargar imagen,asociar tag,fecha de publicación,metadata,redes sociales) (core)
 * Lista de tags 
 * Editar tag 
 * Guardar tag 
 * Eliminar Tag 
 * Lista de usuarios 
 * Invitar autor 
 * Reenviar invitación autor 
 * Revocar autor 

## 3.  Modulo configuración
 * Modificar titulo (core)
 * Modificar zona horaria
 * Modificar lenguaje 
 * Modificar icono (core)
 * Modificar logo (core)
 * Modificar fondo (core)
 * Gestión de Redes Sociales
 * Editar Navegación (core)
 * Cargar Tema (core)
 * Edición de código (core)
 * Configurar Integraciones(Ejemplo notificación de post canal slack)
 * Modulo de labs

##  4.  Perfil
 * Modificar datos perfil
 * Realizar tweet a ghost

# Tipos y niveles de pruebas
Para el nivel de sistema/aceptación se realizaran pruebas End2End y pruebas manuales.

|         | Aceptación | Sistema | Integración | Unitaria |
|---------|:----------:|:-------:|:-----------:|:--------:|
| Smoke   |            |   ✔️   |             |          |
| End2End |     ✔️     |    ✔️  |             |          |
|         |            |         |             |          |
